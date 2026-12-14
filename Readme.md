# Calculateur des Taxes sur le Bétail

A lightweight, single-page web application that calculates the slaughter taxes (*taxes d'abattage*) owed on livestock, broken down by budget line (*code budgétaire*), for use by municipal revenue services.

The whole application lives in one file, [index.html](index.html). It needs no build step, no server and no installation.

---

## Table of Contents

- [Features](#features)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Calculation Rules](#calculation-rules)
- [Worked Example](#worked-example)
- [Technical Overview](#technical-overview)
- [Budget Code Reference](#budget-code-reference)

---

## Features

- Input for three livestock categories: **Bovins** (cattle), **Ovins** (sheep) and **Caprins** (goats).
- Instant calculation of four tax components and their total.
- Results table that shows each line's heading (*rubrique*), its budget code and its amount.
- Input sanitisation: empty, invalid or negative values count as `0`.
- Responsive layout that works on desktop, tablet and mobile.
- French-language interface (`lang="fr"`).

---

## Getting Started

### Requirements

- A modern web browser (Chrome, Firefox, Edge, Safari).
- An internet connection, used to load the Tailwind CSS framework and the Inter font from their CDNs.

### Running the application

Open `index.html` in a browser:

```bash
xdg-open index.html     # Linux
open index.html         # macOS
start index.html        # Windows
```

You can also serve it locally:

```bash
python3 -m http.server 8000
# then go to http://localhost:8000
```

---

## How to Use

1. Enter the number of head for each category:
   - **Bovins (Bov)**: cattle
   - **Ovins (Ov)**: sheep
   - **Caprins (Cap)**: goats
2. Click **Calculer**.
3. The results table updates with the amount for each budget line and the overall **Total**.

All amounts are shown with two decimal places.

---

## Calculation Rules

### 1. Unit rates

| Category     | Special-tax rate (per head) | Principal-tax rate (per head) |
|--------------|:---------------------------:|:-----------------------------:|
| Bovins (Bov) | 40                          | 40                            |
| Ovins (Ov)   | 7                           | 5                             |
| Caprins (Cap)| 6                           | 5                             |

### 2. Intermediate values

```
Special-tax base  B  = (Bov × 40) + (Ov × 7) + (Cap × 6)
Principal-tax base P = (Bov × 40) + (Ov × 5) + (Cap × 5)
```

### 3. Tax components

| Rubrique                    | Code budgétaire     | Formula   | Description                                          |
|-----------------------------|---------------------|-----------|------------------------------------------------------|
| **Ristourne**               | `10.40.30/31`       | `B × 3%`  | Rebate on revenue collected on behalf of third parties |
| **Taxe Spéciale (TS)**      | `31.00.12.000.533`  | `B × 97%` | Special slaughter tax                                |
| **Taxe Principale**         | `40.10.10/18`       | `P`       | Principal slaughter tax                              |
| **CAS – Surtaxe d'abattage**| `31.01.00000.1`     | `P × 50%` | Slaughter surtax in favour of charity (*bienfaisance*) |

### 4. Total

```
Total = Ristourne + Taxe Spéciale + Taxe Principale + CAS
      = B + 1.5 × P
```

Ristourne and Taxe Spéciale split the special-tax base `B` between them (3% and 97%), so together they always equal `B`.

---

## Worked Example

Input: **1 bovin, 1 ovin, 1 caprin**

| Step               | Calculation             | Result     |
|--------------------|-------------------------|-----------:|
| Special-tax base B | 40 + 7 + 6              | 53.00      |
| Principal base P   | 40 + 5 + 5              | 50.00      |
| Ristourne          | 53 × 0.03               | 1.59       |
| Taxe Spéciale      | 53 × 0.97               | 51.41      |
| Taxe Principale    | 50                      | 50.00      |
| CAS                | 50 × 0.5                | 25.00      |
| **Total**          |                         | **128.00** |

---

## Technical Overview

| Aspect     | Details                                                                 |
|------------|-------------------------------------------------------------------------|
| Structure  | One HTML5 document (`index.html`)                                       |
| Styling    | [Tailwind CSS](https://tailwindcss.com) via the Play CDN, Google Font *Inter* |
| Logic      | Plain JavaScript (ES6), no frameworks or dependencies                   |
| Theme      | Official navy (`#0f2c59`) with an amber accent                          |

### Page structure

- **Header**: application title and icon.
- **Input form** (`#taxForm`): three numeric fields (`#bovInput`, `#ovInput`, `#capInput`) and a submit button.
- **Results table**: one row per tax component (`#valRestourne`, `#valTaxeSpecial`, `#valTaxePrincipale`, `#valCas`) and a footer row for the total (`#valTotale`).

### Script behaviour

1. Once `DOMContentLoaded` fires, the script caches references to the form, the inputs and the output cells.
2. When the form is submitted, the default page reload is blocked with `preventDefault()`.
3. Each input is read with `parseFloat` and clamped with `Math.max(0, … || 0)`, so missing or negative values count as zero.
4. The four components and the total are computed with the rules above.
5. The results are written to the table with `toFixed(2)`.

### Customisation

To change a rate, edit the constants in the `<script>` block at the bottom of `index.html`:

```js
const Tbov = bov * 40;   // bovine rate (special and principal)
const Tov  = ov  * 7;    // ovine special rate
const Tcap = cap * 6;    // caprine special rate
const Pov  = ov  * 5;    // ovine principal rate
const Pcap = cap * 5;    // caprine principal rate
```

---

## Budget Code Reference

Municipal budget nomenclature for reference. The codes the calculator uses are in **bold**.

| Code             | Libellé                                                                                   |
|------------------|-------------------------------------------------------------------------------------------|
| 10203033         | Frais d'enquête de commodo et d'incommodo                                                 |
| 40201016         | Taxe sur le transport public des voyageurs                                                |
| **40101018**     | **Taxe principale d'abattage**                                                            |
| 40101011         | Taxe sur les débits de boissons                                                           |
| 30101014         | Taxe sur les terrains urbains non bâtis                                                   |
| 30102022         | Redevance d'occupation temporaire du domaine public communal pour un usage lié à la construction |
| 10103031         | Droit d'état civil                                                                        |
| **10403031**     | **Ristourne sur les recettes réalisées pour le compte des tiers**                         |
| 40102026         | Produit de location des locaux à usage commercial ou professionnel                        |
| 40102037         | Redevance d'occupation temporaire du domaine public communal pour un usage commercial     |
| 40203033         | Droit de stationnement sur les véhicules affectés à un transport public de voyageurs      |
| 40102038         | Redevance d'occupation temporaire du domaine public communal par des biens meubles et immeubles |
| 30101015         | Taxe sur les opérations de construction                                                   |
| 10101011         | Taxe de légalisation des signatures et de certification des documents                     |
| 40102031         | Produit de location d'autres biens                                                        |
| 20103031         | Remboursement des frais de transport effectués par l'ambulance communale                  |
| 40102023         | Droits de stationnement et d'entrée aux souks hebdomadaires                               |
| **3101000001**   | **Surtaxe d'abattage en faveur de bienfaisance (CAS)**                                    |
| **310012000533** | **Taxe d'abattage – Taxe Spéciale (TS)**                                                  |
