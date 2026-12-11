# DACTYLOVE — Téléchargements / Downloads

Apprends une nouvelle langue en l’écrivant. Application officielle de **DACTYLOVE** pour ordinateur — https://dactylove.com
Même compte, même progression et même abonnement Premium que l’app mobile (connecte-toi avec le même e-mail).

➡️ **Dernière version : [Releases › Latest](https://github.com/Ranjasonsafidy/dactylove-downloads/releases/latest)**

| Système | Fichier | Lien direct (HTTPS) |
|---|---|---|
| Windows 10/11 (64 bits) — installeur | `DACTYLOVE-Setup-1.0.0.exe` | https://github.com/Ranjasonsafidy/dactylove-downloads/releases/latest/download/DACTYLOVE-Setup-1.0.0.exe |
| Windows — portable (sans installation) | `DACTYLOVE-Portable-1.0.0.exe` | https://github.com/Ranjasonsafidy/dactylove-downloads/releases/latest/download/DACTYLOVE-Portable-1.0.0.exe |
| macOS — Apple Silicon (M1, M2, M3, M4…) | `DACTYLOVE-1.0.0-arm64.dmg` | https://github.com/Ranjasonsafidy/dactylove-downloads/releases/latest/download/DACTYLOVE-1.0.0-arm64.dmg |
| macOS — Intel | `DACTYLOVE-1.0.0-x64.dmg` | https://github.com/Ranjasonsafidy/dactylove-downloads/releases/latest/download/DACTYLOVE-1.0.0-x64.dmg |
| Linux — AppImage (toutes distributions) | `DACTYLOVE-1.0.0-x86_64.AppImage` | https://github.com/Ranjasonsafidy/dactylove-downloads/releases/latest/download/DACTYLOVE-1.0.0-x86_64.AppImage |
| Linux — Debian / Ubuntu | `DACTYLOVE-1.0.0-amd64.deb` | https://github.com/Ranjasonsafidy/dactylove-downloads/releases/latest/download/DACTYLOVE-1.0.0-amd64.deb |

## Installation

**Windows** — lance `DACTYLOVE-Setup-1.0.0.exe`. L’application n’est pas encore signée numériquement : si Windows affiche
« Windows a protégé votre ordinateur », clique sur **Informations complémentaires › Exécuter quand même**.

**macOS** — ouvre le `.dmg` et glisse DACTYLOVE dans **Applications**. L’application n’est pas encore notariée par Apple :
la première fois, fais **clic droit (ou Ctrl+clic) › Ouvrir › Ouvrir**. Si macOS refuse encore :
**Réglages Système › Confidentialité et sécurité › Ouvrir quand même**.

**Linux** — AppImage : `chmod +x DACTYLOVE-1.0.0-x86_64.AppImage && ./DACTYLOVE-1.0.0-x86_64.AppImage`
· Debian/Ubuntu : `sudo apt install ./DACTYLOVE-1.0.0-amd64.deb`

## Vérifier un fichier (SHA-256)

Chaque release contient `SHA256SUMS.txt`. Compare l’empreinte du fichier téléchargé :

- Windows (PowerShell) : `Get-FileHash .\DACTYLOVE-Setup-1.0.0.exe -Algorithm SHA256`
- macOS : `shasum -a 256 DACTYLOVE-1.0.0-arm64.dmg`
- Linux : `sha256sum -c SHA256SUMS.txt --ignore-missing`

Télécharge uniquement depuis cette page ou depuis https://dactylove.com.

---

© 2026 Tolisoa Ranjason Safidy. Tous droits réservés. Les installeurs sont fournis pour un usage personnel ; le code source n’est pas public.
