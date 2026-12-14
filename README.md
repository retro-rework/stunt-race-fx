# Stunt Race FX — Retro Rework v1.1

*[Français](#français) · [English](#english)*

---

## Français

Avec **Retro Rework**, je revisite Stunt Race FX (Super Nintendo, Nintendo, 1994) pour la cartouche **FXPAK Pro**. Je mène ce projet personnel avec l'aide d'outils d'intelligence artificielle.

Le jeu d'origine affiche une dizaine d'images par seconde en course. Cette version en affiche **près de 20 sur une vraie console** (19,6 mesurées). J'ajoute aussi :
- **un rythme réglé pour retrouver la sensation de la cartouche** : environ 135 % de la vitesse mesurée de l'original, car avec un affichage deux fois plus fluide la vitesse mesurée paraissait molle. Ce n'est pas un mode « plus rapide ». Le chrono et le compte à rebours suivent ce rythme ;
- **le mode INVERSE** (touche X) : les circuits à l'envers ;
- **le mode BOOST** (touche Y) : la jauge de turbo reste pleine. Les deux se choisissent sur l'écran des classes du SPEED TRAX et, depuis la v1.1, sur le choix du circuit du FREE TRAX. Ils se combinent, et chacun des 4 modes a son propre tableau de records ;
- **SELECT comme bouton retour** dans les menus (v1.1) ;
- **un écran pour l'ouverture de la classe Master** ;
- **des corrections d'affichage** : flashs dans les tunnels, ligne du haut qui vibrait, polygones effacés, jauge de turbo figée en FREE TRAX.

> Aucune ROM n'est fournie. Vous devez posséder la cartouche originale de Stunt Race FX et en extraire votre propre copie.

### Ce qu'il vous faut
1. **Une FXPAK Pro (sd2snes Mk.III)** avec le firmware sd2snes+ 2.19. Le jeu ne fonctionne pas sur une cartouche Super FX d'origine, et je ne l'ai réglé et testé que sur console.
2. **Votre ROM Stunt Race FX (USA) (Rev 1) originale**, sans en-tête (1 048 576 octets) :
   - SHA-256 `c04d80b84514202ff319384ca20641eb0189e975eed5612915bd9c224b2ab30a`
   - CRC32 `380C2635`
3. **Le paquet de la version** : `Stunt-Race-FX-Retro-Rework-v1.1.zip`, dans la [page des versions](https://github.com/retro-rework/stunt-race-fx/releases/latest). Il contient le patch, les fichiers à copier sur la carte SD (cœur FX3 et firmware modifiés) et le mode d'emploi détaillé (`Lisez-moi.txt`).

### Installation
1. **Patcher la ROM** avec le [patcheur en ligne](https://retro-rework.github.io/patcher/?game=stunt-race-fx&lang=fr) (votre ROM reste sur votre ordinateur), ou avec un outil BPS et [Stunt-Race-FX-Retro-Rework-v1.1.bps](patches/Stunt-Race-FX-Retro-Rework-v1.1.bps). Le résultat doit avoir le SHA-256 `914cefdbf3c9033dfe225f1ae5b3505b9816e667d0862f427dc3bd24b116a778` (CRC32 `E1AE3E8B`).
2. **Mettre à jour la carte SD** : mettez de côté les 4 fichiers d'origine du dossier `/sd2snes`, puis copiez le dossier `SD` du paquet à la racine de la carte. Le détail, et le retour en arrière, sont dans `Lisez-moi.txt`. Si la v1.0 est déjà installée, la carte SD ne change pas : il suffit de patcher la ROM.

Les empreintes sont reprises dans [CHECKSUMS.sha256](CHECKSUMS.sha256).

### Bugs connus
- La flèche « extra time » de fin de course et le récapitulatif de fin de championnat peuvent clignoter.

---

## English

With **Retro Rework**, I revisit Stunt Race FX (Super Nintendo, Nintendo, 1994) for the **FXPAK Pro** cartridge. This is a personal project, made with the help of artificial intelligence tools.

The original game shows about 10 frames per second in races. This version shows **close to 20 on a real console** (19.6 measured). I also add:
- **a pace tuned to recover the feel of the cartridge**: about 135 % of the original's measured speed, because with a display twice as smooth the measured speed felt sluggish. It is not a "faster" mode. The race clock and countdown follow this pace;
- **INVERSE mode** (X button): the tracks reversed;
- **BOOST mode** (Y button): the turbo gauge stays full. Both are chosen on the SPEED TRAX class screen and, since v1.1, on the FREE TRAX course select. They combine, and each of the 4 modes has its own record table;
- **SELECT as a back button** in the menus (v1.1);
- **a screen for the Master class unlock**;
- **display fixes**: tunnel flashes, vibrating top line, erased polygons, turbo gauge frozen in FREE TRAX.

> No ROM is provided. You must own the original Stunt Race FX cartridge and dump your own copy.

### What you need
1. **An FXPAK Pro (sd2snes Mk.III)** with the sd2snes+ 2.19 firmware. The game does not run on an original Super FX cartridge, and I tuned and tested it on a real console only.
2. **Your original Stunt Race FX (USA) (Rev 1) ROM**, unheadered (1,048,576 bytes): SHA-256 `c04d80b84514202ff319384ca20641eb0189e975eed5612915bd9c224b2ab30a`, CRC32 `380C2635`.
3. **The release package**: `Stunt-Race-FX-Retro-Rework-v1.1.zip`, on the [releases page](https://github.com/retro-rework/stunt-race-fx/releases/latest). It holds the patch, the files to copy to the SD card (modified FX3 core and firmware) and the detailed instructions (`Lisez-moi.txt`, in French).

### Installation
1. **Patch the ROM** with the [online patcher](https://retro-rework.github.io/patcher/?game=stunt-race-fx&lang=en) (your ROM stays on your computer), or with a BPS tool and [Stunt-Race-FX-Retro-Rework-v1.1.bps](patches/Stunt-Race-FX-Retro-Rework-v1.1.bps). The result must have SHA-256 `914cefdbf3c9033dfe225f1ae5b3505b9816e667d0862f427dc3bd24b116a778` (CRC32 `E1AE3E8B`).
2. **Update the SD card**: set aside the 4 original files of the `/sd2snes` folder, then copy the package's `SD` folder to the root of the card. If v1.0 is already installed, the SD card does not change: just patch the ROM.

### Known bugs
- The end-of-race "extra time" arrow and the end-of-championship recap may flicker.

---

FX3 core and firmware: sd2snes (Maximilian Rehkopf) and sd2snes+ (ludufre), GNU GPL v2. Our changes are in the package's `sources` folder. See [CREDITS.md](CREDITS.md).
