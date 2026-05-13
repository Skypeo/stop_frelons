# STOP Frelons Dératisation 19 — Site multi-pages

## Projet

Refonte du site (futur domaine `stopfrelons19.fr`, anciennement stop-frelons-deratisation.fr) — entreprise dératisation à Brive / Corrèze, dirigée par Grégory Hugue, à partir d'une maquette one-page fournie par le boss.

**Cible** : site de production destiné à être mis en ligne.

## Stack

- **HTML5** statique multi-pages, écrit à la main
- **CSS pur** dans `css/styles.css` — pas de framework utility-class, pas de build step. Variables CSS dans `:root` pour les tokens.
- **JS vanilla** dans `js/main.js` — pas de framework, pas de bundler
- **Polices** : Inter via Google Fonts
- **Vidéo hero** : `hero-animation.mp4` à la racine

## Règles de code

- **Pas de CSS inline** : ni `<style>` blocks, ni `style=""`
- **Pas de Tailwind ni autre utility framework**
- **Classes sémantiques** : `.hero`, `.service-card`, `.btn-primary` — pas de `.flex .py-20 .gap-4`
- **HTML / CSS / JS strictement séparés** : `index.html` ne contient que du HTML, tout le style va dans `styles.css`, tout le JS dans `main.js`
- Si un nouveau composant est introduit, étendre `styles.css` et le réutiliser sur toutes les pages

## Arborescence

```
Stop-frelons/
├── index.html                       Page d'accueil (design maquette préservé)
├── css/styles.css                   Tous les styles
├── js/main.js                       Tout le JS (header scroll, reveal, counters, lightbox)
├── pages/
│   ├── traitement-nuisibles/
│   │   ├── index.html               Page parent "Traitement de nuisibles"
│   │   ├── destruction-nids-frelons-guepes.html
│   │   ├── deratisation-rats-souris-taupes.html
│   │   ├── desinsectisation-fourmis.html
│   │   ├── desinsectisation-cafards-blattes-punaises.html
│   │   ├── traitement-chenilles-processionnaires.html
│   │   └── desinsectisation-moustiques-tigres.html
│   ├── nettoyage-toiture-demoussage.html
│   ├── traitement-charpente.html
│   └── desinfection.html
├── img/                             Photos prestations (Frelon1..9 + logo)
├── hero-animation.mp4
└── CLAUDE.md
```

## Design system

### Couleurs

| Token              | Hex        | Usage                                  |
| ------------------ | ---------- | -------------------------------------- |
| `--color-ink`      | `#0F172A`  | Texte principal, fonds sombres         |
| `--color-ink-2`    | `#1F2937`  | Texte secondaire foncé                 |
| `--color-cream`    | `#FAFAFA`  | Fond principal clair                   |
| `--color-hornet`   | `#DC2626`  | Accent principal (rouge frelon)        |
| `--color-hornet-dark` | `#B91C1C` | Hover boutons rouges                 |
| `--color-amber`    | `#FACC15`  | Accent secondaire (jaune frelon)       |
| `--color-slate`    | `#475569`  | Texte secondaire                       |
| `--color-line`     | `#E5E7EB`  | Bordures, séparateurs                  |

### Typographie

- Inter (300, 400, 500, 600, 700, 800, 900)
- Titres : font-weight 900, letter-spacing -0.022em
- Body : 1rem (1.125rem sur desktop)

### Composants partagés (à respecter sur toutes les pages)

- **Header** : fixe en haut, transparent sur fond sombre/hero, devient blanc translucide au scroll (≥ 40 px). Dropdown sous "Traitement de nuisibles".
- **Footer** : 3 colonnes (logo + description / prestations / coordonnées) + bandeau légal en bas. Fond `--color-ink`.
- **Mobile sticky CTA** : barre fixe en bas avec téléphone, visible uniquement < 768px.
- **Breadcrumb** : "Accueil > [page courante]" en haut des sous-pages.

## Workflow pages secondaires

1. Le user copie-colle le contenu de l'ancien site (page par page)
2. Adapter ce contenu au design system de la maquette : réutiliser hero (sans vidéo, juste un titre + breadcrumb), sections services en réutilisant `.service-card`, etc.
3. Conserver navigation et footer identiques sur toutes les pages
4. Optimiser les images en WebP si fournies en JPG/PNG

## Pages

- **Accueil** (`/`) : hero vidéo + 3 piliers services + pourquoi nous + méthode 5 étapes + galerie + certifications + avis + contact + footer
- **Traitement de nuisibles** (parent) : présentation générale + liens vers les 6 sous-pages
- **Sous-pages nuisibles** : Frelons & guêpes, Rats / souris / taupes, Fourmis, Cafards / blattes / punaises, Chenilles, Moustiques
- **Nettoyage et démoussage** : démoussage toiture, drone, vapeur basse pression
- **Traitement de charpente** : termites, capricornes, vrillettes
- **Désinfection** : particuliers, professionnels, collectivités

## Téléphone & contact

- Téléphone : `07 56 80 99 99` (tel: `+33756809999`)
- Email : `stopfd19@gmail.com`
- Adresse : 11 Impasse des Lettres, 19360 Malemort-sur-Corrèze
- Disponibilité : 24h/24, 7j/7

## SEO

- Chaque page a son propre `<title>`, `<meta description>`, OG/Twitter cards
- Schema.org PestControl reste sur l'accueil
- Sitemap à générer une fois toutes les pages créées
