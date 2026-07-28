<p align="center">
  <img src="assets/logo.png" width="128" alt="Logo FastTransfert">
</p>

<h1 align="center">FastTransfert 🚀</h1>

<p align="center">
  <strong>Partagez vos fichiers simplement, rapidement et en toute sécurité entre tous vos appareils — sans passer par Internet.</strong>
</p>

Transfert **direct d'appareil à appareil** sur le réseau local, **chiffré de bout en bout** (AES‑256‑GCM + ECDH P‑256), avec découverte automatique des appareils à proximité. Applications natives pour **Windows, macOS, Linux et Android**.

<p align="center">
  <a href="https://github.com/scannerftl/FastTransfert-releases/releases/latest"><img src="https://img.shields.io/github/v/release/scannerftl/FastTransfert-releases?label=Derni%C3%A8re%20version&color=00a88e" alt="Dernière version"></a>
  <img src="https://img.shields.io/badge/Plateformes-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-lightgrey.svg" alt="Plateformes">
  <img src="https://img.shields.io/badge/Licence-Propri%C3%A9taire%20%E2%80%94%20Tous%20droits%20r%C3%A9serv%C3%A9s-red.svg" alt="Licence">
</p>

> **Ce dépôt distribue les versions installables de FastTransfert.** Le code source est privé.
> Toutes les versions se trouvent dans **[Releases »](https://github.com/scannerftl/FastTransfert-releases/releases/latest)**.

---

## 📥 Téléchargement

Rendez-vous sur la **[dernière version](https://github.com/scannerftl/FastTransfert-releases/releases/latest)** et choisissez le fichier correspondant à votre appareil :

| Plateforme | Fichier | Comment |
|------------|---------|---------|
| **Windows 10 / 11 (64 bits)** | `FastTransfert_*_x64-setup.exe` *(recommandé)* ou `*_x64_en-US.msi` | Double-cliquez et suivez l'assistant |
| **Windows ARM64** | `FastTransfert_*_arm64_en-US.msi` | Double-cliquez et suivez l'assistant |
| **macOS Apple Silicon** (M1/M2/M3…) | `FastTransfert_*_aarch64.dmg` | Ouvrez le `.dmg`, glissez dans Applications |
| **macOS Intel** | `FastTransfert_*_x64.dmg` | Ouvrez le `.dmg`, glissez dans Applications |
| **Linux** (Debian / Ubuntu) | `FastTransfert_*_amd64.deb` | `sudo dpkg -i FastTransfert_*_amd64.deb` |
| **Linux** (portable, toute distro) | `FastTransfert_*_amd64.AppImage` | `chmod +x` puis exécuter |
| **Android 7.0+** | `FastTransfert_*.apk` | Ouvrez l'APK et autorisez l'installation |
| **iOS** | *(à venir)* | Signature Apple Developer en cours |

---

## 🖼️ Aperçu de l'application

Une seule et même expérience, adaptée au desktop et au mobile : thème clair/sombre, navigation fluide, et toutes les fonctions de transfert à portée de main.

### 💻 Version desktop (Windows · macOS · Linux)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/tableau-de-bord.png" width="420" alt="Tableau de bord"><br>
      <strong>Tableau de bord</strong><br>Vue d'ensemble et accès rapide à l'envoi et à la réception.
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/pairs.png" width="420" alt="Appareils à proximité"><br>
      <strong>Appareils à proximité</strong><br>Découverte automatique des pairs présents sur le réseau local.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/navigateur.png" width="420" alt="Navigateur de fichiers"><br>
      <strong>Navigateur de fichiers</strong><br>Parcourez vos dossiers — et ceux partagés par un autre appareil.
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/file-attente.png" width="420" alt="File d'attente"><br>
      <strong>File d'attente</strong><br>Suivez la progression des transferts en cours, en temps réel.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/historique.png" width="420" alt="Historique des transferts"><br>
      <strong>Historique</strong><br>Retrouvez tous vos transferts passés, envoyés comme reçus.
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/stockage.png" width="420" alt="Stockage cloud"><br>
      <strong>Stockage cloud</strong><br>Emplacements S3, Azure, Google, SFTP, SMB… avec explorateur intégré.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/parametres.png" width="420" alt="Paramètres"><br>
      <strong>Paramètres</strong><br>Réseau, identité, apparence et options de sécurité.
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/console.png" width="420" alt="Console"><br>
      <strong>Console</strong><br>Journaux techniques pour le diagnostic et le suivi.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/apropos.png" width="420" alt="À propos"><br>
      <strong>À propos</strong><br>Informations sur l'application et la version installée.
    </td>
    <td width="50%"></td>
  </tr>
</table>

### 📱 Version mobile (Android)

<table>
  <tr>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/envoyer.jpg" width="230" alt="Envoyer"><br>
      <strong>Envoyer</strong><br>Choisissez des fichiers et un destinataire.
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/recevoir.jpg" width="230" alt="Recevoir"><br>
      <strong>Recevoir</strong><br>Acceptez les fichiers entrants en un geste.
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/pairs.jpg" width="230" alt="Appareils à proximité"><br>
      <strong>Appareils à proximité</strong><br>Pairs détectés automatiquement.
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/navigateur.jpg" width="230" alt="Navigateur de fichiers"><br>
      <strong>Navigateur de fichiers</strong><br>Parcourez fichiers locaux et partagés.
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/file-attente.jpg" width="230" alt="File d'attente"><br>
      <strong>File d'attente</strong><br>Progression des transferts en direct.
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/historique.jpg" width="230" alt="Historique"><br>
      <strong>Historique</strong><br>Tous les transferts passés.
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/stockage.jpg" width="230" alt="Stockage"><br>
      <strong>Stockage</strong><br>Emplacements cloud et explorateur.
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/parametres.jpg" width="230" alt="Paramètres"><br>
      <strong>Paramètres</strong><br>Réseau, apparence et sécurité.
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/menu.jpg" width="230" alt="Menu"><br>
      <strong>Menu</strong><br>Navigation latérale entre les sections.
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/console.jpg" width="230" alt="Console"><br>
      <strong>Console</strong><br>Journaux techniques sur l'appareil.
    </td>
    <td width="33%" align="center">
      <img src="assets/screenshots/mobile/apropos.jpg" width="230" alt="À propos"><br>
      <strong>À propos</strong><br>Application et version.
    </td>
    <td width="33%"></td>
  </tr>
</table>

---

## 🔧 Installation détaillée

### Windows
1. Téléchargez le fichier `-setup.exe` (installateur) ou `.msi`.
2. Lancez-le et suivez l'assistant. Un raccourci est créé dans le menu Démarrer.
3. Prérequis : **Microsoft Edge WebView2** (déjà présent sur Windows 11 ; installé automatiquement sinon).

### macOS
1. Ouvrez le fichier `.dmg` et glissez **FastTransfert** dans le dossier **Applications**.
2. L'application n'étant pas encore signée par Apple, au **premier lancement** faites **clic droit sur l'app → Ouvrir**, puis confirmez.
   *(Alternative : Réglages Système → Confidentialité et sécurité → « Ouvrir quand même ».)*

### Linux
- **Paquet Debian/Ubuntu :**
  ```bash
  sudo dpkg -i FastTransfert_*_amd64.deb
  sudo apt-get install -f   # au besoin, pour les dépendances
  ```
  Dépendance requise : `libwebkit2gtk-4.1`.
- **AppImage (portable, sans installation) :**
  ```bash
  chmod +x FastTransfert_*_amd64.AppImage
  ./FastTransfert_*_amd64.AppImage
  ```

### Android
1. Téléchargez le fichier `.apk` sur votre téléphone.
2. Ouvrez-le ; autorisez l'installation « depuis cette source » si Android le demande.
3. Installez, puis lancez FastTransfert.

---

## ✨ Fonctionnalités

### 🔒 Transfert P2P chiffré
- **Chiffrement de bout en bout** : AES‑256‑GCM par chunk + échange de clés ECDH P‑256 (clé de session éphémère, *forward secrecy*).
- **Intégrité** : empreinte SHA‑256 par chunk et checksum complet du fichier en fin de transfert.
- **Reprise automatique** : fichiers découpés en chunks, transferts repris en cas de coupure.
- **Débit maîtrisé** : plusieurs transferts simultanés, limitation de bande passante configurable.

### 🌐 Découverte locale, sans serveur
- Détection automatique des appareils sur le même réseau Wi‑Fi (aucun serveur central, aucune donnée qui transite par Internet).
- **Exploration d'un pair** : parcourez et téléchargez les fichiers du **dossier partagé** d'un autre appareil, avec autorisation à la demande.
- Nom réseau personnalisable.

### ☁️ Stockage cloud intégré
- Connecteurs S3, Azure Blob, Google Cloud Storage, Google Drive, FTP/SFTP, SMB, HTTP.
- **Explorateur de stockage** : parcourez, créez, renommez, supprimez, téléchargez et transférez des fichiers d'un emplacement à l'autre.

### 📱 Applications natives
- **Desktop** (Windows / macOS / Linux) : application native basée sur **Tauri 2**, légère et rapide.
- **Android** : service de premier plan (transferts en arrière‑plan, écran éteint), appairage **Bluetooth LE** et **Wi‑Fi Direct** pour se trouver même sans réseau commun.
- **Interface responsive** desktop et mobile, **thème clair / sombre** mémorisé.

---

## 🖥️ Plateformes supportées

| Plateforme | État | Format |
|------------|------|--------|
| Windows x64 | ✅ Production | `.exe` (installateur) + `.msi` |
| Windows ARM64 | ✅ Production | `.msi` |
| macOS Apple Silicon | ✅ Production | `.dmg` |
| macOS Intel | ✅ Production | `.dmg` |
| Linux x86_64 | ✅ Production | `.deb` + `.AppImage` |
| Android 7.0+ (aarch64) | ✅ Production | `.apk` signé |
| iOS | ⚙️ À venir | IPA (signature Apple requise) |

---

## 🔐 Confidentialité & sécurité

FastTransfert est conçu pour que **vos fichiers ne quittent jamais votre réseau local** lors d'un transfert direct : pas de cloud intermédiaire, pas de compte obligatoire. Chaque transfert est chiffré de bout en bout et vérifié par empreinte cryptographique. Les identifiants de stockage cloud éventuels sont chiffrés avant d'être enregistrés localement.

---

## 📄 Licence

**Logiciel propriétaire — © 2026 Leonel FOFOU. Tous droits réservés.**

Ce logiciel n'est **pas open source**. Aucune autorisation de copier, modifier, distribuer, sous‑licencier ou utiliser tout ou partie des binaires ou ressources n'est accordée sans l'accord écrit préalable de Leonel FOFOU.

---

**Merci d'utiliser FastTransfert !** — Pour signaler un problème, ouvrez une [issue](https://github.com/scannerftl/FastTransfert-releases/issues).
