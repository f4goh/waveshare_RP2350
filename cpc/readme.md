# FRANK CPC — Émulateur Amstrad CPC pour Waveshare RP2350-PiZero

Émulateur **Amstrad CPC 464 / 664 / 6128** basé sur **Caprice32**, conçu pour la carte **Raspberry Pi Pico 2 / RP2350**.  
Cette documentation est configurée pour la carte **Waveshare RP2350-PiZero** avec le firmware **`z0p2_frank-cpc_1_00_hdmi-pio.uf2`**.

---

## ⚠️ Prérequis matériel

* **Carte :** Waveshare RP2350-PiZero (plateforme `z0`).
* **Mémoire PSRAM :** **8 Mo de PSRAM QSPI obligatoires** (la RAM du CPC et la mémoire vidéo y sont stockées).
* **Affichage :** Sortie HDMI (via PIO).
* **Stockage :** Une carte **microSD (mSD)** formatée en **FAT32**.
* **Contrôles :** Clavier PS/2, manette NES/SNES ou clavier/manette USB HID.

---

## 1. Installation du Firmware

1. Maintenez le bouton **BOOTSEL** de la carte Waveshare RP2350-PiZero enfoncé tout en la branchant en USB à votre ordinateur.
2. Relâchez le bouton : un lecteur nommé `RP2350` apparaît.
3. Copiez le fichier **`z0p2_frank-cpc_1_00_hdmi-pio.uf2`** à la racine de ce lecteur.
4. La carte redémarre automatiquement une fois le flash terminé.

---
![img11](images/img11.png)

![img12](images/img12.png)

![img13](images/img13.png)

## 2. Préparation de la carte microSD (Indispensable pour démarrer)

Le firmware ne contient pas les fichiers système de l'Amstrad. **Sans les ROMs sur la carte microSD, l'émulateur affichera une erreur et redémarrera en boucle.**

1. Formatez votre carte microSD en **FAT32**.
2. Téléchargez le fichier **`sdcard/cpc.zip`** depuis le dépôt officiel : [rh1tech/frank-cpc](https://github.com/rh1tech/frank-cpc).
3. **Extrayez le contenu de `cpc.zip` directement à la racine de la carte microSD.**
4. Vérifiez que vous avez bien l'arborescence suivante sur votre carte :

```text
Racine_de_la_carte_SD/
└── cpc/
    ├── cpc464.rom
    ├── cpc664.rom
    ├── cpc6128.rom
    ├── amsdos.rom
    ├── mf2.rom
    ├── droyal12.rom
    ├── disk/          <-- Placez vos jeux ici (.dsk, .ipf, .cdt, .cpr)
    └── screenshot/    <-- Captures d'écran sauvegardées
```

5. Copiez vos images disquettes (`.dsk`, `.ipf`), cassettes (`.cdt`, `.cas`) ou cartouches (`.cpr`) dans le dossier **`/cpc/disk/`** (les sous-dossiers sont acceptés).
6. Insérez la carte microSD dans le port de la carte Waveshare et mettez sous tension.

---

## 3. Commandes en cours d'utilisation

| Touche / Bouton | Action |
| :--- | :--- |
| **F11** | Ouvrir le menu de chargement (Disquettes, Cassettes, Cartouches) |
| **F12** (ou `Select + Start` sur manette) | Ouvrir le menu des paramètres (Modèle CPC, RAM, Couleur écran, Audio...) |
| **Ctrl + Alt + Suppr** | Redémarrage à chaud (Hard-reset) du CPC |
| **Suppr (Delete)** | Touche `CLR` du CPC |
| **Origine (Home)** | Touche `COPY` du CPC |

---

## 4. Brochage (Pinout) — Waveshare RP2350-PiZero (`z0`)

Si vous câblez des périphériques externes sur le port GPIO :

* **Carte SD (SPI) :** CS = `43` | SCK = `30` | MOSI = `31` | MISO = `40`
* **Clavier PS/2 :** CLK = `14` | DATA = `15`
* **Audio I2S (DAC externe) :** DATA = `10` | BCLK = `11` | LRCLK = `12`
* **Audio PWM (sans DAC) :** PWM0 = `10` | PWM1 = `11`
* **Manette NES / SNES :** CLK = `4` | LATCH = `5` | DATA = `7`
* **PSRAM :** Broche `47`

---

## Crédits & Licence

* **Portage RP2350 (FRANK CPC) :** Mikhail Matveev (`rh1tech`) — Licence GPL-3.0.
* **Moteur d'émulation :** Caprice32 par Ulrich Doewich & cpc4x par Ulrich Cordes.

