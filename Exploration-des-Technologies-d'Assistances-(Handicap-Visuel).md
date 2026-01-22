# 1. Introduction
Pour concevoir une application de saisie "aveugle", il est indispensable de s'appuyer sur les standards de l'accessibilité numérique. L'étude des technologies existantes permet d'identifier les mécanismes de retour (vocal et tactile) qui garantissent l'autonomie de l'utilisateur sans retour visuel.

***

# 2. Solutions Logicielles : Les Lecteurs d'Écran
Le lecteur d'écran est l'interface principale entre l'utilisateur non-voyant et le système Android.

* **TalkBack (Google)** : C'est le service d'accessibilité standard sur Android. Il utilise la synthèse vocale pour décrire les actions à l'écran et lire le contenu textuel.

* **Moteur TTS (Text-to-Speech)** : La pierre angulaire de ces services. Android propose nativement une API (android.speech.tts) permettant de convertir du texte en parole avec une latence minimale.

* **Application pour le projet** : K3AudioType doit s'assurer de ne pas entrer en conflit avec TalkBack et de fournir ses propres flux TTS optimisés pour la dictée rapide.

***

# 3. Solutions Matérielles : Saisie Mobile
L'usage d'un clavier externe est une pratique courante pour la saisie de textes longs chez les personnes malvoyantes.

* **Claviers Braille Bluetooth (ex: Hable One)** : Il s'agit d'un clavier à 8 touches qui permet de piloter un smartphone entièrement depuis sa poche.

   * Il utilise le protocole Bluetooth HID (Human Interface Device), le même que celui utilisé par un clavier Bluetooth standard.

<img width="200" height="150" alt="image" src="https://github.com/user-attachments/assets/483ae69c-c528-42f4-bca4-9fe60ecfdc23" />

* **Afficheurs Braille éphémères** : Dispositifs qui traduisent en temps réel le texte de l'écran en caractères braille tactiles via des picots mobiles.

<img width="200" height="150" alt="image" src="https://github.com/user-attachments/assets/a00ee0df-17af-488c-8220-b1cf78c0a245" />


* **Application pour le projet** : En supportant les claviers Bluetooth standards, AudioType devient naturellement compatible avec des dispositifs spécialisés comme le Hable One.

***

# 4. Normes de Développement et Accessibilité
Le développement d'AudioType doit respecter les principes du Design Universel.

* **WCAG (Web Content Accessibility Guidelines)** : Bien que destinées au Web, ces règles s'appliquent aux applications mobiles, notamment sur le ratio de contraste et la taille des cibles tactiles.

* **Content Descriptions** : En Java, chaque élément graphique doit être "étiqueté" pour être compris par les outils d'assistance.

   * Exemple : `view.setContentDescription("Bouton de démarrage de la dictée");`

* **Gestion du Focus** : Indispensable pour que le clavier physique envoie les données au bon endroit dès l'ouverture de l'application.

***

# 5. Synthèse des Concepts à Intégrer

* **Feedback Sonore (Earcons)** : Utiliser des sons courts pour indiquer une erreur de frappe ou une validation, plutôt qu'une alerte visuelle.
* **API TTS Android** : Permettre à l'utilisateur de choisir la vitesse de lecture (souvent très rapide chez les experts).
* **Bluetooth HID Support** : Assurer une écoute universelle des touches pour supporter tous les types de claviers.

***

# 6. Bibliographie et Ressources de Veille
* [accessibility.google.com](https://www.google.com/search?q=https://accessibility.google.com/)
* [accessibility.orange.com](https://www.google.com/search?q=https://accessibility.orange.com/fr/mobile/)
* [Documentation officielle Android sur l'accessibilité](https://developer.android.com/guide/topics/ui/accessibility?hl=fr)
* [Hable One - Guide d'utilisation pour la saisie en poche](https://www.iamhable.com/en-am)
* [Association Valentin Haüy (AVH) - Fiches techniques sur le matériel adapté](https://magasin.avh.asso.fr/)