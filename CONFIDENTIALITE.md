# Politique de confidentialité de FONEX

**Dernière mise à jour : 19 décembre 2026**

FONEX (« l'application ») est édité par **Leonel FOFOU** (« nous »).

**En résumé**

- Transferts, messages et appels vont d'un appareil à l'autre et sont chiffrés. Nous n'y avons pas accès.
- Pas de publicité, pas de revente de données. Seule l'application **TV** compte, sans savoir qui vous êtes, combien de personnes regardent chaque chaîne (section 3).
- L'assistant **Arès** est facultatif. Si vous l'utilisez, ce que vous lui dites passe par un serveur Arès et par un service d'intelligence artificielle (section 3).
- Ce que vous publiez dans Social et dans les chaînes est public (section 2).

## 1. Ce qui reste sur votre appareil

Votre profil, vos messages et appels, vos contacts, l'historique de vos transferts, vos réglages et vos 50 derniers messages avec Arès sont enregistrés sur votre appareil. Sur Android, ils sont dans l'espace privé de l'application.

Les identifiants de vos espaces de stockage (S3, Azure, Google Drive, SFTP, SMB…) sont chiffrés avant d'être enregistrés.

L'application ne participe pas à la sauvegarde Android dans votre compte Google. En changeant de téléphone, l'outil de transfert du fabricant peut, lui, copier ces données vers le nouveau.

## 2. Ce qui va vers d'autres appareils

| Fonction | Ce qui est transmis | Qui peut le voir |
|---|---|---|
| Transferts | Les fichiers que vous envoyez, chiffrés | L'appareil destinataire |
| Messages, groupes, appels | Le contenu, chiffré de bout en bout. Les appareils relais ne peuvent pas le lire | Vos correspondants |
| Relais (relais principal du serveur, super-pairs) | Ce que votre appareil échange au-delà du réseau local passe par eux : ils voient votre adresse IP et votre identifiant réseau, et peuvent lire ce qui n'est pas chiffré (Social, chaînes). Les relais peuvent être reliés entre eux : un message peut alors traverser un relais que vous n'avez pas choisi vous-même | L'administrateur du serveur pour le relais principal ; le propriétaire de chaque relais ou super-pair traversé |
| Découverte | Nom d'appareil, identifiant FONEX, adresse locale, appareils voisins du réseau maillé et délai mesuré vers chacun (pour choisir la route la plus rapide) | Les appareils de votre réseau local, du réseau maillé et, si le Bluetooth de FONEX est actif, ceux à proximité |
| Rencontre, si vous vous rendez visible | Nom, emoji, recherche et sexe si vous l'indiquez. En mode anonyme, votre nom n'est pas envoyé avec cette annonce, mais il reste visible par la découverte sur votre réseau local | Les personnes proches, par Wi-Fi ou Bluetooth |
| Social et chaînes | Profil, publications, « J'aime », signés mais **non chiffrés** | Tous les appareils du réseau maillé |
| Studio | L'image et le son que vous diffusez | Votre réseau local et les plateformes que vous choisissez (YouTube, Facebook, TikTok…), selon leurs propres règles |
| Studio, annonces publiques | Le nom de votre chaîne, le nom et l'heure de vos émissions à venir (un interrupteur de l'écran Programmation coupe cette annonce) ; la question et les réponses d'un sondage que vous lancez, puis ses résultats. Signés mais **non chiffrés** | Tous les appareils du réseau maillé |
| Studio, questions et votes | Le texte de votre question ou votre vote, chiffrés de bout en bout. Les appareils relais ne peuvent pas les lire. La chaîne connaît l'appareil qui les envoie | La chaîne que vous regardez |
| Studio, télécommande et conversion | Le code de la télécommande et les ordres envoyés ; le fichier PowerPoint que vous confiez à un ordinateur et le PDF qu'il renvoie. Chiffrés de bout en bout. L'ordinateur choisi lit le fichier pour le convertir | L'appareil que vous choisissez |

Un message, un fichier ou une publication déjà reçu par un autre appareil peut y rester, même si vous le supprimez chez vous.

**Ce qu'un relais publie au serveur.** Un relais déclaré à un serveur Arès lui envoie chaque minute ce qu'il sait du réseau : l'identifiant réseau et le **nom des appareils** qui lui sont reliés ou qu'il sait joindre, les liens entre eux avec leur délai mesuré, et ce qu'il a relayé (nombre de messages et volume). Il n'envoie ni adresse IP, ni contenu. Cela vous concerne dès que votre appareil est relié à un tel relais ou visible par lui, **même sans compte Arès**. L'administrateur du serveur s'en sert pour ses statistiques et pour afficher la carte du réseau ; ces relevés sont gardés 7 jours. Le propriétaire d'un relais peut limiter l'envoi aux seuls nombres, ou le couper.

Pour établir certaines diffusions Studio, l'application peut interroger un serveur STUN de Google, qui voit votre adresse IP mais pas le contenu.

**Google Drive** : si vous connectez votre compte, l'application peut lire et modifier vos fichiers Drive. Elle ne le fait que pour les parcourir et les transférer à votre demande, directement entre votre appareil et Google. Ces données ne servent ni à la publicité ni à entraîner une intelligence artificielle, et nous n'y avons pas accès.

## 3. Arès, l'assistant

### Qui gère le serveur

Arès fonctionne avec un serveur dont l'adresse est fournie avec l'application ou saisie par vous. La première fois que vous ouvrez Arès, l'application se connecte au serveur prévu, s'il répond, et y crée votre compte. La personne qui l'administre (« l'administrateur ») est responsable des données qu'il contient et peut techniquement y accéder. Si vous utilisez un serveur que nous n'administrons pas, adressez-vous à son administrateur.

### Ce que le serveur enregistre

- **Votre compte** : identifiant et clé publique FONEX, nom affiché, fuseau horaire, dates de création et de dernière visite, nombre d'utilisations par jour. Il n'y a ni adresse e-mail ni mot de passe.
- **Ce que vous lui confiez** : mémoire, rappels, agenda, listes, budget, dettes, factures, Mobile Money, commerce, tontines, contacts, journal, papiers, véhicules, école, courses, épargne, voyages, événements, sommeil, candidatures, devis et factures, carnet de langue…
- **Votre abonnement** : votre numéro de compte, la formule, sa date de fin et les codes créés pour vous (durée, date, somme reçue et référence de paiement notées par l'administrateur). Les actions de l'administrateur sur votre compte (code créé ou annulé, jours offerts, abonnement arrêté, quota modifié) sont inscrites dans un journal gardé deux ans.
- **Votre profil, complété automatiquement** : Arès retient vos préférences d'après vos conversations et vos choix répétés (radio, chaîne, podcast, équipe, artiste, jeu), et peut vous poser une question par jour. Le décompte de ces choix est effacé après environ 90 jours sans nouvel usage, lors d'une utilisation suivante. Arès est réglé pour ne pas déduire ce qui touche à la santé, la religion, la politique, la sexualité, l'origine ou l'argent, mais une erreur reste possible. Dans Paramètres → **Mon profil**, vous voyez, corrigez et effacez tout, et vous pouvez couper cet apprentissage. Si vous effacez une base du profil ou un choix répété, seul son intitulé est gardé, pour ne pas le réapprendre.
- **Des données de santé, si vous en saisissez** : mesures (tension, glycémie, poids, température), médicaments, cycle, grossesse, vaccins. N'utilisez pas ces outils si vous ne voulez pas les confier au serveur.
- **Vos fichiers joints et créations** : le texte des PDF est gardé environ 7 jours ; les tableaux de données, documents et images créés, environ 30 jours.
- **Le réseau d'interconnexion** : si vous déclarez votre appareil comme super-pair, le serveur enregistre son nom, son adresse réseau (adresse IP ou nom, et port), son identifiant réseau, sa visibilité et l'heure de son dernier signe de vie. Un super-pair public est proposé, avec son adresse, à tous les comptes du serveur ; un super-pair privé n'est montré que par son nom, et son adresse n'est donnée qu'aux appareils que vous admettez. Si vous demandez l'accès à un super-pair privé, son propriétaire voit votre nom affiché et votre identifiant réseau. Tout cela s'efface quand vous cessez d'être super-pair, quittez un super-pair ou supprimez votre compte. Les relevés publiés par les relais (section 2) sont gardés 7 jours.
- **Le verrou vocal, si vous l'activez** : des empreintes de voix, qui sont des données biométriques. L'enregistrement audio n'est pas gardé. Demandez leur accord aux personnes dont vous enregistrez la voix.
- **Les tâches Claude Code**, pour les comptes autorisés : demandes, résultats et fichiers.
- **Des journaux techniques** : adresse IP, adresse demandée et heure.

Le serveur n'enregistre pas le fil de vos discussions avec Arès.

### Ce qui est envoyé à d'autres services

- **Intelligence artificielle** : vos messages, les photos à lire, votre voix, ce qu'Arès a retenu de vous et les résultats de ses outils sont envoyés au fournisseur choisi par l'administrateur : Google (Gemini), OpenAI, Anthropic, OpenRouter, Groq ou ElevenLabs. En conversation vocale, votre appareil communique directement avec lui. Si vous demandez à Arès de lire vos messages FONEX à voix haute, leur contenu lui est aussi transmis. Chaque fournisseur applique ses propres règles de conservation et d'utilisation, et peut se trouver hors de votre pays.
- **Recherche d'informations** : pour la météo, les cartes, les actualités, le sport ou les cours, le serveur envoie votre recherche (par exemple une ville), sans votre nom ni votre identifiant, à des services comme Open-Meteo, OpenStreetMap, Google Actualités, Wikipédia, ESPN, Open Food Facts et Open Prices, Himalayas (emplois) ou ROR (universités).
- **Contenus affichés** : les cartes, vidéos YouTube, radios, chaînes de télévision, podcasts et certaines images sont chargés directement par votre appareil. Ces services voient votre adresse IP.

### Application TV

L'application TV, même sans compte Arès, demande la liste des chaînes au serveur Arès. Les chaînes elles-mêmes sont chargées directement depuis leurs propres serveurs, qui voient votre adresse IP.

Pour mesurer l'audience, l'application envoie au serveur Arès, pendant que l'image passe : la chaîne regardée, au début puis chaque minute, et le temps regardé. Elle y joint un numéro tiré au hasard à l'installation, sans lien avec votre identité FONEX ni avec un compte Arès, et un numéro tiré au hasard à chaque lecture.

Le serveur n'enregistre ni ce numéro, ni votre adresse IP, ni votre pays. Il garde seulement une empreinte de ce numéro calculée avec une clé qui change chaque jour. Il peut ainsi compter les spectateurs distincts d'une journée, mais pas vous suivre d'un jour à l'autre. Ces empreintes et ces clés sont effacées au bout de deux jours.

Le nombre de personnes qui regardent une chaîne en ce moment peut s'afficher sur l'image, pour tous ses spectateurs : c'est un simple nombre, qui ne dit rien de qui regarde.

Ne restent ensuite que des totaux par chaîne : spectateurs, lectures, temps regardé et pic de spectateurs, par jour et, pendant 8 jours, par heure. L'administrateur du serveur les consulte dans sa console. La télévision d'Arès fait la même mesure. Désinstaller l'application efface le numéro tiré au hasard.

## 4. Votre position

La position est facultative et n'est jamais relevée en arrière-plan. Elle sert seulement :

- **au suivi d'une course ou d'une marche** que vous démarrez : le tracé est calculé sur votre appareil et n'est pas envoyé ;
- **au bouton « Autour de ma position »** d'Arès : la position, arrondie à une centaine de mètres, est envoyée au serveur Arès, qui interroge OpenStreetMap sur cette zone. Elle n'est pas enregistrée dans votre compte ; la zone cherchée peut rester temporairement dans la mémoire vive du serveur, sans lien avec vous ;
- **à l'alerte aux proches** (« SOS ») : la position exacte est ajoutée à un message préparé sur votre appareil. Elle n'est pas envoyée au serveur Arès ; elle ne part que si vous envoyez ce message par SMS ou WhatsApp.

## 5. Autorisations Android

Elles sont demandées au moment où une fonction en a besoin. Vous pouvez les refuser ou les retirer dans les réglages d'Android.

| Autorisation | Pourquoi |
|---|---|
| Fichiers, photos, vidéos, musique | Choisir les fichiers à envoyer, parcourir le stockage, enregistrer les fichiers reçus |
| Appareils à proximité (Bluetooth, Wi-Fi) | Trouver les appareils proches et s'y connecter |
| Localisation | Les trois usages de la section 4. Jusqu'à Android 11 pour le Bluetooth et 12L pour le Wi-Fi Direct, Android l'exige aussi pour trouver les appareils proches |
| Caméra | Appels vidéo, QR codes, photos, Studio |
| Micro | Appels, messages vocaux, Arès, Studio |
| Capture d'écran | Partager ou diffuser votre écran, après confirmation à chaque fois |
| Notifications | Messages, appels et rappels |
| Service de premier plan | Poursuivre les transferts et rester joignable écran éteint |

## 6. Conservation et suppression

- **Sur votre appareil** : supprimez messages, historique et emplacements dans l'application, ou désinstallez-la. Les fichiers reçus enregistrés dans le stockage partagé sont à supprimer à part.
- **Sur le serveur Arès** : vous pouvez effacer la plupart des éléments un par un, ou tout le compte (ci-dessous). Désinstaller l'application **ne supprime pas** le compte Arès.

### Supprimer un compte Arès

**Dans l'application** : Arès → Paramètres → **Supprimer mon compte Arès**. L'effacement est immédiat et définitif : compte, mémoire, rappels, données de santé, d'argent et d'école, voix, documents, images et fichiers. Seuls vos compteurs d'utilisation du jour restent, pour éviter les abus ; ils sont effacés à partir du lendemain, lors d'une inscription ou d'une suppression suivante. Votre abonnement en cours est effacé avec le compte. Une empreinte illisible de chaque code d'abonnement déjà utilisé est gardée un an, pour qu'il ne puisse pas resservir. Dans le journal de l'administrateur, les lignes qui vous concernaient restent, mais votre compte y est remplacé par « compte supprimé ». Les journaux techniques et les sauvegardes éventuelles dépendent de l'administrateur.

**Sans l'application** : écrivez à l'administrateur du serveur en donnant votre identifiant FONEX (Arès → Paramètres → Compte) ou, à défaut, votre nom affiché. Pour un serveur que nous administrons, écrivez à **leonelfofou98@gmail.com** : nous pourrons vous demander de confirmer que le compte est bien le vôtre.

## 7. Vos droits

Selon la loi de votre pays, vous pouvez demander à consulter, corriger, recevoir ou supprimer vos données, retirer votre accord et saisir l'autorité de protection des données. Comme transferts et messages ne passent pas par nous, nous ne pouvons agir que sur les serveurs Arès que nous administrons.

## 8. Enfants

FONEX ne s'adresse pas spécialement aux enfants, et la fonction Rencontre est réservée aux adultes. Les outils d'école et de vaccins sont prévus pour que les parents y notent les informations de leurs enfants.

## 9. Contact et modifications

Pour toute question ou demande : **leonelfofou98@gmail.com**

Cette politique peut évoluer ; la date en haut de page indique la dernière version.

---

© 2026 Leonel FOFOU — FONEX. Tous droits réservés.
