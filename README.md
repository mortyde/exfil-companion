# Exfil Companion

Une application Windows gratuite pour accompagner tes parties d'Escape from Tarkov, sur ton deuxième écran ou par-dessus le jeu.

> **C'est un projet amateur, gratuit et non officiel.** Il n'y a pas d'entreprise derrière. L'application est encore en phase de test : il peut rester des erreurs, et certaines informations peuvent être en retard sur le jeu.

### [Télécharger Exfil Companion 22 pour Windows](https://github.com/mortyde/exfil-companion/raw/main/telechargement/ExfilCompanion-Setup.exe)

## Ce qu'elle fait

- Cartes interactives : extractions, transits, spawns, boss, portes verrouillées et leurs clés.
- Quêtes synchronisées en PvP, en PvE et en saisonnier.
- Tableau des munitions, objets à garder pour Kappa, derniers signalements des Goons.
- Interface en français, anglais, espagnol, portugais et russe.

## Installer

1. Télécharge [`ExfilCompanion-Setup.exe`](https://github.com/mortyde/exfil-companion/raw/main/telechargement/ExfilCompanion-Setup.exe).
2. Lance le fichier et choisis le dossier d'installation. L'application cherche ensuite Tarkov toute seule. Si elle ne le trouve pas, elle te demande où il est.

Il faut Windows 10 ou 11 en 64 bits et une connexion Internet. Les droits d'administrateur ne sont pas nécessaires.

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

   Pour la version 22, le résultat doit être exactement :

   ```
   d1db3934db6aa65c1ff9b3ec5cc27f418af5769a098821a33cf54dca8e5347ec
   ```

   S'il est différent, n'ouvre pas le fichier. Cette vérification prouve que le fichier est bien celui publié ici.
3. **Fais-le analyser si tu veux un autre avis**, par exemple sur [VirusTotal](https://www.virustotal.com).

Si SmartScreen s'affiche et que l'empreinte est la bonne, tu peux choisir « Informations complémentaires », puis « Exécuter quand même ».

**Ne désactive pas ton antivirus pour installer l'application.** S'il bloque le fichier et que tu as un doute, ne l'installe pas et signale-le dans [Issues](../../issues) avec le nom de l'antivirus et le message affiché.

## Ce qu'elle fait sur ton PC

- Elle lit les fichiers journaux que Tarkov écrit sur ton disque. C'est ainsi qu'elle connaît tes quêtes et ta map.
- Pour le raccourci en jeu, elle regarde quel programme est devant et si ta touche est enfoncée.
- Elle ne modifie aucun fichier du jeu, ne lit pas sa mémoire et ne montre pas ta position sur la carte.
- Elle se lance avec Windows, s'ouvre avec Tarkov et se ferme avec lui.
- Elle télécharge des cartes, des images et des données sur Internet, surtout depuis tarkov.dev. Elle n'a pas de compte et n'envoie ni tes journaux ni tes quêtes.
- Tes réglages restent dans `%LOCALAPPDATA%\Exfil Companion`.

Battlestate Games n'a pas validé cette application. Comme pour tout outil non officiel, c'est à toi de décider si tu veux l'utiliser.

## Mises à jour

L'application cherche une nouvelle version au démarrage, puis toutes les 30 minutes, jamais pendant une partie. Elle garde tes réglages et tes quêtes, et refuse tout fichier qui n'a pas été authentifié par l'auteur.

## Désinstaller

Passe par les paramètres de Windows, puis « Applications ». Tes réglages sont gardés, sauf si tu demandes de les effacer.

## Le code

Le code n'est pas publié. Cette page contient seulement l'application à télécharger. Merci de ne pas la modifier ni la redistribuer.

## Crédits

- Données, images et cartes : [tarkov.dev](https://tarkov.dev). Les plans des cartes sont sous licence CC BY-NC-SA 4.0.
- Photos des lieux de quête : [wiki Escape from Tarkov](https://escapefromtarkov.fandom.com).
- Lien entre les photos et les étapes de quête : [tarkov-atlas](https://github.com/liljasonpham/tarkov-atlas).
- Suivi des Goons, en lien dans l'application : [goon-tracker.com](https://www.goon-tracker.com).

Exfil Companion n'est ni affilié à Battlestate Games, ni approuvé par eux. Escape from Tarkov est une marque de Battlestate Games.

© 2026 Mortyde
