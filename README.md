# Exfil Companion

Une application Windows gratuite pour accompagner tes parties d'Escape from Tarkov, sur ton deuxième écran, par-dessus le jeu ou sur ton téléphone.

> **C'est un projet amateur, gratuit et non officiel.** Il n'y a pas d'entreprise derrière. L'application est encore en phase de test : il peut rester des erreurs, et certaines informations peuvent être en retard sur le jeu.

### [Télécharger Exfil Companion 35 pour Windows](https://github.com/mortyde/exfil-companion/raw/main/telechargement/ExfilCompanion-Setup.exe)

## Nouveautés

**Version 35** : la photo de l'endroit exact s'affiche quand tu passes la souris sur un document du pass.

**Version 34** : les quêtes récentes sont ajoutées (The Guiding Hand, saison UNTAR, Noël), et les prochaines arriveront toutes seules. L'application ne les suit pas encore d'elle-même : tu les marques quand tu les prends. Les objectifs restés en anglais sont traduits en français, et les modificateurs saisonniers sont à jour.

**Version 33** : les documents du pass de la saison 2 s'affichent de nouveau. La Douane est ajoutée, l'Usine, Point zéro et les Bois sont complétés.

**Version 32** : le logo d'Exfil Companion s'affiche dans la barre des tâches de Windows.

**Version 31** : des photos de quête manquantes sont revenues, dont la maison à trouver pour The Cult.

### Version 30

**Quêtes d'histoire**

- Les 10 chapitres sont dans l'application, étape par étape, avec des étoiles roses sur la carte.
- Une seule étape est affichée à la fois pour chaque chapitre. Le reste se déplie si tu en as besoin.
- Les grandes parties avancent toutes seules, d'après les journaux du jeu. Les petites étapes se cochent à la main, parce que le jeu ne les écrit pas dans ses journaux.
- Un avertissement s'affiche avant chaque choix définitif, avec ce que chaque option change pour la suite.

**Prestige**

- Les conditions des 6 niveaux, avec ce qu'il te reste à remplir. Le prestige n'est pas proposé en saisonnier.

**Documents du pass, saison 2**

- Ils remplacent ceux de la saison 1. Chaque document a son propre logo sur la carte, que tu peux masquer.
- Pour l'instant : Douane, Usine, Point zéro et Bois. Les autres cartes se rempliront au fur et à mesure que la communauté trouve les emplacements.

**Mises à jour**

- L'application affiche les nouveautés après chaque mise à jour, et te prévient quand une nouvelle version sort pendant que tu joues.

Le suivi de l'histoire a surtout été essayé en PvE, et certains endroits n'ont qu'une seule source. Si une étape ou un point te semble faux, signale-le dans [Issues](../../issues).

## Ce qu'elle fait

- Cartes interactives : extractions, transits, spawns, boss, portes verrouillées et leurs clés.
- Quêtes synchronisées en PvP, en PvE et en saisonnier.
- Quêtes d'histoire guidées étape par étape, et conditions de chaque prestige.
- Emplacements des documents du pass de la saison en cours.
- Tableau des munitions, objets à garder pour Kappa, derniers signalements des Goons.
- Carte et quêtes en temps réel sur ton téléphone, avec un simple QR code.
- Interface en français, anglais, espagnol, portugais et russe.

## Installer

1. Télécharge [`ExfilCompanion-Setup.exe`](https://github.com/mortyde/exfil-companion/raw/main/telechargement/ExfilCompanion-Setup.exe).
2. Lance le fichier et choisis le dossier d'installation. L'application cherche ensuite Tarkov toute seule. Si elle ne le trouve pas, elle te demande où il est.

Il faut Windows 10 ou 11 en 64 bits et une connexion Internet. Les droits d'administrateur ne sont pas nécessaires.

## Sur ton téléphone

Pour ceux qui ont un seul écran ou une petite configuration : la carte, tes quêtes synchronisées, les Goons, Kappa et les munitions s'affichent sur ton téléphone ou ta tablette, Android ou iPhone. Il n'y a rien à installer dessus.

1. Sur le PC, clique sur **« Sur mon téléphone »**, en haut à gauche, puis sur **« Activer »**.
2. Si Windows demande d'autoriser l'application sur le réseau, accepte. Sinon, le téléphone ne pourra pas se connecter. La demande peut revenir après une mise à jour.
3. Scanne le QR code avec le téléphone, connecté au même Wi-Fi ou au même réseau que le PC.

Tu peux ensuite fermer la fenêtre du PC et garder seulement le téléphone : l'application continue de lire tes quêtes. Le bouton « Agrandir » affiche la carte en plein écran.

- **Ne montre pas le QR code en stream.** Il donne accès à ta carte et à tes quêtes aux appareils de ton réseau. « Changer le code » déconnecte tous les téléphones.
- **Rien ne s'ouvre ?** Vérifie que le téléphone est sur le même réseau, sans VPN ni Wi-Fi invité, et que le pare-feu de Windows autorise Exfil Companion.
- Cette fonction est désactivée tant que tu ne l'actives pas. Elle passe par ton réseau local, sans chiffrement : utilise-la chez toi, pas sur un Wi-Fi public.

## L'ouvrir par-dessus le jeu

Pratique avec un seul écran : devant Tarkov, appuie sur **F1** pour afficher l'application par-dessus le jeu, puis encore une fois pour la ranger. Tu peux choisir une autre touche dans « Affichage de la carte », à la ligne « Ouvrir en jeu ».

Pour que ça marche :

- Tarkov doit être en mode **sans bordure**.
- Tarkov et son launcher doivent être lancés **sans le mode administrateur**. Sinon, Windows empêche l'application de recevoir la touche. Ferme les deux, puis relance-les normalement.

Si rien ne s'ouvre, regarde la ligne sous « Ouvrir en jeu » : elle indique si Tarkov a été vu et si la touche a été reçue.

## Windows ou l'antivirus affiche une alerte

C'est possible, et voici pourquoi :

- **Le fichier n'est pas signé.** Une signature reconnue par Windows passe par un certificat, souvent payant, que ce projet amateur n'a pas. Windows peut donc indiquer « éditeur inconnu ».
- **L'application est peu connue.** Windows SmartScreen se méfie des fichiers que peu de gens ont téléchargés.
- **Sa forme peut surprendre un antivirus.** Tout le programme tient dans un seul fichier, il se lance avec Windows pour s'ouvrir en même temps que Tarkov, et il se met à jour tout seul. Certains antivirus trouvent ces comportements suspects, même quand le programme est sans danger.

Avant d'installer :

1. **Télécharge seulement depuis cette page.** Méfie-toi des copies envoyées en message privé ou publiées ailleurs.
2. **Vérifie l'empreinte du fichier.** Dans le dossier du téléchargement, ouvre un terminal et tape :

   ```
   certutil -hashfile ExfilCompanion-Setup.exe SHA256
   ```

   Pour la version 35, le résultat doit être exactement :

   ```
   a824fe174317e7ff80a2b3d96f9334183b1b22eb99dfcd96d2d171ed13b15728
   ```

   S'il est différent, n'ouvre pas le fichier. Cette vérification prouve que le fichier est bien celui publié ici.
3. **Fais-le analyser si tu veux un autre avis**, par exemple sur [VirusTotal](https://www.virustotal.com).

Si SmartScreen s'affiche et que l'empreinte est la bonne, tu peux choisir « Informations complémentaires », puis « Exécuter quand même ».

**Ne désactive pas ton antivirus pour installer l'application.** S'il bloque le fichier et que tu as un doute, ne l'installe pas et signale-le dans [Issues](../../issues) avec le nom de l'antivirus et le message affiché.

## Ce qu'elle fait sur ton PC

- Elle lit les fichiers journaux que Tarkov écrit sur ton disque. C'est ainsi qu'elle connaît tes quêtes et ta map.
- Pour le raccourci en jeu, elle regarde quel programme est devant et si ta touche est enfoncée.
- Si tu actives la carte sur téléphone, elle répond aux appareils de ton réseau local qui ont lu le QR code. Ils ne peuvent ni voir tes fichiers, ni changer les réglages du PC.
- Elle ne modifie aucun fichier du jeu, ne lit pas sa mémoire et ne montre pas ta position sur la carte.
- Elle se lance avec Windows, s'ouvre avec Tarkov et se ferme avec lui.
- Elle télécharge des cartes, des images et des données sur Internet, surtout depuis tarkov.dev. Elle n'a pas de compte et n'envoie ni tes journaux ni tes quêtes.
- Tes réglages restent dans `%LOCALAPPDATA%\Exfil Companion`.

Battlestate Games n'a pas validé cette application. Comme pour tout outil non officiel, c'est à toi de décider si tu veux l'utiliser.

## Mises à jour

L'application cherche une nouvelle version au démarrage, puis toutes les 30 minutes. Pendant une partie, elle te prévient seulement : la mise à jour s'installe toute seule quand tu fermes Tarkov. Tu n'as rien à faire. Elle garde tes réglages et tes quêtes, et refuse tout fichier qui n'a pas été authentifié par l'auteur.

## Désinstaller

Passe par les paramètres de Windows, puis « Applications ». Tes réglages sont gardés, sauf si tu demandes de les effacer.

## Le code

Le code n'est pas publié. Cette page contient seulement l'application à télécharger. Merci de ne pas la modifier ni la redistribuer.

## Crédits

- Données, images et cartes : [tarkov.dev](https://tarkov.dev). Les plans des cartes sont sous licence CC BY-NC-SA 4.0.
- Photos des lieux de quête et documents du pass : [wiki Escape from Tarkov](https://escapefromtarkov.fandom.com).
- Quêtes d'histoire :
  - Données de [tarkov-data-overlay](https://github.com/tarkovtracker-org/tarkov-data-overlay) par TarkovTracker.org, sous licence [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), adaptées et traduites, reprises depuis [stammtisch-tracker-overlay](https://github.com/miwidot/stammtisch-tracker-overlay).
  - Emplacements de [tarkov-quest-data](https://github.com/szepiz/tarkov-quest-data).
  - Informations du [wiki Escape from Tarkov](https://escapefromtarkov.fandom.com) et de ses contributeurs, sous licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
  - Emplacements vérifiés avec [tarkov-atlas](https://github.com/xiaodu2638/tarkov-atlas), sous licence MIT.
- Lien entre les photos et les étapes de quête : [tarkov-atlas](https://github.com/liljasonpham/tarkov-atlas).
- Suivi des Goons, en lien dans l'application : [goon-tracker.com](https://www.goon-tracker.com).

Exfil Companion n'est ni affilié à Battlestate Games, ni approuvé par eux. Escape from Tarkov est une marque de Battlestate Games.

© 2026 Mortyde
