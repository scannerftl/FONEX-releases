# FastTransfert 🚀

**Partagez vos fichiers simplement, rapidement et en toute sécurité entre tous vos appareils — sans passer par Internet.**

Transfert **direct d'appareil à appareil** sur le réseau local, **chiffré de bout en bout**, avec découverte automatique des appareils à proximité. Applications natives pour **Windows, macOS, Linux et Android**.

[![Dernière version](https://img.shields.io/github/v/release/scannerftl/FastTransfert-releases?label=Derni%C3%A8re%20version&color=00a88e)](https://github.com/scannerftl/FastTransfert-releases/releases/latest)
[![Plateformes](https://img.shields.io/badge/Plateformes-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-lightgrey.svg)](#-t%C3%A9l%C3%A9chargement)
[![Licence](https://img.shields.io/badge/Licence-Propri%C3%A9taire%20%E2%80%94%20Tous%20droits%20r%C3%A9serv%C3%A9s-red.svg)](#-licence)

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
| **iOS** | *à venir* | Signature Apple Developer en cours |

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
