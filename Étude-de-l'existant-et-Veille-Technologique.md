# 1. Technologies au cœur du projet
Pour que l'application soit performante, elle doit s'appuyer sur des briques technologiques spécifiques à Android et au traitement de texte.

## A. Synthèse Vocale (Text-To-Speech - TTS)
L'API `android.speech.tts` est le moteur principal. Elle permet de transformer les chaînes de caractères de la base de données en flux audio.

* **Fonctionnement** : Elle utilise des moteurs de synthèse (comme Google Speech Services) installés sur le système.

## B. Gestion des périphériques (Bluetooth HID)
Le clavier Bluetooth communique via le profil HID (Human Interface Device). Android traite ces entrées comme des événements clavier physiques via la classe KeyEvent.

## C. Algorithmique : Calcul de la précision
Pour comparer ce que l'utilisateur écrit par rapport à la phrase dictée, l'algorithme de référence est la Distance de Levenshtein. Elle calcule le nombre minimal de modifications (ajout, suppression, remplacement) pour transformer une chaîne A en une chaîne B.


***


# 2. Projets et Applications Similaires
L'analyse de l'existant permet d'identifier les forces et faiblesses des solutions actuelles.

## A. Applications de dactylographie grand public
* **Monkeytype (Open Source)** : La référence sur navigateur. Très complet en termes de statistiques (WPM, Burst, Raw).

   * Limitation : Nécessite un retour visuel permanent.

* **TypingClub** : Plateforme éducative pour apprendre le "Touch Typing".

   * Limitation : Pas optimisée pour l'usage mobile "en poche".

## B. Projets axés sur l'accessibilité
* **Hable One** : Un clavier physique innovant pour smartphone conçu pour les non-voyants. Leur écosystème inclut des méthodes d'apprentissage de saisie rapide sans regarder l'écran.

* **Dotty (Learning Braille)** : Application mobile pour apprendre le braille, utilisant des retours haptiques (vibrations) et audio.


***


# 3. Veille sur l'accessibilité (Normes)
Il est crucial de suivre les recommandations internationales pour garantir que l'application soit utilisable par tous.

* **WCAG 2.2 (Web Content Accessibility Guidelines)** : Bien que ce soient des normes Web, elles dictent les principes de "Perceptibilité" et d' "Utilisabilité" que nous appliquons au mobile.

* **Orange Accessibility Guidelines** : Un guide pratique d'Orange très réputé pour les développeurs Android afin de rendre les applications réellement inclusives.


***

# 4. Sources
* [Documentation officielle Android - TextToSpeech](https://developer.android.com/reference/android/speech/tts/TextToSpeech)
* [Android Developers - Handling Keyboard Input](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/commands?hl=fr)
* [Levenshtein Distance - NIST (National Institute of Standards and Technology)](https://xlinux.nist.gov/dads/HTML/Levenshtein.html)
* [Monkeytype GitHub Repository](https://github.com/monkeytypegame/monkeytype)
* [Hable One - Assistance et Apprentissage](https://www.iamhable.com/support)](https://www.iamhable.com/en-am/pages/support)
* [ResearchGate - Mobile Learning for Visually Impaired](https://www.researchgate.net/publication/321319458_Designing_Mobile_Applications_For_Visually_Impaired_People)
* [W3C - Web Accessibility Initiative](https://www.w3.org/WAI/standards-guidelines/wcag/)
* [Orange Accessibility Design Guidelines](https://a11y-guidelines.orange.com/en/mobile/)
