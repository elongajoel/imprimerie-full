---
name: "Imprimerie ┬À Finances"
description: "Syst├¿me de design ├®ditorial d'imprimerie pour le poste de caisse comptoir ├á Goma (RD Congo) ÔÇö papier chaud, encre noire, accent or et typographie Geist."
---

## Overview

**Imprimerie ┬À Finances** est une interface de caisse et de gestion quotidienne con├ºue exclusivement pour les employ├®s au comptoir d'une imprimerie ├á Goma (RD Congo). L'esth├®tique s'inspire de l'univers ├®ditorial et typographique de l'imprimerie traditionnelle : un papier chaud mat en arri├¿re-plan, des cartes blanches nettes bord├®es d'un filet fin, une encre noire franche pour les actions dominantes et la hi├®rarchie, et une touche d'or discret pour les rep├¿res pr├®cieux.

L'interface est **calme, directe et imm├®diatement lisible**, pens├®e pour ├¬tre utilisable d├¿s la premi├¿re ouverture sans formation, aussi bien sur mobile (390├ù844) au comptoir que sur ├®cran desktop (880px centr├® dans 1440├ù900). Aucun mode sombre, aucun d├®grad├®, aucune surcharge d├®corative : chaque ├®cran privil├®gie l'espace blanc, les montants en monospace gras et une action primaire unique.

## Colors

La palette repose sur un contraste ├®lev├® entre le papier chaud (`#f4f4f1`), les surfaces de cartes (`#ffffff`) et l'encre noire (`#0e0e0c`). L'or (`#b8820d`) sert d'accent ├®ditorial mesur├® (rep├¿res, mise en avant discr├¿te, ├®tat hors-ligne ou avance), tandis que le vert (`#1d7a4a`) et le rouge (`#b33a2b`) sont strictement r├®serv├®s aux ├®tats s├®mantiques (en ligne, ├®cart nul, succ├¿s ; hors ligne critique, ├®cart, erreur).

- **Primary:** `#0e0e0c` (encre noire) pour les boutons primaires, la tuile dominante ┬½ Encaisser ┬╗ et les ├®l├®ments actifs, avec texte `#f4f4f1` (papier chaud).
- **Surfaces:** Fond papier `#f4f4f1` et cartes blanches `#ffffff`, s├®par├®es par des bordures fines `#e1e1db` sans ombres lourdes.
- **Accent (Or):** `#b8820d` utilis├® avec parcimonie pour les rep├¿res typographiques et ├®tats d'attention.
- **S├®mantique:** Succ├¿s `#1d7a4a`, erreur `#b33a2b`, focus clavier `#3360ff`.

```yaml
colors:
  primary: "#0e0e0c"
  on-primary: "#f4f4f1"
  surface: "#f4f4f1"
  on-surface: "#0e0e0c"
  surface-card: "#ffffff"
  on-surface-card: "#0e0e0c"
  surface-subtle: "#ebebe6"
  on-surface-subtle: "#0e0e0c"
  on-surface-variant: "#6b6b63"
  outline: "#e1e1db"
  outline-strong: "#c8c7be"
  accent: "#b8820d"
  on-accent: "#0e0e0c"
  accent-container: "#ffeed9"
  on-accent-container: "#432c00"
  success: "#1d7a4a"
  on-success: "#ffffff"
  success-container: "#e6f5ed"
  on-success-container: "#00391e"
  error: "#b33a2b"
  on-error: "#ffffff"
  error-container: "#ffedea"
  on-error-container: "#8a1c11"
  focus: "#3360ff"
```

## Typography

Deux familles Google Fonts suffisent pour toute l'application : **Geist** pour l'ensemble des titres, libell├®s et textes courants, et **Geist Mono** pour les montants financiers, les r├®f├®rences de prestations (`IMP-2408`), les num├®ros de t├®l├®phone et les petits labels en capitales espac├®es. Tous les montants et chiffres utilisent `tabular-nums` et des montants entiers ou format├®s ├á la virgule fran├ºaise (`45,00 USD`, `12 500 CDF`).

```yaml
typography:
  display-lg:
    fontFamily: "Geist"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Geist"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Geist"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Geist"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Geist"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-md:
    fontFamily: "Geist"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Geist"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Geist"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-lg:
    fontFamily: "Geist Mono"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  mono-md:
    fontFamily: "Geist Mono"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Geist Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-eyebrow:
    fontFamily: "Geist Mono"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.8px
```

## Layout & Spacing

L'application fonctionne sans barre lat├®rale ni onglets, autour d'un seul espace de travail ├®pur├® :

- **Mobile (390├ù844):** Pile verticale pleine largeur avec marges de `16px` (`page-margin-mobile`), goutti├¿res de `12px` ├á `16px`, et barre d'action primaire ancr├®e en bas dans les panneaux de saisie. Zones tactiles d'au moins `44px` de haut.
- **Desktop (1440├ù900):** Contenu centr├® dans une colonne de `880px` maximum (`max-w-[880px]`), marges de `32px`, et grille `2├ù2` pour les 4 tuiles d'action principales. Les panneaux secondaires (Encaisser, Prestation, D├®pense, Client, Cl├┤ture, File d'attente) s'ouvrent en modale centr├®e sur fond assombri discret.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
```

## Elevation & Depth

Hi├®rarchie de surface plate et tactile, fid├¿le au papier imprim├® : aucune ombre port├®e lourde. Les cartes blanches (`#ffffff`) reposent sur le papier chaud (`#f4f4f1`) avec une bordure fine de `1px` (`#e1e1db`) et une ombre tr├¿s discr├¿te (`0 1px 2px rgba(14, 14, 12, 0.04)`). Les modales desktop utilisent une bordure `1px` et une ombre douce (`0 12px 32px rgba(14, 14, 12, 0.12)`).

## Shapes

Coins arrondis nets et coh├®rents entre `12px` et `16px` pour les cartes, tuiles et modales, `10px` pour les champs et boutons standards, et `9999px` uniquement pour les pastilles d'├®tat (`En ligne`, `Hors ligne`) et les points du code PIN.

```yaml
rounded:
  sm: 8px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions courtes et franches (`120ms` ├á `180ms`), ├®voquant la pr├®cision m├®canique d'une presse. Seules l'opacit├®, la couleur de fond/bordure et de l├®g├¿res translations (`transform`) sont anim├®es. Respect strict de `prefers-reduced-motion`.

```yaml
motion:
  press:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  panel-enter:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Langue & ton:** Fran├ºais (RD Congo), direct, poli et concret. Pas de jargon comptable complexe ni de formules marketing.
- **Horodatage:** Fuseau `Africa/Lubumbashi` (Goma, UTC+2), format fran├ºais (┬½ samedi 19 d├®cembre ┬╗, ┬½ il y a 4 min ┬╗, ┬½ 14:20 ┬╗).
- **Montants:** Devises `USD` et `CDF` en caract├¿res monospace gras, virgule d├®cimale ou entiers selon l'usage local (`45,00 USD`, `57,50 USD`, `12 500 CDF`).
- **Boutons:** Verbes d'action pr├®cis (┬½ Enregistrer le paiement ┬╗, ┬½ Cr├®er la prestation ┬╗, ┬½ Enregistrer la d├®pense ┬╗, ┬½ Ajouter le client ┬╗, ┬½ Cl├┤turer la caisse ┬╗), un seul bouton primaire noir par ├®cran.
- **Contraintes strictes:** Pas de barre lat├®rale, pas d'onglets, pas d'├®crans admin/rapports/approbations/avances, pas de mode sombre, pas de d├®grad├®s, pas d'exc├¿s de badges.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** ÔåÆ `@components/button.html` ÔÇö `button-primary`, `button-icon`, `button-with-icon`
- **Card** ÔåÆ `@components/card.html` ÔÇö `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** ÔåÆ `@components/input-field.html` ÔÇö `input-field-text`, `input-field-icon`
- **Modal** ÔåÆ `@components/modal.html` ÔÇö `modal-standard`, `modal-alert`, `modal-drawer`
- **Searchbar** ÔåÆ `@components/searchbar.html` ÔÇö `searchbar-standard`, `searchbar-with-suggestions`
