# MPVHQ

MPVHQ est un lecteur vidéo et audio pour **Windows et Linux x64**. Il associe le moteur mpv à des commandes de lecture, des réglages d’image et de sous-titres, et une interface personnalisable.

[Télécharger MPVHQ sur la page des versions](https://github.com/Ayuki-Projects/mpvhq-releases/releases)

## Quel paquet choisir ?

Les liens ci-dessous pointent vers la [préversion publique 0.9.16](https://github.com/Ayuki-Projects/mpvhq-releases/releases/tag/v0.9.16-preview.r20261211205420.144ad9008412).

| Édition | Fonctions | Windows x64 portable | Linux x64 portable |
| --- | --- | --- | --- |
| **Light** | Lecture vidéo SDR/HDR, réglages d’image et sous-titres. | [ZIP · 135 Mio](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Windows-x64-Light.zip) | [.tar.gz · 69 Mio](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Linux-x64-Light.tar.gz) |
| **Normal** | Fonctions de Light et bibliothèque musicale, radios, favoris et profils audio. | [ZIP · 136 Mio](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Windows-x64-Normal.zip) | [.tar.gz · 69 Mio](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Linux-x64-Normal.tar.gz) |
| **Édition** | Fonctions de Normal et découpe A/B avec export MKV via FFmpeg et ffprobe. | [ZIP · 212 Mio](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Windows-x64-Edition.zip) | [.tar.gz · 72 Mio](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Linux-x64-Edition.tar.gz) |

**Bibliothèque musicale.** Normal et Édition gèrent les dossiers locaux et les partages NAS, les métadonnées FLAC, MP3 et ALAC, les pochettes et la connexion à Artwork Hub.

**Export vidéo.** Édition embarque FFmpeg et ffprobe. Choisis les points A et B pour exporter un extrait MKV sans réencodage, avec des limites alignées sur les images clés.

**Installateur Windows.** L’[installateur Normal · 96 Mio](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Windows-x64-Normal-Setup.exe) installe le lecteur pour le compte courant ou extrait une copie portable dans le dossier choisi.

Les archives sans nom d’édition restent disponibles pour les installations existantes. Les [outils Linux en ligne de commande](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261211205420.144ad9008412/MPVHQ-Linux-core-tools-x64.tar.gz) sont proposés séparément.

## Fonctionnalités

- **Lecture** avec gestion des chapitres, listes de lecture et sélection des pistes audio et des sous-titres.
- **Image** avec choix du ratio, zoom, recadrage des bandes et réglages SDR/HDR. La sortie HDR native dépend de l’écran, du pilote et de la configuration du système.
- **Sous-titres** avec prise en charge d’ASS et de SRT, réglage de la synchronisation, de la police, de la taille et de la hauteur.
- **Interface** avec thèmes et choix de la langue en français, anglais, allemand ou espagnol.
- **Sous Windows**, historique des fichiers récents et rapport MediaInfo exportable en TXT ou NFO.

### Démarrer

- **Windows portable** — extraire le ZIP puis lancer `MPVHQ.exe` dans le dossier extrait.
- **Linux portable** — extraire l’archive puis lancer `./MPVHQ` dans le dossier extrait. La commande `./MPVHQ --install-user` ajoute une entrée au menu pour le compte courant. Les paquets sont testés sur Ubuntu, Arch Linux et Fedora.

## Versions et mises à jour

La **0.9.16** apporte des fenêtres d’informations plus lisibles sous Windows et l’export MediaInfo en TXT ou NFO. Les paquets publics de cette version inaugurent un canal de mises à jour accessible sans compte ni jeton GitHub.

Plusieurs préversions peuvent partager le même numéro. La date et l’identifiant de compilation dans leur tag permettent de les distinguer. L’option **Inclure les préversions** permet de choisir si elles apparaissent lors des vérifications.

Dans le lecteur, **Vérifier les mises à jour…** cherche le paquet adapté à ton système et à ton édition. La vérification au démarrage est facultative. Le lecteur ouvre la page de téléchargement, puis tu installes ou extrais la mise à jour.

## Sources et intégrité des téléchargements

Chaque préversion fournit une archive `MPVHQ-Source.tar.gz` avec les sources et scripts de compilation correspondants, ainsi que des fichiers `SHA256SUMS-*.txt` pour contrôler les téléchargements. Les licences et crédits sont indiqués dans `License.txt` et `THIRD_PARTY.md` dans l’archive des sources.

MPVHQ s’appuie sur le moteur mpv et reprend des composants de mpv.net. [mpv](https://mpv.io/) · [mpv.net](https://github.com/mpvnet-player/mpv.net)

## English

MPVHQ is a customizable mpv-based player for Windows and Linux x64. Choose **Light** for video playback, **Normal** for video and the music library, or **Edition** for the same features with bundled FFmpeg A/B clip export. Windows users can also download the Normal installer for per-user installation.

Public update checks work without GitHub credentials. Each release includes the matching source snapshot and SHA-256 checksums. [Downloads and release notes](https://github.com/Ayuki-Projects/mpvhq-releases/releases)
