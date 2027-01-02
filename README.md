<p align="center">
  <img width="531" alt="Retro Deluxe Builder" src="https://github.com/user-attachments/assets/5a9d3df5-0042-4fcc-95d9-406ffcd861b6" />
</p>

<p align="center">
  <img width="200" alt="Logo" src="https://github.com/user-attachments/assets/6500d719-1ddf-451e-a532-a0452be8fd6e" />
</p>

<p align="center"><a href="#français">Français</a> | <a href="#english">English</a></p>

# Français

Retro Deluxe Builder est un programme Windows qui fabrique Mario Kart Retro Deluxe 3DS à partir de ton propre disque de Mario Kart Wii (USA).<br>
Il prépare les outils, convertit le disque, installe les circuits et copie le jeu dans Azahar, étape par étape.<br>
La version modifiée ajoute aussi des corrections et des nouveautés : personnages en métal, véhicules en or, pièces rouges à trouver, records de contre-la-montre, fonds de licence, notes des Grands Prix...<br>
Les mises à jour se font en un clic depuis le programme.<br>
Aucun fichier de Nintendo n'est fourni : il faut ta propre copie du jeu. Projet de fan non officiel, basé sur Retro Deluxe d'Epic0522.

## Deux versions au choix

| | Version modifiée | Version Base |
|---|---|---|
| **Fichier à télécharger** | `RetroDeluxeBuilder.zip` | `RetroDeluxeBuilderBase.zip` |
| **Contenu** | Le jeu avec tous mes ajouts | Le jeu de base, avec seulement les corrections et les fichiers manquants |
| **Dossier du jeu** | `3ds\rd-3ds` | `3ds\rdbase` |

Les deux jeux peuvent être installés ensemble : chacun a ses propres sauvegardes.<br>
N'utilise pas les deux builders en même temps.

**[Télécharger la dernière version](https://github.com/Squixyz/Retro-Deluxe-Builder/releases/latest)**

## Requis

- Windows 10 ou 11 (64 bits)
- [Azahar](https://azahar-emu.org) (facultatif)
- Ton propre disque Mario Kart Wii USA (RMCE01), en `.iso` ou `.wbfs`

<details>
<summary><b>Version modifiée : obtenir le builder et fabriquer le jeu</b></summary>

### Avant de commencer

- Windows 10 ou 11 (64 bits) et une bonne connexion
- 80 Go libres (estimation), sur un disque du PC, pas un disque réseau
- Azahar, installé et ouvert au moins une fois : https://azahar-emu.org
- L'image de ton propre disque Mario Kart Wii USA (RMCE01), en .iso ou .wbfs<br>Les versions Europe et Japon ne marchent pas

### 1. Télécharger

Va sur <https://github.com/Squixyz/Retro-Deluxe-Builder/releases/latest>
et prends `RetroDeluxeBuilder.zip` (pas « Source code »).

### 2. Extraire

Clic droit sur le ZIP > « Extraire tout ».<br>
Ne lance rien depuis l'intérieur du ZIP et ne déplace pas le dossier « scripts ».

### 3. Ouvrir

Dans le dossier extrait, double-clique sur COMPILER.bat.<br>
Il fabrique `RetroDeluxeBuilder.exe`, puis l'ouvre.<br>
Windows peut afficher un avertissement, car le programme n'est pas signé.<br>
Le code complet est dans le dossier « source » si tu veux le vérifier.

### 4. Installer Ubuntu (si le programme le propose)

Accepte, puis choisis un nom et un mot de passe.<br>
Le mot de passe ne s'affiche pas quand tu l'écris, c'est normal.<br>
Redémarre le PC si Windows le demande, puis rouvre le programme.

### 5. Construire

Choisis ton disque, vérifie le dossier « sdmc » d'Azahar,
ferme Azahar, puis clique sur « Construire / Reprendre ».

### 6. Attendre

Ça prend plusieurs heures : lance-le plutôt le soir.<br>
Désactive la mise en veille et laisse le PC branché.<br>
Tu peux arrêter : les étapes terminées sont gardées.

### 7. Jouer

Dans Azahar : Fichier > Charger un fichier, puis choisis `rd-3ds.3dsx` dans le dossier `3ds\rd-3ds`.

### En cas de problème

- Clique de nouveau sur « Construire / Reprendre » : ça repart où ça s'est arrêté
- Des circuits manquent : « Refaire les circuits en erreur »
- Ça recommence : envoie le fichier `%LocalAppData%\RetroDeluxeBuilder\journal.txt`

### Mises à jour

Le programme les propose à l'ouverture. Ferme Azahar et accepte :
les circuits ne sont pas refaits.

</details>

<details>
<summary><b>Version Base : obtenir le builder et fabriquer le jeu</b></summary>

### Avant de commencer

- Windows 10 ou 11 (64 bits) et une bonne connexion
- Espace libre, sur un disque du PC, pas un disque réseau :
  - **Première installation** : 80 Go (estimation), comme la version modifiée
  - **Version modifiée déjà installée** : environ 10 Go de plus
- Azahar, installé et ouvert au moins une fois : https://azahar-emu.org
- L'image de ton propre disque Mario Kart Wii USA (RMCE01), en .iso ou .wbfs<br>Les versions Europe et Japon ne marchent pas

### 1. Télécharger

Va sur <https://github.com/Squixyz/Retro-Deluxe-Builder/releases/latest>
et prends `RetroDeluxeBuilderBase.zip` (pas « Source code »).

### 2. Extraire

Clic droit sur le ZIP > « Extraire tout ».<br>
Ne lance rien depuis l'intérieur du ZIP et ne déplace pas le dossier « scripts ».

### 3. Ouvrir

Dans le dossier extrait, double-clique sur COMPILER.bat.<br>
Il fabrique `RetroDeluxeBuilderBase.exe`, puis l'ouvre.<br>
Windows peut afficher un avertissement, car le programme n'est pas signé.<br>
Le code complet est dans le dossier « source » si tu veux le vérifier.

### 4. Installer Ubuntu (si le programme le propose)

Accepte, puis choisis un nom et un mot de passe.<br>
Le mot de passe ne s'affiche pas quand tu l'écris, c'est normal.<br>
Redémarre le PC si Windows le demande, puis rouvre le programme.

### 5. Construire

Choisis ton disque, vérifie le dossier « sdmc » d'Azahar,
ferme Azahar et l'autre builder, puis clique sur « Construire / Reprendre ».

### 6. Attendre

Première installation : ça prend plusieurs heures, lance-le plutôt le soir.<br>
Version modifiée déjà installée : c'est beaucoup plus court, le disque et les circuits ne sont pas reconvertis.<br>
Désactive la mise en veille et laisse le PC branché.<br>
Tu peux arrêter : les étapes terminées sont gardées.

### 7. Jouer

Dans Azahar : Fichier > Charger un fichier, puis choisis `rd-3ds.3dsx` dans le dossier `3ds\rdbase`.

### En cas de problème

- Clique de nouveau sur « Construire / Reprendre » : ça repart où ça s'est arrêté
- Des circuits manquent : « Refaire les circuits en erreur »
- Ça recommence : envoie le fichier `%LocalAppData%\RetroDeluxeBuilderBase\journal.txt`

### Mises à jour

Le programme les propose à l'ouverture. Ferme Azahar et accepte :
les circuits ne sont pas refaits.

</details>

<details>
<summary><b>Tous les ajouts de la version modifiée et de mon builder</b></summary>

### Récompenses
- **24 personnages en métal**, avec des reflets, qui se débloquent console par console :
  - **Bronze, argent et or** : avec 1 étoile ou plus dans les coupes 50cc, 100cc et 150cc, ou en battant les temps cibles
  - **Rubis** : avec les pièces rouges
- **36 véhicules en or**, à débloquer avec les coupes du mode miroir
- **L / R** pour choisir entre les couleurs normales et le métal
- Écran de félicitations à chaque déblocage, et page spéciale qui montre ta progression

### Free Roam
- **8 pièces rouges par circuit**, avec un compteur pendant la partie
- Liste des pièces trouvées avec **Y** sur l'écran des licences
- **Compteur `0/8`** à côté de chaque circuit

### Licence
- Vrais logos des coupes et nom de la console dans le tableau
- **Note du Grand Prix** (étoiles et lettres)
- **Fond d'écran au choix** derrière le Mii, avec tes propres images si tu veux
- **Cadre doré et textes jaunes** à 100 %

### Contre-la-montre
- Page avec **tous tes meilleurs temps**
- Temps **bronze, argent et or** à battre sur chaque circuit

### Conduite
- **Rail grind** sur les murets
- **Deltaplane** et sons de remplacement créés pour la build

### Menus et images
- Vrais noms des circuits et des coupes
- Logo différent pour chaque coupe
- Écran titre plus doux
- Images, textes et polices manquants ajoutés
- Icône de la plume, avec ta propre image possible
- Nom et icône du jeu dans Azahar et Discord

### Corrections (aussi dans la version Base)
- Plantages connus corrigés
- **Lakitu** ne te reprend plus en boucle
- Les grands sauts ne comptent plus comme des chutes
- Un petit saut ne te fait plus changer de route par erreur
- Certains sols manquants sont redevenus solides
- Un circuit en erreur ne bloque plus toute la construction

### Le builder Windows
- Construction du jeu en quelques clics, en **français et en anglais**
- Arrêt et **reprise** possibles
- Attend les pauses demandées par le site des circuits
- **Mises à jour automatiques** depuis GitHub
- Boutons pour réinstaller les corrections ou refaire les circuits en erreur

</details>

## ⚠️ Important : jouer sur une vraie 3DS

Un seul fichier ne doit pas être copié sur la console : dspfirm.cdc. Il se trouve à côté de rd-3ds ou rdbase, dans le dossier « 3ds ». Celui fourni par Azahar est un faux fichier vide ; il couperait le son sur une véritable console 3DS et, s'il venait à remplacer le vôtre, d'autres applications « homebrew » perdraient également leur son.

`3ds\` ~~dspfirm.cdc~~

---

# English

Retro Deluxe Builder is a Windows program that builds Mario Kart Retro Deluxe 3DS from your own Mario Kart Wii disc (USA).<br>
It sets up the tools, converts the disc, installs the courses and copies the game to Azahar, step by step.<br>
The modded version also adds fixes and new features: metal characters, golden vehicles, red coins to find, time trial records, license backgrounds, Grand Prix grades...<br>
Updates install in one click from the program.<br>
No Nintendo files are included: you need your own copy of the game. Unofficial fan project, based on Retro Deluxe by Epic0522.

## Two versions to choose from

| | Modded version | Base version |
|---|---|---|
| **File to download** | `RetroDeluxeBuilder.zip` | `RetroDeluxeBuilderBase.zip` |
| **Content** | The game with everything I added | The base game, with only the fixes and the missing files |
| **Game folder** | `3ds\rd-3ds` | `3ds\rdbase` |

Both games can be installed together: each one has its own saves.<br>
Don't use both builders at the same time.

**[Download the latest version](https://github.com/Squixyz/Retro-Deluxe-Builder/releases/latest)**

## Required

- Windows 10 or 11 (64-bit)
- [Azahar](https://azahar-emu.org) (optional)
- Your own Mario Kart Wii USA disc (RMCE01), as `.iso` or `.wbfs`

<details>
<summary><b>Modded version: get the builder and build the game</b></summary>

### Before you start

- Windows 10 or 11 (64-bit) and a good internet connection
- About 80 GB of free space (estimate), on a drive in your PC, not a network drive
- Azahar, installed and opened at least once: https://azahar-emu.org
- An image of your own US Mario Kart Wii disc (RMCE01), as .iso or .wbfs<br>The European and Japanese versions do not work

### 1. Download

Go to <https://github.com/Squixyz/Retro-Deluxe-Builder/releases/latest>
and get `RetroDeluxeBuilder.zip` (not "Source code").

### 2. Extract

Right-click the ZIP > "Extract All".<br>
Don't run anything from inside the ZIP, and don't move the "scripts" folder.

### 3. Open

In the extracted folder, double-click COMPILER.bat.<br>
It creates `RetroDeluxeBuilder.exe`, then opens it.<br>
Windows may show a warning because the program is not signed.<br>
The full code is in the "source" folder if you want to check it.

### 4. Install Ubuntu (if the program offers to)

Accept, then choose a username and a password.<br>
The password stays invisible while you type it. This is normal.<br>
Restart your PC if Windows asks, then open the program again.

### 5. Build

Choose your disc image, check the Azahar "sdmc" folder,
close Azahar, then click "Build / Resume".

### 6. Wait

This takes several hours, so it's best to run it overnight.<br>
Turn off sleep mode and keep the PC plugged in.<br>
You can stop at any time: finished steps are kept.

### 7. Play

In Azahar: File > Load File, then choose `rd-3ds.3dsx` in the `3ds\rd-3ds` folder.

### If something goes wrong

- Click "Build / Resume" again: it continues where it stopped
- Some courses are missing: "Retry failed courses"
- It keeps happening: send the file `%LocalAppData%\RetroDeluxeBuilder\journal.txt`

### Updates

The program offers them when it opens. Close Azahar and accept:
the courses are not rebuilt.

</details>

<details>
<summary><b>Base version: get the builder and build the game</b></summary>

### Before you start

- Windows 10 or 11 (64-bit) and a good internet connection
- Free space, on a drive in your PC, not a network drive:
  - **First install**: 80 GB (estimate), same as the modded version
  - **Modded version already installed**: about 10 GB more
- Azahar, installed and opened at least once: https://azahar-emu.org
- An image of your own US Mario Kart Wii disc (RMCE01), as .iso or .wbfs<br>The European and Japanese versions do not work

### 1. Download

Go to <https://github.com/Squixyz/Retro-Deluxe-Builder/releases/latest>
and get `RetroDeluxeBuilderBase.zip` (not "Source code").

### 2. Extract

Right-click the ZIP > "Extract All".<br>
Don't run anything from inside the ZIP, and don't move the "scripts" folder.

### 3. Open

In the extracted folder, double-click COMPILER.bat.<br>
It creates `RetroDeluxeBuilderBase.exe`, then opens it.<br>
Windows may show a warning because the program is not signed.<br>
The full code is in the "source" folder if you want to check it.

### 4. Install Ubuntu (if the program offers to)

Accept, then choose a username and a password.<br>
The password stays invisible while you type it. This is normal.<br>
Restart your PC if Windows asks, then open the program again.

### 5. Build

Choose your disc image, check the Azahar "sdmc" folder,
close Azahar and the other builder, then click "Build / Resume".

### 6. Wait

First install: this takes several hours, so it's best to run it overnight.<br>
Modded version already installed: this is much shorter, the disc and the courses are not converted again.<br>
Turn off sleep mode and keep the PC plugged in.<br>
You can stop at any time: finished steps are kept.

### 7. Play

In Azahar: File > Load File, then choose `rd-3ds.3dsx` in the `3ds\rdbase` folder.

### If something goes wrong

- Click "Build / Resume" again: it continues where it stopped
- Some courses are missing: "Retry failed courses"
- It keeps happening: send the file `%LocalAppData%\RetroDeluxeBuilderBase\journal.txt`

### Updates

The program offers them when it opens. Close Azahar and accept:
the courses are not rebuilt.

</details>

<details>
<summary><b>Everything added in the modded version and my builder</b></summary>

### Rewards
- **24 metal characters** with a shiny effect, unlocked console by console:
  - **Bronze, silver and gold**: get 1 star or more in the 50cc, 100cc and 150cc cups, or beat the target times
  - **Ruby**: collect the red coins
- **36 golden vehicles**, unlocked with the Mirror Mode cups
- **L / R** to switch between normal colors and metal
- Congratulations screen for each unlock, and a special page showing your progress

### Free Roam
- **8 red coins per course**, with a counter while you play
- List of the coins you found: press **Y** on the license screen
- **`0/8` counter** next to each course

### License
- Real cup logos and console name in the table
- **Grand Prix rank** (stars and letters)
- **Choice of background** behind your Mii, with your own images if you want
- **Golden frame and yellow text** at 100%

### Time Trials
- Page with **all your best times**
- **Bronze, silver and gold** times to beat on every course

### Driving
- **Rail grinding** on low walls
- Replacement **glider** and sounds made for this build

### Menus and images
- Real course and cup names
- A different logo for each cup
- Softer title screen
- Missing images, text and fonts added
- Feather icon, with the option to use your own image
- Game name and icon in Azahar and Discord

### Fixes (also in the Base version)
- Known crashes fixed
- **Lakitu** no longer picks you up in an endless loop
- Big jumps no longer count as falls
- A small hop no longer switches you to another route by mistake
- Some missing floors are solid again
- One broken course no longer stops the whole build

### The Windows builder
- Builds the game in a few clicks, in **French and English**
- Can be stopped and **resumed**
- Waits when the course website asks for a pause
- **Automatic updates** from GitHub
- Buttons to reinstall the fixes or retry the failed courses

</details>

## ⚠️ Important: playing on a real 3DS

Only one file must not go on the console: dspfirm.cdc. It is next to rd-3ds or rdbase, in the 3ds folder. The one from Azahar is a fake empty file. It would cut the sound on a real 3DS, and if it replaced yours, other homebrew apps would lose their sound too.

`3ds\` ~~dspfirm.cdc~~
