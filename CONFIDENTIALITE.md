# Politique de confidentialité — FastTransfert

**Dernière mise à jour : 28 juillet 2026**

FastTransfert (« l'application ») est édité par **Leonel FOFOU** (« nous »). Cette politique explique quelles données l'application traite et comment. En résumé : **FastTransfert est conçu pour que vos fichiers et vos données restent sur vos appareils et votre réseau local. Nous ne collectons, ne stockons et ne transmettons aucune donnée personnelle vers nos serveurs — nous n'avons pas de serveur.**

## 1. Aucune collecte côté éditeur

L'application **ne dispose d'aucun serveur** et **n'envoie aucune donnée à l'éditeur** ni à un tiers à des fins d'analyse, de publicité ou de profilage. Il n'y a ni compte utilisateur, ni traçage, ni identifiant publicitaire.

## 2. Données traitées localement sur votre appareil

L'application traite les données suivantes **uniquement sur votre appareil**, pour fournir ses fonctions :

- **Vos fichiers** : ceux que vous choisissez d'envoyer, de recevoir ou de parcourir. Ils sont lus/écrits localement et transférés **directement** vers l'appareil destinataire que vous désignez.
- **Informations d'appareils à proximité** : nom d'appareil, adresse IP locale et port des pairs découverts sur votre réseau local ou via Bluetooth/Wi‑Fi Direct, afin d'établir la connexion de transfert.
- **Identifiants de stockage cloud** (facultatif) : si vous configurez un emplacement cloud (S3, Azure, Google, SFTP, SMB, FTP…), vos identifiants sont **chiffrés (AES‑GCM)** puis enregistrés **localement** dans la base de l'application. Ils ne sont jamais transmis à l'éditeur. Les connexions cloud se font directement entre votre appareil et le fournisseur que vous avez choisi.
- **Historique et réglages** : l'historique de vos transferts et vos préférences sont stockés localement.

## 3. Transferts et sécurité

- Les transferts d'appareil à appareil se font **en direct sur le réseau local**, sans intermédiaire.
- Chaque transfert est **chiffré de bout en bout** (AES‑256‑GCM par bloc, échange de clés ECDH P‑256) et vérifié par empreinte SHA‑256.
- La clé de chiffrement maîtresse est conservée dans le magasin sécurisé de la plateforme (trousseau de l'OS sur desktop ; fichier protégé par le bac à sable de l'application sur Android).

## 4. Permissions Android et leur finalité

| Permission | Pourquoi |
|-----------|----------|
| Stockage / accès aux fichiers | Sélectionner les fichiers à envoyer et enregistrer les fichiers reçus |
| Localisation *(Android 12L et versions antérieures uniquement)* | **Exigence technique d'Android** pour scanner en Bluetooth LE et utiliser le Wi‑Fi Direct. L'application **ne détermine pas votre position géographique** et ne l'utilise à aucune autre fin |
| Appareils à proximité / Bluetooth / Wi‑Fi | Découvrir les appareils proches et établir la connexion de transfert |
| Caméra | Scanner un code d'appairage (le cas échéant) |
| Service de premier plan | Poursuivre les transferts lorsque l'écran est éteint |

## 5. Partage de données

Nous **ne partageons aucune donnée** avec des tiers. Les seules transmissions sont celles que **vous initiez** : vers l'appareil destinataire que vous choisissez, ou vers le fournisseur cloud que vous configurez.

## 6. Conservation et suppression

Toutes les données restent sur vos appareils. Vous pouvez les supprimer à tout moment en effaçant les fichiers, l'historique, les emplacements configurés, ou en désinstallant l'application.

## 7. Enfants

L'application ne s'adresse pas spécifiquement aux enfants et ne collecte sciemment aucune donnée les concernant.

## 8. Modifications

Cette politique peut être mise à jour ; la date en tête de document indique la dernière révision.

## 9. Contact

Pour toute question relative à cette politique : **megatim.enterprise@gmail.com**

---

© 2026 Leonel FOFOU — FastTransfert. Tous droits réservés.
