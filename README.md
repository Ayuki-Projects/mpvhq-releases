# MPVHQ

MPVHQ est un lecteur vidéo et audio pour **Windows et Linux x64**. Il associe le moteur mpv à des commandes de lecture, des réglages d’image et de sous-titres, et une interface personnalisable.

[Télécharger MPVHQ sur la page des versions](https://github.com/Ayuki-Projects/mpvhq-releases/releases)

## Quel paquet choisir ?

| Édition | Fonctions |
| --- | --- |
| **Light** | Lecture vidéo SDR/HDR, réglages d’image et sous-titres. |
| **Normal** | Light avec bibliothèque musicale locale et NAS, métadonnées FLAC/MP3/ALAC, pochettes, Artwork Hub, radios, favoris et profils audio. |
| **Édition** | Normal avec découpe A/B et export MKV sans réencodage via FFmpeg et ffprobe embarqués. Les limites s’alignent sur les images clés. |

## Télécharger MPVHQ 0.9.16

**Préversion du 12 décembre 2026 · 15af8c2904ce** — Choisis **Normal** ou **Édition** pour tester les radios personnelles et les tuiles musicales.

### Installateur Windows x64

- [MPVHQ Windows x64 Normal Installateur (.exe)](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/MPVHQ-Windows-x64-Normal-Setup.exe) · 96 Mio
- SHA‑256 de l’installateur `5637298e44238f6483fa15814876113e3887a29f0927b1acb8360e066b01995a`

L’installateur permet une installation pour le compte courant ou une extraction portable dans le dossier choisi.

### Portables Windows x64

- [MPVHQ Windows x64 Light Portable (.zip)](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/MPVHQ-Windows-x64-Light.zip) · 135 Mio
- [MPVHQ Windows x64 Normal Portable (.zip)](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/MPVHQ-Windows-x64-Normal.zip) · 136 Mio
- [MPVHQ Windows x64 Édition Portable (.zip)](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/MPVHQ-Windows-x64-Edition.zip) · 212 Mio

[Sommes SHA‑256 de Windows](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/SHA256SUMS-Windows.txt)

### Portables Linux x64

- [MPVHQ Linux x64 Light Portable (.tar.gz)](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/MPVHQ-Linux-x64-Light.tar.gz) · 69 Mio
- [MPVHQ Linux x64 Normal Portable (.tar.gz)](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/MPVHQ-Linux-x64-Normal.tar.gz) · 69 Mio
- [MPVHQ Linux x64 Édition Portable (.tar.gz)](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/MPVHQ-Linux-x64-Edition.tar.gz) · 72 Mio

[Sommes SHA‑256 de Linux](https://github.com/Ayuki-Projects/mpvhq-releases/releases/download/v0.9.16-preview.r20261212124528.15af8c2904ce/SHA256SUMS-Linux.txt)

[Page de la préversion et fichiers complémentaires](https://github.com/Ayuki-Projects/mpvhq-releases/releases/tag/v0.9.16-preview.r20261212124528.15af8c2904ce)

## Essayer les radios et les tuiles

- **Musique → Radios Internet** — Ajoute une station avec son nom et son adresse de flux HTTP ou HTTPS, ou cherche-la dans Radio Browser. Retrouve-la dans **Mes radios** et range-la parmi tes favoris ou dans un dossier. Sous Linux, la recherche en ligne utilise `/usr/bin/curl`.
- **Tuiles musicales** — Déplace les tuiles, choisis leurs couleurs puis enregistre ton agencement. **Échap** ferme le menu au premier plan. Le bouton **Fermer** masque le panneau sans interrompre la lecture.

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
