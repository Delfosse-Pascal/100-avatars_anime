# 100 Avatars Anime — Atelier Couture Numérique

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 100-avatars_anime »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/100-avatars_anime/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 4 · images : 100 · sous-dossiers (non versionnés) : 2 |
| `.claude/` | code : 1 |
| `musique/` | audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Mini-site statique présentant une collection de **100 avatars anime** (PNG fixes
et GIF animés, format ~94–96 px). Aucune dépendance externe obligatoire :
le site fonctionne entièrement hors-ligne, ouvrable directement depuis le
système de fichiers (`file://…`).

---

## Structure du site

```
/100-avatars_anime/
├── index.html        ← Accueil racine (présentation + liens vers les galeries)
├── galerie-1.html    ← Galerie I : avatars 01 → 50
├── galerie-2.html    ← Galerie II : avatars 51 → 100
├── musique.html      ← Fenêtre indépendante du lecteur audio
├── README.md         ← Ce fichier
├── 01.png … 100.gif  ← Les 100 médias
```

Pagination : la collection dépassant ~50 médias, elle est scindée en
deux galeries reliées par navigation explicite (Précédent / Suivant / numéros).

---

## Comment ouvrir le site localement

1. Ouvrir le dossier `100-avatars_anime`.
2. Double-cliquer sur **`index.html`**.
3. Le navigateur par défaut s'ouvre sur l'accueil.

Aucune installation, aucun serveur web : tout fonctionne en `file://`.
Testé sur Chrome, Firefox et Edge récents.

---

## Fonctionnalités disponibles

### Barre d'outils (en haut de chaque page)
Une seule ligne centrée contenant quatre boutons :

| Bouton | Action |
|--------|--------|
| 🎵 **Musique** | Ouvre le lecteur audio dans une fenêtre indépendante. La fenêtre reste active lors des changements de page → la musique ne s'interrompt pas. |
| ✒️ **Police** | Cycle entre 5 polices : calligraphique (par défaut), Georgia, Courier, Helvetica, Verdana. Préférence persistée dans `localStorage`. |
| ⌂ **Accueil** | Retour à `index.html` racine. |
| ◐ **Mode** | Bascule clair / sombre, persistance `localStorage`. |

### Menu social
Liens centrés en tête de page : Pinterest, Flickr, Tumblr, X, YouTube
(s'ouvrent dans un nouvel onglet).

### Galeries
- Grille adaptative en CSS Grid (`auto-fill`).
- Chaque vignette affiche : nom du fichier, dimensions (94×94 ou 96×96), taille en Ko.
- **Lightbox** au clic : agrandissement plein écran (×4 pour révéler le détail pixellisé).
  - `Échap` ferme.
  - `←` / `→` naviguent entre les avatars.
  - Clic hors de l'image ferme également.
- Layouts distincts entre les deux galeries (mosaïque décalée, frames octogonales, etc.).

### Lecteur musical
Fenêtre popup `musique.html` (480×540) avec **playlist intégrée** des
7 fichiers `.mp3` du sous-dossier `musique/` :

- Liste cliquable, piste en cours surlignée.
- Boutons ⏮ Précédent / Suivant ⏭ / 🔀 Aléatoire / 🔁 Boucle.
- Auto-enchaînement quand la piste se termine (boucle ou aléa actif).
- Position de lecture + piste en cours mémorisées (`localStorage`)
  → reprise au même endroit à la prochaine ouverture.
- Fenêtre indépendante : reste ouverte pendant la navigation entre
  galeries → persistance audio garantie.

Pistes incluses : `musique/Musique (1).mp3` à `musique/Musique (7).mp3`.

---

## Charte visuelle

Thème **haute couture** :
- **Couleurs** : noir, ivoire, rouge, argent (+ or pâle en touche).
- **Motifs** : aiguilles, rubans métriques, points de couture stylisés
  via CSS (clip-paths, dégradés répétés).
- **Animations** : fade-in à l'arrivée, hover translaté, miroitement du
  bouton Musique. Aucun effet excessif.
- **Variations** : chaque page possède une mise en page distincte
  (hero centré, en-tête décalé avec règle à coudre, mosaïque ondulante…).

---

## Ressources externes

Les pages référencent quelques ressources hébergées sur
`filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/` (favicon, CSS, JS du site
principal de Pascal Delfosse). Elles sont chargées en bonus visuel mais
**leur échec est silencieux** (`onerror="this.remove()"`) — aucune page
n'est cassée si Internet est indisponible. Le rendu local reste complet
grâce aux styles inlinés.

---

## Notes curseurs

Aucun fichier `.cur` ni `.ani` n'est présent dans ce dossier — la
collection est exclusivement composée d'images. Cette section est
mentionnée pour conformité avec le cahier des charges du générateur ;
elle n'est pas applicable à la présente collection.

---

## Récapitulatif des pages produites

- `index.html` — accueil avec présentation et accès aux deux galeries.
- `galerie-1.html` — 50 avatars (01 → 50).
- `galerie-2.html` — 50 avatars (51 → 100).
- `musique.html` — popup du lecteur audio.
- `README.md` — ce document.

---

*Collection 100 Avatars Anime · Atelier Pascal Delfosse · 2026*
