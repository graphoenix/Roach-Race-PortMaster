# Roach-Race-PortMaster
PortMaster port of Roach Race (Cyberpunk 2077) for KNULLI / muOS / ArkOS | Port mini-gry Roach Race (Cyberpunk 2077) dla PortMastera.
# 🐎 Roach Race — PortMaster (KNULLI / muOS / ArkOS)

*(English version below / Wersja polska poniżej)*

---

## 🇵🇱 Polski

Nieoficjalny port mini-gry **Roach Race** (*Cyberpunk 2077* / CD PROJEKT S.A.) na 64-bitowe konsole retro z obsługą **PortMastera** (testowane na **Anbernic RG35XX Pro** / układ Allwinner H700 / KNULLI).

### 📥 Pobieranie portu
1. Przejdź do zakładki **[Releases](../../releases)** po prawej stronie (lub na dole ekranu na telefonie) i pobierz plik **`Roach_Race_PortMaster.zip`**.
2. Rozpakuj pobrane archiwum na komputerze.

### 🎮 Pobieranie plików gry (APKMirror)
Ze względów prawnych paczka nie zawiera oryginalnych plików gry. Pobierz je bezpłatnie z oficjalnego archiwum APKMirror (wariant `arm64-v8a`):

* 👉 **[Roach Race 1.0.2 (APKMirror)](https://www.apkmirror.com/apk/cd-projekt-s-a/roach-race/roach-race-1-0-2-release/roach-race-1-0-2-2-android-apk-download/)**
* Kliknij przycisk **Download APK Bundle** (pobierze się plik z rozszerzeniem `.apkm`).

### 🛠️ Instalacja na karcie SD
1. Wrzuć pobrany plik `.apkm` (**bez rozpakowywania** i bez zmiany nazwy) bezpośrednio do folderu:
   ```text
   roachrace/gamedata/
   ```
2. Skopiuj plik **`Roach Race.sh`** oraz cały folder **`roachrace/`** do katalogu z portami na swojej karcie SD:
   * **KNULLI:** `SHARE/roms/ports/`
   * **muOS:** `ROMS/ports/`
   * **ArkOS:** `roms/ports/`
3. Włóż kartę SD do konsoli, uruchom ją i odśwież listę gier (np. w KNULLI: *Start → Game Settings → Update Gamelists*).

### 🕹️ Pierwsze uruchomienie i sterowanie
* **Pierwszy start:** Przy pierwszym uruchomieniu z zakładki **Ports** odczekaj kilkanaście sekund — skrypt automatycznie rozpakuje pliki gry i przygotuje ją do działania.
* **Skok / podwójny skok:** Przycisk **A** lub **B** (zależnie od układu przycisków w Twojej konsoli, np. w Anbernicach z układem Nintendo jest to dolny przycisk **B**).
* **Kursor w menu:** Obsługiwany krzyżakiem (**D-Pad**) lub **lewym joystickiem**, zatwierdzanie tym samym przyciskiem co skok.

---

## 🇬🇧 English

Unofficial **PortMaster** port of the **Roach Race** mini-game (*Cyberpunk 2077* / CD PROJEKT S.A.) for 64-bit ARM retro handhelds (tested on **Anbernic RG35XX Pro** / Allwinner H700 / KNULLI).

### 📥 Download the Port
1. Go to the **[Releases](../../releases)** section on the right side and download **`Roach_Race_PortMaster.zip`**.
2. Extract the archive on your computer.

### 🎮 Download Game Files (APKMirror)
For legal reasons, this release does not include the original game assets. Download them for free from APKMirror (`arm64-v8a` variant):

* 👉 **[Roach Race 1.0.2 (APKMirror)](https://www.apkmirror.com/apk/cd-projekt-s-a/roach-race/roach-race-1-0-2-release/roach-race-1-0-2-2-android-apk-download/)**
* Click **Download APK Bundle** to get the `.apkm` file.

### 🛠️ SD Card Installation
1. Place the downloaded `.apkm` file (**do not extract** and do not rename it) directly into:
   ```text
   roachrace/gamedata/
   ```
2. Copy **`Roach Race.sh`** and the entire **`roachrace/`** folder into the ports directory on your SD card:
   * **KNULLI:** `SHARE/roms/ports/`
   * **muOS:** `ROMS/ports/`
   * **ArkOS:** `roms/ports/`
3. Insert the SD card into your handheld, boot it up, and refresh your gamelist (e.g. in KNULLI: *Start → Game Settings → Update Gamelists*).

### 🕹️ First Launch & Controls
* **First boot:** When launching from **Ports** for the first time, wait ~15–20 seconds while the script automatically extracts and sets up the game files.
* **Jump / Double Jump:** **A** or **B** button (depending on your handheld's face button layout — on Nintendo-style Anbernic layouts, it is the bottom **B** button).
* **Menu Cursor:** Controlled with the **D-Pad** or **Left Analog Stick**, confirmed with the jump button.
