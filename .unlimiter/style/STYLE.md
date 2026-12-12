# CityPal — style sheet for The Unlimiter

> **Purpose**: let The Unlimiter rebuild the look and feel of the City Groom
> repository (product name **CityPal**) without reading the code.
> **Written**: 2026-12-12, from the repository state at commit `f0d0d40`.
> **Authority**: this sheet only summarises. The reference documents prevail:
> [`docs/DESIGN.md`](../../docs/DESIGN.md) (visual direction, navigation,
> tokens, brand) and [`packages/ui/src/theme.css`](../../packages/ui/src/theme.css)
> (the actual token values). Every value below is copied from a cited file;
> nothing is invented. Gaps are listed at the end.

![CityPal entry banner](images/hero.svg)

## 1. Identity

| Item | Value | Source |
|---|---|---|
| Repository / project | City Groom | `README.md` |
| Product name | **CityPal** (customer app), **CityPal Pro** (partner portal) | `apps/customer/src/i18n/fr.ts` (`app.name`), `apps/portal/src/i18n/fr.ts` |
| Tagline | « Le compagnon des citadins : services de quartier et consigne » | `apps/customer/src/i18n/fr.ts` (`app.tagline`), `public/manifest.webmanifest` |
| Portal tagline | « L’espace des commerces, des coursiers à vélo et de l’équipe » | `apps/portal/src/i18n/fr.ts` |
| Mission line | « Simplifier la vie en ville. Et la rendre plus verte. » | `apps/portal/src/i18n/fr.ts` (`mission.hero.title`) |
| What it is | Connected lockers linking Grenoble residents with city-centre service shops (laundry, ironing, shoe repair, repairs…); cargo-bike couriers carry items between locker and shop | `README.md`, `docs/PRODUCT.md` |
| Stage | Demo (real map and real shops, simulated lockers and orders) | `README.md`, `docs/DEMO.md` |
| UI language | French only, through i18n | `CLAUDE.md`, `apps/*/src/i18n/fr.ts` |

Trademark checks on the name are still open (`docs/PRODUCT.md`, open
question 7; `PROD:` comment in `fr.ts`).

### The mark

![CityPal mark](../../packages/ui/brand/citypal-mark.svg)

A white **"C"** whose upper end sprouts a **honey leaf**, on a rounded
**emerald-to-teal tile** (`#1fa67d` → `#0e7a5c` → `#12808a`; leaf `#e8c468`,
vein `#8a6414`). The C is the city and its open circle (a service that comes
back), the leaf the ecological promise, the green-to-teal gradient the digital
side. Readable down to 16 px. Always shown with the name as text; never
stretched, recoloured or put on a busy photo (`docs/DESIGN.md` "Brand").

Sources: `packages/ui/brand/citypal-mark.svg` (master),
`packages/ui/src/BrandMark.vue` (same drawing as a component),
`scripts/build-brand-icons.cjs` (generates `apps/*/public/icon-*.png`,
`favicon.svg`, `apple-touch-icon.png`). The Android launcher icons are still
Capacitor's defaults (`docs/DESIGN.md`); they are not part of the brand.

## 2. Mood and intended emotion

The owner's brief, quoted in `docs/DESIGN.md` (2026-10-25): **"stay in the
green; ecological, welcoming, but also tech and digital; lively, with
animation; not colourful in every direction; refined"**.

How the brief evolved (same source) — useful to understand what to avoid:

1. First brief: a **very soft** interface ("très douce").
2. 2026-10-24: green, warm lemon and cream, frosted glass, colour halos →
   judged **childish**.
3. 2026-10-25: more professional → judged **too sad**; then a blue / yellow /
   green attempt with a gradient hero band → rejected as **too colourful**
   ("ce n'est pas un cirque"); the menu green looked **olive**.
4. Current: one family of greens, soft contrasts, frosted glass over a slow
   aurora, colour only where it carries meaning.

Emotion to convey: calm confidence of a neighbourhood service, a green city,
discreet technology. Keywords: *écologique, accueillant, numérique, vivant,
raffiné, sobre*.

![Page background](images/fond.svg)

## 3. References

The repository names no external design references (no moodboard, no
competitor list). The only visual references in the repository are:

- **Real photos of green Grenoble** (gardens, tram lines) used by the photo
  stories, from Wikimedia Commons with their credits
  (`apps/portal/src/data/missionPhotos.ts`,
  `apps/customer/src/data/scooterPhotos.ts`):

| Photo | Place | Author · licence |
|---|---|---|
| ![](../../apps/portal/src/assets/mission/cours-jean-jaures.jpg) | Cours Jean Jaurès towards the Bastille | DimiTalen · CC0 |
| ![](../../apps/portal/src/assets/mission/jardin-de-ville-hotel-de-ville.jpg) | Jardin de Ville | Guilhem Vellut · CC BY 2.0 |
| ![](../../apps/portal/src/assets/mission/ile-verte-tram.jpg) | Île Verte tram stop | Kyro · CC BY 3.0 |
| ![](../../apps/portal/src/assets/mission/caserne-de-bonne-canal.jpg) | Jardin de la Caserne de Bonne | Guilhem Vellut · CC BY 2.0 |
| ![](../../apps/customer/src/assets/scooters/frankfurt-lockers.jpg) | Bicycle lockers, Frankfurt (illustrates the idea, not CityPal equipment) | Alexis Jazz · CC BY 4.0 |
| ![](../../apps/customer/src/assets/scooters/vilnius-scooter-park.jpg) | Electric scooter, Vilnius (illustrates the idea) | Андрей Романенко · CC BY-SA 4.0 |

  Any reuse must keep the author and licence credit.
- **Ionic** components and **Ionicons** outline icons (the UI framework,
  `docs/adr/0002-technical-stack.md`).
- **MapLibre GL** maps on OpenStreetMap vector tiles (`README.md`).

## 4. Palette

All values from `packages/ui/src/theme.css` (light, then dark). Components use
only these tokens.

| Role | Token | Light | Dark | Comment |
|---|---|---|---|---|
| Page ground | `--cg-ground` | `#f3f7f5` | `#0b1411` | Pale green-white; deep green-black in dark mode (no khaki) |
| Surface | `--cg-surface` | `#fbfdfc` | `#111d19` | Opaque surfaces, text on green |
| Soft surface | `--cg-surface-soft` | `#e8f0ec` | `#1a2a25` | Chips, inactive controls |
| Text | `--cg-ink` | `#17322b` | `#e6f0ec` | Deep green, softer than black |
| Secondary text | `--cg-ink-soft` | `#5b6f69` | `#9fb3ab` | |
| Action green | `--cg-leaf` | `#0e7a5c` | `#4fd1a1` | Emerald; white text on it 5.3:1 |
| Mint tint | `--cg-leaf-soft` | `#e0f1e9` | `#123a33` | Selected menu item, accent background |
| Strong green | `--cg-pine` | `#0b5040` | `#9be6c8` | Text on mint backgrounds |
| Teal | `--cg-teal` | `#12808a` | `#5cc8d0` | The "digital" touch: logo gradient, consigne and location cues |
| Honey | `--cg-sun` | `#e8c468` | `#d9b55e` | Promotions and "to do" only (the lemon "hurt the eyes") |
| Honey tint | `--cg-sun-soft` | `#f7edcf` | `#3a3226` | |
| Honey text | `--cg-sun-strong` | `#8a6414` | `#e3c06a` | Honey as text or icon (5:1) |
| Sky | `--cg-sky` / `-soft` | `#1a5fb8` / `#dfeaff` | `#8fbaff` / `#172a4d` | Status "in a locker" |
| Coral | `--cg-coral` / `-soft` | `#b04a24` / `#fbe1d6` | `#f2a585` / `#45261b` | Accent, promotion theme |
| Plum | `--cg-plum` / `-soft` | `#7a4a8c` / `#efe2f4` | `#d6b2e3` / `#3a2742` | Status "being processed" |
| Chart series 1 | `--cg-chart-1` | `#3f9a73` | `#43a678` | Never used for text |
| Chart series 2 | `--cg-chart-2` | `#d9822b` | `#cc7a38` | Never used for text |
| Glass | `--cg-glass` | `rgb(255 255 255 / 60%)` | `rgb(20 34 30 / 55%)` | Frosted cards, with `blur(18px) saturate(160%)` |
| Aurora | `--cg-aurora-1` / `-2` | `rgb(20 160 115 / 16%)` / `rgb(20 150 165 / 12%)` | `rgb(40 200 150 / 13%)` / `rgb(40 170 185 / 10%)` | Slow veil at the top of every screen |

Brand-only colours (mark tile): `#1fa67d` → `#0e7a5c` → `#12808a`.
Web app theme colour: `#0e7a5c`, background `#fbfdfc`
(`apps/customer/public/manifest.webmanifest`).

Colour rule (`docs/DESIGN.md` "Colour with intent"): green carries actions and
the selected item; **promotions are the only large colour blocks**; statuses
are small tinted tags; categories alternate emerald and teal only.

Status tones (`apps/customer/src/utils/tones.ts`, `.pill` in
`apps/customer/src/styles.css`): honey = something to do · sky = in a locker
· plum = being processed · denser green = ready to collect · grey = done.

## 5. Typography

- **Inter Variable**, bundled with the apps through `@fontsource-variable/inter`
  (`apps/*/package.json`, imported in `apps/*/src/main.ts`) so it works
  offline and in the Android app.
- Stack (`--cg-font`): `"Inter Variable", "Inter", system-ui, -apple-system,
  "Segoe UI", Roboto, sans-serif`.
- Weights: headings **700** (`h1`), titles and emphasis **600**, body 400; no
  black weights (`docs/DESIGN.md`). Headings use `text-wrap: balance` and
  `letter-spacing: -0.01em` (`theme.css`).
- Sizes in the customer app (`apps/customer/src/styles.css`): page title
  28 px / 600, section title 19 px / 600, chips 14 px / 700, small text
  13 px, status tags 12 px / 600.
- Buttons in **sentence case**, never Material capitals.

## 6. Shapes

- Radii (`theme.css`): `--cg-radius-l` **14 px** (cards), `--cg-radius-m`
  **10 px** (buttons, inputs), `--cg-radius-s` **8 px**, status tags **6 px**,
  `--cg-radius-pill` only for chips (filters) and counters.
- Borders: almost none; a **hairline inner edge** instead
  (`inset 0 0 0 1px rgb(255 255 255 / 70%)`), inputs with a 1 px
  `--cg-locker-door-edge` border.
- Shadows: soft and green-tinted — `--cg-shadow`
  `0 2px 10px rgb(15 60 45 / 6%)`, `--cg-shadow-strong`
  `0 12px 28px rgb(15 60 45 / 11%)` on hover. Buttons have **no** drop shadow.
- Page column 640 px max with 16 px gutters, 18 px gap between blocks
  (`apps/customer/src/styles.css`).

## 7. Iconography

- **Outline Ionicons** in tinted squares; **no emoji** in the interface (the
  typographic ✓ and rating stars ★ stay) (`docs/DESIGN.md`).
- One tone per top-level menu entry (emerald, teal, blue, coral, plum),
  inherited by its children; labels stay ink.
- Category pictograms and list-row icons: `apps/customer/src/utils/icons.ts`;
  menu icons: `apps/customer/src/navigation.ts`, `apps/portal/src/navigation.ts`.
- **Show, don't explain**: the locker is drawn (`packages/ui/src/LockerFront.vue`),
  the door the customer will use is highlighted, sizes are pictograms.

![Repeatable pattern](images/motif.svg)

## 8. Textures

- **Frosted glass** cards and side menu (`--cg-glass` + `--cg-glass-filter`).
- One slow **aurora** (emerald + teal radial gradients) behind the top of
  every screen (`ion-app::before` in `theme.css`). No scattered colour spots.
- **Photo stories**: full-screen chapters over cross-fading photos, frosted
  green cards, white text on a dark veil whatever the theme, photo credits
  at the bottom (`packages/ui/src/StoryBackdrop.vue`, `StoryCredits.vue`,
  `story.ts`).
- Promotion cards: diagonal gradients kept in dark mode "like a printed
  flyer" (`apps/customer/src/components/PromoCard.vue`): honey
  `#ecd08a → #f6e7bf`, green `#0f6b47 → #1b9463` (white text), coral
  `#f2a585 → #ffd2bd`.

## 9. Motion and micro-interactions

Durations from `--cg-motion` (**0.32 s**) and `--cg-ease`
(`cubic-bezier(0.2, 0.8, 0.2, 1)`); everything off under
`prefers-reduced-motion` (`theme.css`).

| Name | What | Source |
|---|---|---|
| `cg-drift` | Aurora wanders slowly, 30 s, alternate | `theme.css` |
| `cg-rise` | Page blocks rise 10 px and fade in, 0.45 s, 40 ms stagger | `theme.css`, `apps/customer/src/styles.css` |
| `cg-sheen` | Light sheen crosses promotion cards every 6 s | `theme.css`, `PromoCard.vue` |
| Card lift | Tappable cards lift 2 px on hover, shrink to 0.985 when pressed | `apps/customer/src/styles.css` |
| Locker door | The highlighted door swings open | `packages/ui/src/LockerFront.vue` |
| Menu | Not animated beyond Ionic's drawer | `docs/DESIGN.md` |

## 10. Tone and vocabulary of the interface

- French, **vouvoiement**, short and concrete sentences; the service does the
  work: « Déposez, on s’occupe du reste. »
- Greeting is plain text: « Bonjour {name} », then « Que voulez-vous faire ? »
- Honest demo labels everywhere (« Démonstration : casiers et disponibilités
  simulés. », « Démo »).
- Key vocabulary (`apps/customer/src/i18n/fr.ts`): **consigne** (temporary
  storage), **casier** (locker), **compartiment**, **créneau**, **dépôt /
  retrait**, **boutique partenaire**, **devis**, **Pack semaine**, **Swap
  Sport**, **tournées à vélo cargo**, **abonnement** (CityPal Plus / Premium).
- Buttons: « Continuer », « Confirmer », « Annuler », « Réessayer »,
  « Commander », « Demander un devis », « Écrire au commerçant »,
  « Déposer maintenant », « Réserver un créneau », « J’en profite »,
  « Ça m’intéresse », « Voir le casier ».
- Menu: Accueil · Services (Trouver un service, Pack semaine, Swap Sport,
  Mes commandes, Messages et devis) · Consigne (Casiers autour de moi,
  Réserver une consigne, Mes consignes, Casiers à trottinettes « Bientôt »)
  · Carte des casiers · Compte (Mon compte, Abonnement).

## 11. Do / don't

**Do** (all from `docs/DESIGN.md`)

- Stay in one family of greens; teal for the digital side; honey only for
  promotions and "to do".
- Frosted glass over the aurora; moderate radii; sentence-case buttons.
- Colour with intent: statuses as small tinted tags, never colour alone for
  values (charts come with legend, tooltip and data table).
- Visible keyboard focus (3 px `--cg-leaf` outline), contrast kept in light
  and dark themes, motion off when reduced motion is requested.
- Credit every photo (author + licence).

**Don't**

- No childish soft pastels, no saturated hero band, no colour blobs, no
  "circus" of colours, no olive green.
- No opaque dark green for the selected menu item (light translucent tint).
- No pill-button rows as section menus ("vibecode"): pills are for filters.
- No emoji in the interface; no black type weights; no Material capitals.
- Never stretch, recolour the mark or put it on a busy photo.
- Product red lines: no e-commerce parcels, no perishable goods or meals
  (`CLAUDE.md`) — never show them in imagery.

## 12. Gaps (not found in the repository)

- No external design references or moodboard.
- No dedicated hero image or illustration set: the hero, background and
  pattern in `images/` were drawn for The Unlimiter from the tokens and the
  mark (`ASSUMPTION:` they are faithful, not owner-approved).
- No screenshots of the app in the repository: screens in
  [`content.json`](content.json) have `"image": null`.
- No separate texture asset; Android launcher icons are Capacitor defaults.
- Final product name still subject to trademark checks.
