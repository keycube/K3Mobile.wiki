# 1. Le Foreground Service
C'est l'élément le plus critique. L’application doit continuer de tourner même si le téléphone est éteint.
* **Le concept** : Je dois créer un service qui tourne en "premier plan".
* **L'intérêt** : Cela permet à l'application de rester active même si l'écran est éteint. Une notification restera visible sur ton écran de verrouillage pour indiquer que l'exercice est en cours.


***

# 2. Le Moteur Audio (TTS)
L’ application doit pouvoir transformer du texte en son de manière fluide.
* **Préparation des voix** : Il faut s'assurer que les packs de langue française sont installés sur le téléphone pour éviter d'avoir besoin d'internet dans le métro.
* **Gestion du débit** : Prévoir un réglage pour que la voix parle plus ou moins vite selon le niveau de l'utilisateur.
* **Files d'attente** : Le système doit savoir s'il doit interrompre une phrase ou attendre la fin de la précédente avant d'en dire une nouvelle.


***

# 3. La Base de Données (Room/SQLite)
Il faut un système de stockage organisé.
* **Contenu** : Une table avec des mots simples, une autre avec des phrases complexes, et une troisième avec des citations célèbres.
* **Progression** : Une table dédiée aux scores (Date, Vitesse, Précision). Cela pourrait permettre de générer des graphiques de progression plus tard.
* **Mode Hors-ligne** : Tout doit être stocké localement dans le téléphone pour fonctionner sous terre (métro/tunnel).


***

# 4. Interception du Clavier Bluetooth
C'est ici que l'application devient un jeu de rapidité.
* **Écoute des touches** : L'application doit "écouter" chaque pression de touche sur le clavier physique.
* **Comparaison en temps réel** : Le programme compare le caractère qui vient d’être tapé avec le caractère attendu.
* **Feedback sonore** : Comme tu ne regardes pas l'écran, l'application pourrait émettre un petit "clic" différent ou un son d'erreur si tu te trompes de touche.


***

# 5. Logique du Jeu
Voici le déroulement d'une session type dans les transports :
1. **Lancement** : On connecte le clavier, on lance l'application et on met le téléphone en poche.
2. **Annonce** : L'application dit : "Prêt ? Phrase numéro 1".
3. **Dictée** : Elle énonce la phrase.
4. **Saisie** : On tape. Dès qu’on appuie sur la touche "Entrée", la saisie est validée.
5. **Verdict** : L'application annonce ton score à l'oral (ex: "Sans faute, 45 mots par minute").
6. **Boucle** : Elle passe à la phrase suivante.


***

# 6. Les Défis de Conception à anticiper
* **La gestion des fautes** : Si l’utilisateur se trompe, est-ce que l'application s'arrête et attend la correction ? Ou est-ce qu'elle continue et compte un malus ? (Le plus simple est le malus).
* **L'autonomie** : Le Bluetooth et la synthèse vocale consomment de l'énergie. Il faudra optimiser le service pour ne pas vider la batterie durant le trajet.
* **La reconnexion automatique** : Si le clavier se déconnecte brièvement à cause d'interférences, l'application doit pouvoir se remettre en pause et te prévenir vocalement.

