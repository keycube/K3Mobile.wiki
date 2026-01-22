# 1. Description du Projet
K3AudioType est une application Android développée en **Java** permettant de s'entraîner à la dactylographie sans regarder l'écran. L'utilisateur écoute une dictée via la synthèse vocale et saisit le texte sur un clavier Bluetooth externe. L'application est optimisée pour une utilisation "nomade" (téléphone dans la poche, écouteurs aux oreilles).

***

# 2. Objectifs de la Mission
* **Dactylographie Aveugle** : Développer la mémoire musculaire en supprimant le retour visuel.

* **Productivité Nomade** : Utiliser les temps de trajet (métro, bus) pour améliorer sa vitesse de frappe.

* **Gamification** : Suivre ses performances via un système de score (mots par minute) et une progression historique.

***

# 3. Spécifications Fonctionnelles
## A. Moteur de Dictée (Sortie Audio)
* **Synthèse Vocale (TTS)** : Utilisation de l'API TextToSpeech d'Android.

* **Paramètres** : Réglage du débit de parole et de la tonalité.

* **Mode Hors-ligne** : Téléchargement préalable des données vocales pour fonctionner sans réseau.

## B. Système de Saisie (Entrée Clavier)
* **Interception Bluetooth** : Capture des événements KeyEvent provenant d'un clavier physique HID.

* **Validation** : Passage automatique ou manuel (touche Entrée) à la phrase suivante.

* **Alertes Sonores** : Bruitages spécifiques pour signaler une erreur de frappe sans avoir à sortir le téléphone.

## C. Calcul des Scores
* **WPM (Words Per Minute)** : Calcul de la vitesse de frappe réelle.

* **Précision** : Taux de réussite basé sur la distance de Levenshtein (nombre de caractères corrects / total).

* **Statistiques** : Enregistrement des records personnels.

***

# 4. Spécifications Techniques
**Architecture logicielle**
* **Langage** : Java (Android SDK).

* **Gestion des données** : Base de données locale Room (Persistance des phrases et des scores).

* **Processus Arrière-plan** : Utilisation d'un Foreground Service pour maintenir l'application active quand l'écran est éteint.

***

# 5. Workflow Utilisateur (Scénario d'usage)
1. **Initialisation** : L'utilisateur connecte son clavier Bluetooth et ses écouteurs.

2. **Configuration** : Choix du niveau de difficulté (mots, phrases courtes ou textes longs) dans l'interface Java.

3. **Mise en poche** : L'utilisateur verrouille son écran. Le Service prend le relais.

4. **Action** :

   * L'app dicte une phrase.
   * L'utilisateur tape sur le clavier Bluetooth.
   * L'app confirme la réussite par un signal sonore et passe à la suite.

5. **Bilan** : En fin de trajet, l'utilisateur consulte ses statistiques de progression sur son tableau de bord.

***

# 6. Roadmap (Évolutions prossibles)
* **Multi-langues** : Ajout de dictionnaires anglais et espagnol.

* **Import Personnalisé** : Possibilité d'importer ses propres fichiers .txt pour les transformer en dictées.

* **Leaderboard** : Comparaison des scores avec d'autres utilisateurs via une base de données distante.