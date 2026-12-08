<p align="center">
  <img src="assets/fonex-banner.png" alt="FONEX — Une seule plateforme. Un monde de possibilités." width="820">
</p>

<p align="center"><strong>Une seule plateforme. Un monde de possibilités.</strong><br>
Née en Afrique. Conçue pour le monde.</p>

**FONEX** réunit dans une même application le partage de fichiers, la messagerie, un réseau social, un studio de diffusion et un assistant vocal. Les données circulent **directement entre les appareils**, chiffrées de bout en bout, sans serveur central et sans dépendre d'Internet.

<p align="center">
  <a href="https://github.com/scannerftl/FastTransfert-releases/releases/latest"><img src="https://img.shields.io/github/v/release/scannerftl/FastTransfert-releases?label=Derni%C3%A8re%20version&color=1264F5" alt="Dernière version"></a>
  <img src="https://img.shields.io/badge/Plateformes-Linux%20%7C%20Android-7C3AED.svg" alt="Plateformes">
  <img src="https://img.shields.io/badge/Licence-Propri%C3%A9taire-lightgrey.svg" alt="Licence">
</p>

> **Ce dépôt distribue les versions installables.** Le code source est privé.
> FONEX est le nouveau nom de **FastTransfert**. La version **1.0.0** proposée au téléchargement porte encore l'ancien nom et ne contient que le partage de fichiers ; les autres applications présentées ici arrivent avec la prochaine version.

## Sommaire

- [Applications](#applications) — [Transfer](#transfer) · [Chat](#chat) · [Arès](#arès) · [Social](#social) · [Studio](#studio)
- [Points forts](#points-forts)
- [Téléchargement](#téléchargement)
- [Installation](#installation)
- [Confidentialité et sécurité](#confidentialité-et-sécurité)
- [Licence](#licence)

## Applications

On passe d'une application à l'autre depuis le **lanceur**. Chaque application a sa propre navigation : barre latérale sur ordinateur, onglets en bas d'écran sur téléphone. Les captures ci-dessous utilisent des **données de démonstration**.

| Application | Rôle |
|---|---|
| [**Transfer**](#transfer) | Envoi et réception de fichiers entre appareils, exploration des dossiers partagés, emplacements de stockage locaux et cloud |
| [**Chat**](#chat) | Messagerie chiffrée de bout en bout : discussions, groupes, appels, statuts, chaînes, communautés, rencontre |
| [**Arès**](#arès) | Assistant vocal et textuel : météo, radio, télévision, budget, santé, jeux, documents… |
| [**Social**](#social) | Profils et publications propagés d'appareil en appareil par le réseau maillé |
| [**Studio**](#studio) | Régie multi-sources, diffusion sur le réseau local et sur plusieurs plateformes à la fois |
| **Wallet** | Jetons et paiements signés entre appareils — en préparation |

### Transfer

Envoyer et recevoir des fichiers entre appareils, directement et chiffrés, sans Internet ni serveur.

- **Tableau de bord** : transferts actifs, volume échangé, appareils en ligne, débit en direct.
- **Envoyer / Recevoir** : choix par catégorie (documents, images, vidéos, musique), appareil visible sur le réseau, connexion par QR code, Wi-Fi Direct ou Bluetooth.
- **File d'attente** : pause, reprise, annulation, limite de vitesse, reprise automatique après coupure.
- **Navigateur à deux panneaux** : copie entre cet appareil, les autres appareils et les emplacements de stockage.
- **Historique** filtrable et **Stockage** unifié : dossier local, S3, Azure, Google Cloud, Google Drive, FTP/SFTP, SMB, HTTP.

<table><tr>
<td align="center" valign="top" width="33%"><img src="assets/captures/transfer-dashboard-mobile.webp" alt="Tableau de bord" width="220"><br><sub>Tableau de bord</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/transfer-envoyer-mobile.webp" alt="Envoyer" width="220"><br><sub>Envoyer</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/transfer-file-attente-mobile.webp" alt="File d'attente" width="220"><br><sub>File d'attente</sub></td>
</tr></table>

<p align="center"><img src="assets/captures/transfer-navigateur-ordinateur.webp" alt="Navigateur de fichiers" width="860"><br><sub>Navigateur à deux panneaux sur ordinateur.</sub></p>

### Chat

Une messagerie complète qui fonctionne d'appareil à appareil, chiffrée de bout en bout, même sans Internet grâce au réseau maillé.

- **Discussions** : texte, vocaux, photos, fichiers, stickers et emoji, réponses citées, réactions, modification, messages éphémères, recherche.
- **Groupes** et **Communautés** (groupes de groupes avec Annonces).
- **Appels** audio et vidéo à deux ou en groupe, partage d'écran, journal des appels.
- **Actus** : statuts et chaînes à suivre ; **Rencontre** : radar des personnes à proximité (Wi-Fi, Bluetooth).

<table><tr>
<td align="center" valign="top" width="33%"><img src="assets/captures/chat-discussions-mobile.webp" alt="Discussions" width="220"><br><sub>Discussions</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/chat-conversation-mobile.webp" alt="Conversation" width="220"><br><sub>Conversation</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/chat-rencontre-mobile.webp" alt="Rencontre" width="220"><br><sub>Rencontre</sub></td>
</tr></table>

<p align="center"><img src="assets/captures/chat-conversation-ordinateur.webp" alt="Chat sur ordinateur" width="860"><br><sub>Sur ordinateur : liste des discussions et conversation côte à côte.</sub></p>

### Arès

L'assistant de FONEX, à l'écrit ou à la voix. Il répond en français et affiche des panneaux interactifs pour le quotidien, l'argent, la santé, l'école, les loisirs et la maison. Contrairement aux autres applications, Arès a besoin d'une connexion à son serveur.

- **Chat et voix** : parler à Arès comme à quelqu'un, réponses lues à voix haute, messages vocaux.
- **Infos et médias** : météo, carte, actualités, radio, télévision en direct, podcasts, football.
- **Argent** : budget, tontine, Mobile Money, petit commerce, dépenses de groupe, devises.
- **Santé et famille** : médicaments, grossesse, vaccins des enfants, urgences, sport.
- **Apprendre et jouer** : quiz, dictée, langues, devoirs, échecs, dames, awalé, histoires pour enfants.
- **Créer et organiser** : documents PDF (facture, CV, lettre), images, QR codes, agenda, rappels, listes.
- **Piloter FONEX** : lire et envoyer des messages, envoyer un fichier ; verrou vocal pour les actions sensibles.

<table><tr>
<td align="center" valign="top" width="25%"><img src="assets/captures/ares-show_weather.webp" alt="Météo" width="190"><br><sub>Météo</sub></td>
<td align="center" valign="top" width="25%"><img src="assets/captures/ares-play_tv.webp" alt="Télévision en direct" width="190"><br><sub>Télévision en direct</sub></td>
<td align="center" valign="top" width="25%"><img src="assets/captures/ares-budget_show.webp" alt="Budget" width="190"><br><sub>Budget</sub></td>
<td align="center" valign="top" width="25%"><img src="assets/captures/ares-make_document.webp" alt="Facture PDF" width="190"><br><sub>Facture PDF</sub></td>
</tr></table>

### Social

Un réseau social sans serveur : les publications et les profils voyagent d'appareil en appareil par le réseau maillé.

- **Fil** : publications (texte, image), « J'aime », filtre Abonnements.
- **Profil** : avatar, nom public, bio.
- **Réseau** : carte des appareils connectés, directs ou via un relais, avec la qualité de chaque liaison (rapide, moyenne, lente) ; toucher un appareil montre par où passent les messages et le délai estimé.

<table><tr>
<td align="center" valign="top" width="33%"><img src="assets/captures/social-fil-mobile.webp" alt="Fil" width="220"><br><sub>Fil</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/social-profil-mobile.webp" alt="Profil" width="220"><br><sub>Profil</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/social-reseau-mobile.webp" alt="Réseau" width="220"><br><sub>Réseau</sub></td>
</tr></table>

<p align="center"><img src="assets/captures/social-reseau-ordinateur.webp" alt="Carte du réseau" width="860"><br><sub>Carte du réseau maillé : liaisons colorées selon leur délai mesuré, et route choisie vers l'appareil touché.</sub></p>

### Studio

Une régie de diffusion en direct : composer une image à partir de plusieurs sources et la diffuser sur le réseau local ou sur plusieurs plateformes à la fois.

- **Régie** : caméras, écran, caméras d'autres appareils FONEX ou caméras IP, scènes et mise en page.
- **Direct** : multi-diffusion (YouTube, Facebook, TikTok…) depuis l'ordinateur ou le téléphone.
- **Habillage** : bandeaux, titres, logos, transitions.
- **TV et Ma chaîne** : regarder les diffusions du réseau local et gérer sa propre chaîne ; vidéos enregistrées.

<table><tr>
<td align="center" valign="top" width="33%"><img src="assets/captures/studio-accueil-mobile.webp" alt="Accueil" width="220"><br><sub>Accueil</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/studio-regie-mobile.webp" alt="Régie" width="220"><br><sub>Régie</sub></td>
<td align="center" valign="top" width="33%"><img src="assets/captures/studio-ma-chaine-mobile.webp" alt="Ma chaîne" width="220"><br><sub>Ma chaîne</sub></td>
</tr></table>

<p align="center"><img src="assets/captures/studio-regie-ordinateur.webp" alt="Régie sur ordinateur" width="860"><br><sub>Régie sur ordinateur : sources, calques et programme habillé.</sub></p>

## Points forts

- **Sans infrastructure** : les appareils se trouvent seuls sur le réseau local, ou par QR code, Bluetooth et Wi-Fi Direct. Aucun compte n'est nécessaire.
- **Réseau maillé** : un message passe d'appareil en appareil jusqu'à son destinataire. Des relais permettent de sortir du réseau local ; ils se relient entre eux pour ne former qu'un seul réseau, et chaque message prend la route la plus rapide.
- **Transfert rapide** : fichiers découpés en blocs envoyés en flux continu, reprise après coupure, transferts simultanés, limite de débit.
- **Chiffré de bout en bout** : seuls l'expéditeur et le destinataire lisent le contenu, y compris quand il traverse un relais.
- **Interface soignée** : fonctionne hors ligne, thèmes clair et sombre, mises en page ordinateur, tablette et téléphone, polices et ressources embarquées.

## Téléchargement

Rendez-vous sur la **[dernière version](https://github.com/scannerftl/FastTransfert-releases/releases/latest)** et choisissez le fichier qui correspond à votre appareil.

| Plateforme | État | Fichier |
|---|---|---|
| Linux (Debian, Ubuntu) | Disponible | `FastTransfert_1.0.0_amd64.deb` |
| Linux (portable) | Disponible | `FastTransfert_1.0.0_amd64.AppImage` |
| Android 7.0 et plus | Disponible | `FastTransfert_1.0.0.apk` |
| Windows | En préparation | — |
| macOS | En préparation | — |
| iOS | À venir | — |

## Installation

### Linux

Paquet Debian ou Ubuntu (dépendance : `libwebkit2gtk-4.1`) :

```bash
sudo dpkg -i FastTransfert_1.0.0_amd64.deb
sudo apt-get install -f
```

AppImage, sans installation :

```bash
chmod +x FastTransfert_1.0.0_amd64.AppImage
./FastTransfert_1.0.0_amd64.AppImage
```

Si l'ordinateur est protégé par un pare-feu, autorisez le port **8765** en entrée pour que les autres appareils le voient.

### Android

1. Téléchargez le fichier `.apk` sur le téléphone.
2. Ouvrez-le ; autorisez l'installation « depuis cette source » si Android le demande.
3. Installez, puis lancez l'application.

## Confidentialité et sécurité

- **Pas de compte, pas de serveur central** : les fichiers, messages et publications vont d'un appareil à l'autre.
- **Chiffrement** : AES-256-GCM par bloc, clés de session éphémères (ECDH P-256).
- **Identité** : chaque appareil a sa clé Ed25519 ; une alerte s'affiche si l'identité d'un appareil connu change.
- **Intégrité** : empreinte SHA-256 de chaque bloc et du fichier complet.
- **Secrets** : gardés sur l'appareil ; les identifiants de stockage cloud sont chiffrés avant d'être enregistrés.

Ce que l'application traite, garde et transmet est détaillé dans la **[politique de confidentialité](CONFIDENTIALITE.md)**.

## Licence

**Logiciel propriétaire — © 2026 Leonel FOFOU. Tous droits réservés.**

Ce logiciel n'est pas open source. Aucune autorisation de copier, modifier, distribuer, sous-licencier ou utiliser tout ou partie des binaires ou des ressources n'est accordée sans l'accord écrit préalable de Leonel FOFOU.

Pour signaler un problème, ouvrez une [demande](https://github.com/scannerftl/FastTransfert-releases/issues).
