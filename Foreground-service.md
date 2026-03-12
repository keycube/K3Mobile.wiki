<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture K3AudioType — Navigation audio, service de premier plan et permissions</h1>
<h2>Table des matières</h2>
<ol>
<li><a href="https://claude.ai/chat/656c06e3-ad49-4e98-ab98-ca05353a29aa#1-vue-densemble">Vue d'ensemble</a></li>
<li><a href="https://claude.ai/chat/656c06e3-ad49-4e98-ab98-ca05353a29aa#2-le-canal-clavier--k3appstate">Le canal clavier — <code>K3AppState</code></a></li>
<li><a href="https://claude.ai/chat/656c06e3-ad49-4e98-ab98-ca05353a29aa#3-le-service-daccessibilit%C3%A9--k3accessibilityservice">Le service d'accessibilité — <code>K3AccessibilityService</code></a></li>
<li><a href="https://claude.ai/chat/656c06e3-ad49-4e98-ab98-ca05353a29aa#4-demande-de-permission-%C3%A0-lutilisateur">Demande de permission à l'utilisateur</a></li>
<li><a href="https://claude.ai/chat/656c06e3-ad49-4e98-ab98-ca05353a29aa#5-le-service-de-premier-plan--typingforegroundservice">Le service de premier plan — <code>TypingForegroundService</code></a></li>
<li><a href="https://claude.ai/chat/656c06e3-ad49-4e98-ab98-ca05353a29aa#6-navigation-pilot%C3%A9e-par-laudio--flux-complet">Navigation pilotée par l'audio — flux complet</a></li>
<li><a href="https://claude.ai/chat/656c06e3-ad49-4e98-ab98-ca05353a29aa#7-probl%C3%A8mes-rencontr%C3%A9s-et-solutions">Problèmes rencontrés et solutions</a></li>
</ol>
<hr>
<h2>1. Vue d'ensemble</h2>
<p>K3AudioType est une application d'entraînement à la frappe guidée par synthèse vocale (TTS). L'utilisateur écoute des phrases dictées et les retape. Toute la navigation est pilotable au clavier physique (Bluetooth ou USB-OTG), <strong>y compris lorsque l'écran est verrouillé</strong>.</p>
<p>Pour rendre cela possible, trois mécanismes travaillent ensemble :</p>
<ul>
<li><strong><code>K3AppState</code></strong> — un objet singleton qui centralise les événements clavier dans un <code>Channel</code> Kotlin, accessible depuis n'importe quel écran Compose.</li>
<li><strong><code>K3AccessibilityService</code></strong> — un service d'accessibilité Android qui intercepte les touches physiques avant qu'elles n'atteignent le système de verrouillage.</li>
<li><strong><code>TypingForegroundService</code></strong> — un service de premier plan qui maintient le processus de l'application vivant pendant qu'une session de frappe est en cours, même quand l'écran est éteint.</li>
</ul>
<pre><code>Clavier physique
      │
      ▼
K3AccessibilityService.onKeyEvent()
      │  émet dans
      ▼
K3AppState.keyChannel  ◄──── resetKeyChannel() à chaque navigation
      │
      │  collecté par
      ▼
LaunchedEffect de chaque écran Compose
(HomeScreen, CustomGameScreen, TextListScreen, TypingScreen)
</code></pre>
<hr>
<h2>2. Le canal clavier — <code>K3AppState</code></h2>
<h3>Pourquoi un <code>Channel</code> et non un <code>SharedFlow</code> ?</h3>
<p>Un <code>SharedFlow</code> avec <code>replay &gt; 0</code> rejoue les dernières valeurs à chaque nouveau collecteur. Lors d'une transition de navigation Compose, le nouvel écran aurait immédiatement reçu la touche ENTRÉE qui venait de déclencher la navigation — provoquant une double action non souhaitée.</p>
<p>Un <code>Channel</code> ne rejoue rien : chaque événement est consommé une seule fois par un seul collecteur. De plus, en recréant le channel à chaque navigation (<code>resetKeyChannel()</code>), on garantit que les collecteurs des écrans en cours de destruction ne recevront plus aucun événement destiné au nouvel écran.</p>
<pre><code class="language-kotlin">object K3AppState {

    @Volatile
    var keyChannel: Channel&lt;K3KeyInput&gt; = Channel(Channel.UNLIMITED)
        private set

    @Volatile var isInTypingMode: Boolean = false
    @Volatile var isServiceConnected: Boolean = false

    /**
     * À appeler juste avant toute navigation déclenchée par une touche.
     * L'ancien channel est abandonné — plus aucune touche ne lui sera envoyée.
     * Les LaunchedEffect des anciens écrans se suspendent indéfiniment sur
     * receive() puis sont annulés par Compose quand l'écran est détruit.
     */
    fun resetKeyChannel() {
        keyChannel = Channel(Channel.UNLIMITED)
    }

    fun emitKey(keyCode: Int, unicodeChar: Int = 0) {
        keyChannel.trySend(K3KeyInput(keyCode, unicodeChar))
    }
}
</code></pre>
<h3>Pourquoi <code>@Volatile</code> ?</h3>
<p><code>isServiceConnected</code> et <code>isInTypingMode</code> sont lus depuis le thread principal et écrits depuis le thread du service d'accessibilité (un thread système). Sans <code>@Volatile</code>, la JVM pourrait lire une valeur mise en cache dans un registre CPU plutôt que la valeur réelle en mémoire. <code>@Volatile</code> force la lecture directe depuis la RAM à chaque accès.</p>
<h3>Lecture depuis les écrans Compose</h3>
<p>Chaque écran qui doit réagir aux touches utilise un <code>LaunchedEffect</code> avec une boucle <code>for</code> sur le channel :</p>
<pre><code class="language-kotlin">LaunchedEffect("keys") {
    for (event in model.keyChannel) {
        when (event.keyCode) {
            KeyEvent.KEYCODE_ENTER -&gt; { /* naviguer */ }
            KeyEvent.KEYCODE_S     -&gt; { /* paramètres */ }
        }
    }
}
</code></pre>
<p>La boucle <code>for</code> se suspend automatiquement quand le channel est vide et reprend dès qu'un événement arrive. Quand <code>resetKeyChannel()</code> est appelé, le channel courant n'est plus alimenté : la boucle se suspend définitivement, puis la coroutine est annulée proprement par Compose lors de la destruction de l'écran.</p>
<hr>
<h2>3. Le service d'accessibilité — <code>K3AccessibilityService</code></h2>
<h3>Pourquoi un service d'accessibilité ?</h3>
<p>Sur Android, quand l'écran est verrouillé, les événements clavier HID (Bluetooth, USB-OTG) ne sont <strong>pas transmis</strong> aux activités normales. Seul un service d'accessibilité avec le flag <code>FLAG_REQUEST_FILTER_KEY_EVENTS</code> peut les intercepter dans ce contexte.</p>
<h3>Implémentation</h3>
<pre><code class="language-kotlin">class K3AccessibilityService : AccessibilityService() {

    override fun onServiceConnected() {
        serviceInfo = serviceInfo.apply {
            eventTypes = 0  // on ne s'intéresse à aucun événement d'accessibilité
            flags = flags or AccessibilityServiceInfo.FLAG_REQUEST_FILTER_KEY_EVENTS
        }
        K3AppState.isServiceConnected = true
    }

    override fun onKeyEvent(event: KeyEvent): Boolean {
        if (event.action != KeyEvent.ACTION_DOWN) return false
        if (event.repeatCount &gt; 0) return false  // ignorer les appuis longs répétés

        val unicode = event.getUnicodeChar(event.metaState)
        K3AppState.emitKey(event.keyCode, unicode)
        return true  // toujours consommé — obligatoire pour fonctionner sur écran verrouillé
    }

    override fun onUnbind(intent: Intent?): Boolean {
        K3AppState.isServiceConnected = false
        return super.onUnbind(intent)
    }
}
</code></pre>
<p><strong>Points importants :</strong></p>
<ul>
<li><code>return true</code> est impératif. Si on retourne <code>false</code>, Android considère que la touche n'a pas été gérée et la transmet au système de verrouillage, ce qui peut interférer avec la navigation.</li>
<li><code>event.getUnicodeChar(event.metaState)</code> tient compte des modificateurs (Shift, CapsLock) pour produire le bon caractère. Sans <code>metaState</code>, <code>getUnicodeChar()</code> retourne toujours le caractère en minuscule.</li>
<li>Le flag <code>isServiceConnected</code> permet à <code>MainActivity.onKeyDown()</code> de savoir s'il doit émettre lui-même ou non (voir section 7).</li>
</ul>
<h3>Déclaration dans le manifeste</h3>
<pre><code class="language-xml">&lt;service
    android:name=".main.K3AccessibilityService"
    android:exported="true"
    android:label="K3AudioType"
    android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"&gt;
    &lt;intent-filter&gt;
        &lt;action android:name="android.accessibilityservice.AccessibilityService" /&gt;
    &lt;/intent-filter&gt;
    &lt;meta-data
        android:name="android.accessibilityservice"
        android:resource="@xml/k3_accessibility_service" /&gt;
&lt;/service&gt;
</code></pre>
<hr>
<h2>4. Demande de permission à l'utilisateur</h2>
<p>Un service d'accessibilité ne peut pas être activé par le code : c'est <strong>l'utilisateur</strong> qui doit l'activer manuellement dans les paramètres système. L'application détecte si le service est actif au démarrage, et affiche une boîte de dialogue non-annulable si ce n'est pas le cas.</p>
<h3>Détection de l'état du service</h3>
<pre><code class="language-kotlin">private fun isAccessibilityServiceEnabled(context: Context): Boolean {
    val am = context.getSystemService(Context.ACCESSIBILITY_SERVICE) as AccessibilityManager
    return am.getEnabledAccessibilityServiceList(
        AccessibilityServiceInfo.FEEDBACK_ALL_MASK
    ).any { info -&gt;
        info.resolveInfo.serviceInfo.packageName == context.packageName &amp;&amp;
        info.resolveInfo.serviceInfo.name == K3AccessibilityService::class.java.name
    }
}
</code></pre>
<p>On vérifie à la fois le <code>packageName</code> et le nom de la classe pour ne pas confondre notre service avec celui d'une autre application.</p>
<h3>Ré-vérification à chaque reprise de l'activité</h3>
<p>L'utilisateur peut activer le service depuis les paramètres système et revenir dans l'application. L'état est donc re-vérifié à chaque événement <code>ON_RESUME</code> du cycle de vie :</p>
<pre><code class="language-kotlin">DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event -&gt;
        if (event == Lifecycle.Event.ON_RESUME) {
            serviceEnabled = isAccessibilityServiceEnabled(context)
        }
    }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
}
</code></pre>
<h3>Boîte de dialogue non-annulable</h3>
<pre><code class="language-kotlin">if (!serviceEnabled) {
    AlertDialog(
        onDismissRequest = { /* non-annulable : l'utilisateur doit activer le service */ },
        title = { Text("Autorisation requise") },
        text  = {
            Text(
                "K3AudioType a besoin d'être activé en tant que service " +
                "d'accessibilité pour recevoir les touches clavier même " +
                "lorsque l'écran est verrouillé.\n\n" +
                "Dans l'écran qui va s'ouvrir :\n" +
                "1. Trouvez « K3AudioType » dans la liste\n" +
                "2. Activez-le\n" +
                "3. Confirmez la permission"
            )
        },
        confirmButton = {
            Button(onClick = {
                context.startActivity(
                    Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS).apply {
                        flags = Intent.FLAG_ACTIVITY_NEW_TASK
                    }
                )
            }) {
                Text("Ouvrir les paramètres")
            }
        }
    )
}
</code></pre>
<p>Le <code>onDismissRequest</code> vide empêche la fermeture du dialogue en appuyant en dehors ou sur le bouton système Retour. L'utilisateur n'a pas d'autre choix que d'ouvrir les paramètres.</p>
<hr>
<h2>5. Le service de premier plan — <code>TypingForegroundService</code></h2>
<h3>Problème résolu</h3>
<p>Sur Android, une application dont l'écran est éteint peut être suspendue ou tuée par le système afin d'économiser de la batterie. Pendant une session de frappe, cela détruirait la session en cours et couperait le TTS. Un <strong>service de premier plan</strong> (<em>foreground service</em>) affiche une notification persistante et indique au système que l'application est activement utilisée — elle ne doit pas être suspendue.</p>
<h3>Cycle de vie</h3>
<pre><code>Utilisateur appuie sur "Confirmer" dans TextListScreen
        │
        ▼
MainActivity lance le service (ContextCompat.startForegroundService)
        │
        ▼
TypingScreen actif — session en cours
        │
        ├── Utilisateur appuie sur "Quitter" → onBack()
        │         └── context.stopService(...)
        │
        └── Session terminée → onFinished()
                  └── context.stopService(...)
</code></pre>
<h3>Notification persistante</h3>
<pre><code class="language-kotlin">class TypingForegroundService : Service() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val status = intent?.getStringExtra(EXTRA_STATUS) ?: STATUS_TYPING
        startForeground(NOTIFICATION_ID, buildNotification(status))
        return START_STICKY  // le service redémarre automatiquement si le système le tue
    }

    private fun buildNotification(status: String): Notification {
        return NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle("K3AudioType")
            .setContentText(status)
            .setSmallIcon(android.R.drawable.ic_btn_speak_now)
            .setOngoing(true)   // l'utilisateur ne peut pas swiper pour fermer
            .setSilent(true)    // pas de son à chaque mise à jour du statut
            .setPriority(NotificationCompat.PRIORITY_LOW)
            .build()
    }
}
</code></pre>
<p><strong><code>START_STICKY</code></strong> signifie que si le système tue le service (mémoire insuffisante), Android le redémarrera automatiquement. La notification réapparaîtra avec le dernier statut connu.</p>
<p><strong><code>setOngoing(true)</code></strong> empêche l'utilisateur de faire glisser la notification pour la fermer — la session reste active jusqu'à ce que l'application décide d'arrêter le service.</p>
<h3>Mise à jour du statut en cours de session</h3>
<p>Le statut de la notification évolue au fil de la session : "Préparez-vous", "Session en cours", etc. Pour mettre à jour le texte sans créer un nouveau service, on rappelle <code>startService()</code> avec un nouvel <code>Intent</code> :</p>
<pre><code class="language-kotlin">// Depuis TypingScreen, après le compte à rebours :
context.startService(
    Intent(context, TypingForegroundService::class.java).apply {
        putExtra(TypingForegroundService.EXTRA_STATUS, TypingForegroundService.STATUS_TYPING)
    }
)
</code></pre>
<p><code>onStartCommand()</code> est rappelé avec le nouvel Intent et met à jour la notification via <code>startForeground()</code>.</p>
<h3>Canal de notification</h3>
<pre><code class="language-kotlin">private fun createNotificationChannel() {
    val channel = NotificationChannel(
        CHANNEL_ID,
        "K3AudioType — Session active",
        NotificationManager.IMPORTANCE_LOW  // pas de son, pas de vibration
    ).apply {
        description = "Maintient la session de frappe active lorsque l'écran est éteint"
        setShowBadge(false)
    }
    notificationManager.createNotificationChannel(channel)
}
</code></pre>
<p><code>IMPORTANCE_LOW</code> est le niveau minimal pour qu'une notification soit visible dans la barre de statut sans déranger l'utilisateur avec des sons ou des vibrations.</p>
<h3>Permissions requises dans le manifeste</h3>
<pre><code class="language-xml">&lt;uses-permission android:name="android.permission.FOREGROUND_SERVICE" /&gt;
&lt;uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" /&gt;
&lt;uses-permission android:name="android.permission.WAKE_LOCK" /&gt;

&lt;service
    android:name=".main.TypingForegroundService"
    android:foregroundServiceType="mediaPlayback"
    android:exported="false" /&gt;
</code></pre>
<p><code>foregroundServiceType="mediaPlayback"</code> est requis depuis Android 10 pour les services qui produisent du son (ici, le TTS). Sans ce type déclaré, <code>startForeground()</code> lèverait une exception sur les versions récentes d'Android.</p>
<hr>
<h2>6. Navigation pilotée par l'audio — flux complet</h2>
<h3>Architecture du ViewModel</h3>
<p><code>MainViewModel</code> expose le channel clavier et les fonctions TTS. Il ne stocke jamais directement une référence au channel (celle-ci peut changer lors d'un <code>resetKeyChannel()</code>), mais utilise une propriété calculée :</p>
<pre><code class="language-kotlin">class MainViewModel(...) : AndroidViewModel(...) {

    // Propriété calculée : lit toujours le channel courant de K3AppState.
    // Un val stockerait la référence initiale et deviendrait obsolète après reset.
    val keyChannel get() = K3AppState.keyChannel

    fun resetKeyChannel() = K3AppState.resetKeyChannel()

    fun speak(text: String) { /* TTS QUEUE_FLUSH */ }
    fun speakQueued(text: String) { /* TTS QUEUE_ADD */ }

    /**
     * Parle toutes les phrases en séquence puis exécute onDone sur le main thread.
     * Le callback onDone est indispensable pour la navigation en fin de session :
     * UtteranceProgressListener déclenche ses callbacks sur un thread background,
     * et Compose ne supporte pas les appels de navigation depuis un thread background.
     */
    fun speakThenDo(phrases: List&lt;String&gt;, onDone: () -&gt; Unit) {
        // ...
        tts?.setOnUtteranceProgressListener(object : UtteranceProgressListener() {
            override fun onDone(utteranceId: String?) {
                if (utteranceId == lastId) {
                    mainHandler.post(onDone)  // retour sur le main thread
                }
            }
        })
    }
}
</code></pre>
<h3>Exemple : HomeScreen → CustomGameScreen</h3>
<pre><code class="language-kotlin">// Dans MainActivity, la navigation est déclenchée par touche :
composable("home") {
    HomeScreen(
        model = viewModel,
        onPartiePersonnalisee = {
            viewModel.resetKeyChannel()          // 1. vider le channel
            navController.navigate("custom_game") // 2. naviguer
        }
    )
}
</code></pre>
<pre><code class="language-kotlin">// Dans HomeScreen, le collecteur réagit à ENTRÉE :
LaunchedEffect(Unit) {
    for (event in model.keyChannel) {
        when (event.keyCode) {
            KeyEvent.KEYCODE_ENTER -&gt; {
                model.stopSpeaking()
                onPartiePersonnalisee()  // appelle le bloc ci-dessus
            }
        }
    }
}
</code></pre>
<p>L'ordre est important : <code>resetKeyChannel()</code> est appelé <strong>avant</strong> <code>navigate()</code>. Si c'était l'inverse, le nouvel écran pourrait démarrer sa boucle <code>for</code> sur l'ancien channel et recevoir des événements résiduels.</p>
<h3>Exemple : TypingScreen — fin de session avec TTS</h3>
<p>Quand toutes les phrases ont été tapées, l'application annonce les résultats puis navigue vers l'accueil. La navigation doit attendre la fin du TTS :</p>
<pre><code class="language-kotlin">model.speakThenDo(
    phrases = listOf(
        "Bravo, exercice terminé.",
        "Durée : $durationText.",
        "Vitesse : $wpmRounded mots par minute.",
        "Précision : $accRounded pourcent.",
        "Retour au menu principal."
    ),
    onDone = { onFinished() }  // appelé sur le main thread quand le TTS a fini
)
</code></pre>
<p><code>onFinished()</code> est défini dans <code>MainActivity</code> :</p>
<pre><code class="language-kotlin">onFinished = {
    context.stopService(Intent(context, TypingForegroundService::class.java))
    viewModel.resetKeyChannel()
    navController.navigate("home") { popUpTo("home") { inclusive = false } }
}
</code></pre>
<h3>Récapitulatif des appels <code>resetKeyChannel()</code></h3>

Transition | Où
-- | --
Home → CustomGame | onPartiePersonnalisee
Home → Settings | onSettings
CustomGame → TextList | onConfirmer
CustomGame → Home (annuler) | onAnnuler
TextList → Typing | onTextSelected
TextList → CustomGame (retour) | onBack
Typing → Home (fin) | onFinished
Typing → TextList (quitter) | onBack


<hr>
<h2>7. Problèmes rencontrés et solutions</h2>
<h3>Double émission sur écran verrouillé</h3>
<p><strong>Symptôme :</strong> chaque appui sur ENTRÉE déclenchait deux navigations — par exemple, la liste des textes était sélectionnée mais repartait immédiatement en demandant une nouvelle sélection.</p>
<p><strong>Cause :</strong> sur MIUI (Xiaomi), l'interaction avec l'écran de verrouillage génère un second <code>ACTION_DOWN</code> pour certaines touches. Le service d'accessibilité recevait et émettait les deux. De plus, <code>MainActivity.onKeyDown()</code> émettait lui aussi un événement, multipliant encore le problème.</p>
<p><strong>Solution en deux parties :</strong></p>
<p><em>1. <code>MainActivity.onKeyDown()</code> consomme la touche sans émettre quand le service est actif :</em></p>
<pre><code class="language-kotlin">override fun onKeyDown(keyCode: Int, event: KeyEvent): Boolean {
    if (event.repeatCount &gt; 0) return super.onKeyDown(keyCode, event)

    if (K3AppState.isServiceConnected) {
        // Le service a déjà émis. On consomme la touche (return true)
        // pour éviter qu'Android/MIUI génère un second événement via
        // l'interaction avec l'écran de verrouillage.
        return true
    }

    // Fallback si le service est inactif
    if (!sharedViewModel.isInTypingMode) {
        sharedViewModel.emitKeyEvent(keyCode)
        return true
    }
    return super.onKeyDown(keyCode, event)
}
</code></pre>
<p><em>2. <code>TextListScreen</code> pose un flag <code>hasNavigated</code> avant d'appeler la navigation :</em></p>
<pre><code class="language-kotlin">keyCode == KeyEvent.KEYCODE_ENTER -&gt; {
    val textId = model.pendingTextId
    if (textId != null &amp;&amp; !hasNavigated) {
        hasNavigated = true          // posé AVANT navigate() —
        model.pendingTextId = null   // si un second ENTER arrive pendant
        model.stopSpeaking()         // la transition, il est ignoré ici
        onTextSelected(textId)
    }
}
</code></pre>
<h3>Sélection perdue sur écran verrouillé</h3>
<p><strong>Symptôme :</strong> l'utilisateur sélectionnait un texte (ex. touche <code>2</code>), puis appuyait sur ENTRÉE — mais l'application demandait de nouveau de sélectionner un texte.</p>
<p><strong>Cause :</strong> sur écran verrouillé, appuyer sur ENTRÉE peut provoquer un bref cycle <code>onPause</code>/<code>onResume</code> de l'Activity. Compose recrée alors l'état local (<code>remember</code>) de <code>TextListScreen</code>, remettant <code>selectedIndex</code> à <code>null</code> avant même que l'ENTRÉE soit traitée.</p>
<p><strong>Solution :</strong> stocker le <code>textId</code> sélectionné dans le ViewModel (qui survit à tout cycle de vie), pas dans un état Compose local :</p>
<pre><code class="language-kotlin">// Dans TextListScreen, lors de la sélection par touche numérique :
selectedIndex       = digitIndex          // uniquement pour l'affichage visuel
model.pendingTextId = texts[digitIndex].idText  // survit à onPause/onResume

// Lors de la validation par ENTRÉE :
val textId = model.pendingTextId  // toujours disponible même après un cycle de vie
if (textId != null &amp;&amp; !hasNavigated) {
    onTextSelected(textId)
}
</code></pre>
<h3>Navigation Compose avec callback TTS sur thread background</h3>
<p><strong>Symptôme :</strong> à la fin d'une session, <code>onFinished()</code> (qui appelle <code>navController.navigate()</code>) était appelé depuis <code>UtteranceProgressListener.onDone()</code> — un thread background. Compose plante silencieusement dans ce cas, en particulier sur écran verrouillé.</p>
<p><strong>Solution :</strong> <code>speakThenDo()</code> utilise un <code>Handler</code> sur le main thread pour invoquer le callback :</p>
<pre><code class="language-kotlin">override fun onDone(utteranceId: String?) {
    if (utteranceId == lastId) {
        tts?.setOnUtteranceProgressListener(null)
        mainHandler.post(onDone)  // retour sur le main thread avant de naviguer
    }
}
</code></pre></body></html><!--EndFragment-->
