# 💬 Chat & Fichiers P2P — Démo Nuit de l'Info

Ce projet est une application web décentralisée permettant d'échanger des messages texte, des fichiers et des notes vocales directement entre navigateurs (**Peer-to-Peer**), sans passer par un serveur central de stockage de données.

---

## 🏗️ Architecture et Principe de Fonctionnement

L'application repose sur **WebRTC** (via une bibliothèque de signalisation décentralisée comme *Trystero* utilisant des relais WebSocket/BitTorrent publics) :
1. **Signalisation (Découverte)** : Les navigateurs utilisent brièvement des serveurs WebSocket publics (`longhorn.bgp.rodeo`, `strfry.openhoofd.nl`) uniquement pour se trouver et échanger leurs adresses réseau.
2. **Connexion Directe (P2P)** : Une fois la connexion établie, un tunnel direct est créé entre les pairs (`WebRTC DataChannel`). Aucune donnée (message, fichier, audio) ne transite par un serveur tiers : tout reste privé et chiffré de bout en bout.

---

## 🚀 Étapes de Mise en Œuvre et Démonstration

### Étape 1 : Développement de l'interface et de la logique P2P
* **Principe** : Concevoir une application autonome dans un seul fichier `index.html` contenant la structure HTML, le style CSS et la logique JavaScript (gestion du DOM, sécurité contre les failles XSS avec `escapeHtml`, et gestion des flux P2P).
* **Ce que je fais** : J'édite le fichier `index.html` dans Visual Studio Code. J'implémente les fonctions d'affichage (`addMessage`, `addSystemMessage`) qui distinguent mes propres messages (`Moi`) de ceux reçus par les pairs, tout en sécurisant l'affichage du texte brut.

![Code source dans VS Code](cap1.png)

---

### Étape 2 : Lancement d'un serveur HTTP local
* **Principe** : Les modules JavaScript modernes (`<script type="module">`) et les API WebRTC nécessitent d'être servis via le protocole `HTTP` ou `HTTPS` (et non ouverts directement via `file://`) pour des raisons de sécurité imposées par les navigateurs.
* **Ce que je fais** : Dans le terminal intégré de VS Code, j'exécute la commande `python -m http.server 8000` dans le dossier du projet (`nuit de l'info`). Cela démarre un serveur web local accessible sur le port `8000`.

![Démarrage du serveur local Python](cap2.png)

---

### Étape 3 : Connexion de deux clients (Pairs) en local
* **Principe** : Chaque onglet ou navigateur ouvert sur l'application génère un identifiant unique aléatoire (ex: `MBNr`, `rMn6`) et rejoint automatiquement la même "salle" virtuelle. Dès qu'un second pair se connecte, la liaison P2P s'établit.
* **Ce que je fais** : J'ouvre deux navigateurs différents côte à côte (Brave à gauche, Microsoft Edge à droite) sur l'adresse `http://localhost:8000`. L'interface passe au vert avec le statut **"Connecté — 2 personne(s) dans la salle"** et affiche une notification système indiquant qu'un pair a rejoint la session.

![Connexion de deux navigateurs en P2P](cap3.png)

---

### Étape 4 : Analyse du trafic réseau (Preuve du P2P)
* **Principe** : Pour prouver que les échanges sont véritablement Peer-to-Peer et ne reposent pas sur une base de données centrale ou des requêtes HTTP classiques, on inspecte les requêtes réseau du navigateur.
* **Ce que je fais** : J'ouvre les outils de développement (**DevTools** -> onglet **Network / Réseau**) sur le navigateur de gauche afin de surveiller en temps réel les paquets qui transitent lors de l'utilisation de l'application.

![Ouverture de l'inspecteur réseau](cap4.png)

---

### Étape 5 : Envoi d'un message texte instantané
* **Principe** : L'envoi d'un message déclenche la transmission d'un paquet de données directement dans le tunnel WebRTC établi entre les deux navigateurs, sans générer de nouvelle requête HTTP vers le serveur Python local.
* **Ce que je fais** : Depuis le navigateur de gauche, j'écris `"hello"` et je clique sur **Envoyer**. Le message s'affiche instantanément chez moi sous le nom `Moi : hello`. Dans l'onglet *Network*, on observe uniquement les connexions WebSocket initiales de signalisation, confirmant qu'aucun serveur n'a stocké le message.

![Envoi d'un message depuis le premier pair](cap5.png)

---

### Étape 6 : Réception en temps réel et échange bidirectionnel
* **Principe** : La communication est bidirectionnelle (*Full-Duplex*). Le pair récepteur écoute les événements entrants sur le canal de données et met à jour son interface dynamiquement avec l'identifiant de l'expéditeur.
* **Ce que je fais** : 
  1. Sur le navigateur de droite (Edge), le message `"hello"` apparaît instantanément avec l'identifiant du pair émetteur (`rMn6 : hello`), sans aucun rechargement de page.

![Réception du message sur le second pair](cap6-1.png)

  2. Je réponds ensuite `"hello"` depuis le navigateur de droite : les deux fenêtres affichent désormais l'historique complet de la conversation synchronisée en temps réel.

![Conversation bidirectionnelle synchronisée](cap6-3.png)

---

### Étape 7 : Sélection d'un fichier local pour le transfert P2P
* **Principe** : L'API `FileReader` / `Blob` du navigateur permet de lire un fichier local en mémoire, de le découper en morceaux (*chunks*) si nécessaire, et de l'envoyer sous forme binaire à travers le canal WebRTC.
* **Ce que je fais** : Je clique sur l'icône trombone (📎) de l'interface. L'explorateur de fichiers de Windows s'ouvre, et je sélectionne un fichier local (comme `index (1).html` ou `cap1.png`) à partager avec mon interlocuteur.

![Sélection d'un fichier dans l'explorateur](cap7.png)

---

### Étape 8 : Transfert et téléchargement direct de fichiers
* **Principe** : Une fois le fichier reçu par le pair destinataire, son navigateur reconstitue les données en mémoire et génère une URL locale temporaire (`blob:http://localhost:8000/...`), permettant un téléchargement immédiat sans upload sur le web.
* **Ce que je fais** : J'envoie successivement `index (1).html` depuis la fenêtre de droite et `cap1.png` depuis la fenêtre de gauche. Chaque utilisateur voit apparaître un lien cliquable (`Télécharger index (1).html`, `Télécharger cap1.png`) prêt à être enregistré sur son ordinateur.

![Partage de fichiers bidirectionnel](cap8.png)

---

### Étape 9 : Enregistrement et envoi de messages vocaux
* **Principe** : Grâce à l'API `MediaRecorder` du navigateur, l'application capture le flux audio du microphone, l'encode en fichier audio binaire, et le transmet via le même mécanisme P2P que les fichiers.
* **Ce que je fais** : Je clique sur l'icône microphone (🎤), j'enregistre un message vocal de 5 secondes, puis je l'envoie. Un lecteur audio HTML5 intégré (`0:01 / 0:05`) apparaît directement dans le fil de discussion des deux navigateurs, permettant d'écouter la note vocale instantanément.

![Envoi et lecture de notes vocales P2P](cap9.png)