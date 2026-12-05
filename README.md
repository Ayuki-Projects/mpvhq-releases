# MPVHQ

MPVHQ est un lecteur vidéo et audio pour **Windows et Linux x64**. Il associe le moteur mpv à des commandes de lecture, des réglages d’image et de sous-titres, et une interface personnalisable.

[Télécharger MPVHQ sur la page des versions](https://github.com/Ayuki-Projects/mpvhq-releases/releases)

## Fonctionnalités

- **Lecture** avec gestion des chapitres, listes de lecture et sélection des pistes audio et des sous-titres.
- **Image** avec choix du ratio, zoom, recadrage des bandes et réglages SDR/HDR. La sortie HDR native dépend de l’écran, du pilote et de la configuration du système.
- **Sous-titres** avec prise en charge d’ASS et de SRT, réglage de la synchronisation, de la police, de la taille et de la hauteur.
- **Interface** avec thèmes et choix de la langue en français, anglais, allemand ou espagnol.
- **Sous Windows**, historique des fichiers récents et rapport MediaInfo exportable en TXT ou NFO.

## Quel paquet choisir ?

| Système et variante | Fichier à télécharger | Contenu et usage |
| --- | --- | --- |
| **Windows — Installateur** | `MPVHQ-Windows-x64-Setup.exe` | Installe le lecteur standard pour le compte courant ou extrait une copie portable dans le dossier choisi. |
| **Windows — Portable** | `MPVHQ-Windows-x64.zip` | Lecteur standard prêt à lancer après extraction. |
| **Windows — Édition** | `MPVHQ-Windows-x64-Edition.zip` | Lecteur portable avec FFmpeg et ffprobe pour découper et exporter des extraits. |
| **Linux — Portable** | `MPVHQ-Linux-x64.tar.gz` | Lecteur graphique autonome. |
| **Linux — Édition** | `MPVHQ-Linux-x64-Edition.tar.gz` | Lecteur graphique avec FFmpeg et ffprobe embarqués pour la découpe locale. |
| **Linux — Core Tools** | `MPVHQ-Linux-core-tools-x64.tar.gz` | Outil Rust `mpvhq-tool` destiné à la ligne de commande. |

Les paquets **Édition** permettent de choisir un début A et une fin B, puis d’exporter l’extrait dans un MKV en copie de flux. Les limites de la découpe s’alignent sur les images clés.

### Démarrer

- **Windows portable ou Édition** — extraire le ZIP puis lancer `MPVHQ.exe` dans le dossier extrait.
- **Linux portable ou Édition** — extraire l’archive puis lancer `./MPVHQ` dans le dossier extrait. La commande `./MPVHQ --install-user` ajoute une entrée au menu pour le compte courant. Les paquets sont testés sur Ubuntu, Arch Linux et Fedora.

## Versions et mises à jour

La **0.9.16** apporte des fenêtres d’informations plus lisibles sous Windows et l’export MediaInfo en TXT ou NFO. Les paquets publics de cette version inaugurent un canal de mises à jour accessible sans compte ni jeton GitHub.

Plusieurs préversions peuvent partager le même numéro. La date et l’identifiant de compilation dans leur tag permettent de les distinguer. L’option **Inclure les préversions** permet de choisir si elles apparaissent lors des vérifications.

Dans le lecteur, **Vérifier les mises à jour…** cherche le paquet adapté à ton système et à ton édition. La vérification au démarrage est facultative. Le lecteur ouvre la page de téléchargement, puis tu installes ou extrais la mise à jour.

## Sources et intégrité des téléchargements

Chaque préversion fournit une archive `MPVHQ-Source.tar.gz` avec les sources et scripts de compilation correspondants, ainsi que des fichiers `SHA256SUMS-*.txt` pour contrôler les téléchargements. Les licences et crédits sont indiqués dans `License.txt` et `THIRD_PARTY.md` dans l’archive des sources.

MPVHQ s’appuie sur le moteur mpv et reprend des composants de mpv.net. [mpv](https://mpv.io/) · [mpv.net](https://github.com/mpvnet-player/mpv.net)

## English

MPVHQ is a customizable mpv-based player for Windows and Linux x64. Pick the Windows installer for per-user installation, the portable package for playback, or **Edition** for bundled A/B clip export tools. **Linux Core Tools** provides the command-line utility.

Public update checks work without GitHub credentials. Each release includes the matching source snapshot and SHA-256 checksums. [Downloads and release notes](https://github.com/Ayuki-Projects/mpvhq-releases/releases)
