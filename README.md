# PackSmart AI

**PackSmart AI** is an intelligent, client-side food packaging material recommendation engine built as a React single-page web application. It helps food scientists, packaging engineers, and supply-chain teams identify suitable packaging materials for food commodities based on physico-chemical properties, storage conditions, logistics stress, and optimization goals.

All commodity datasets, material specifications, and scoring algorithms run directly in the browser with no backend server or external API dependencies.

---

## Overview & Problem Space

Selecting food packaging requires balancing multiple competing constraints at once:

- **Barrier Protection** — Controlling oxygen (`OTR`), moisture vapor (`WVTR`), light, and aroma transmission.
- **Respiration & Gas Exchange** — Allowing fresh produce with active respiration rates to breathe without suffocating, while protecting oxygen-sensitive foods from rancidity or spoilage.
- **Thermal & Mechanical Demands** — Surviving ambient, chilled, or sub-zero frozen storage as well as local, domestic, or ocean-freight export handling.
- **Shelf-Life Targets** — Matching barrier intensity and material thickness to desired distribution timelines.
- **Cost & Sustainability** — Balancing unit economics against recyclability, biodegradability, and carbon footprint.

PackSmart AI automates this evaluation using a weighted multi-parameter scoring engine that filters incompatible candidates and ranks the best-fitting packaging options with actionable specifications.

---

## Key Features

### 1. Guided 4-Step Recommendation Wizard
1. **Product Profile (`Product`)**
   - Choose from **12 food categories** and **110 pre-configured commodities**.
   - Selecting a commodity automatically populates its baseline physico-chemical profile (moisture, fat, pH, water activity, respiration rate, primary degradation factor, and physical form).
   - Select an optimization priority:
     - **Balanced** — Optimal trade-off between barrier performance and cost.
     - **Max Shelf-Life** — Prioritizes moisture and oxygen barrier protection.
     - **Eco-Friendly** — Emphasizes recyclable and biodegradable materials.
     - **Cost Effective** — Prioritizes lower-cost packaging options.

2. **Physico-Chemical Parameters (`Parameters`)**
   - Fine-tune auto-filled commodity defaults using interactive controls:
     - **Moisture Content** (`0–100%`)
     - **Fat Content** (`0–100%`)
     - **Water Activity (`aw`)** (`0–1`)
     - **pH Level** (`0–14`)
     - **Primary Degradation Factor** (`Microbial Spoilage`, `Oxidation / Rancidity`, `Moisture Loss`, `Moisture Gain`, `High Respiration`, `Aroma/Flavor Loss`, `Light Sensitivity`)
     - **Product Form** (`Whole / Solid`, `Granular / Particulate`, `Powder`, `Liquid`, `Semi-Solid / Paste`, `Frozen`)

3. **Storage & Logistics (`Storage`)**
   - Specify operational constraints:
     - **Target Net Weight** (grams)
     - **Desired Shelf-Life** (days)
     - **Storage Temperature Regime** (`Ambient 15–25°C`, `Chilled 0–4°C`, `Frozen ≤ -18°C`)
     - **Transportation Route** (`Local Delivery`, `Domestic Highway`, `Export / Ocean Freight`)

4. **AI Recommendations & Comparison (`Results`)**
   - **Top 3 Material Cards** displaying match percentage, feature and eco badges, recommended film thickness, estimated shelf life (in days), and relative cost profile (`$`–`$$$$$`).
   - **Technical Specifications Comparison Table** comparing all three candidates side-by-side across **11 parameters**: OTR, WVTR, Film Thickness, Sealability, Gas Permeability, Mechanical Strength, Temperature Range, MAP Suitability, Relative Cost, Recyclable, and Biodegradable.

### 2. Material Database Explorer
- A reference table view of all **24 packaging materials** with full chemical/commercial names, material category badges (`Conventional`, `Specialty`, `Laminate`, `Biodegradable`), `OTR` and `WVTR` transmission ranges, and sustainability tags (`Recyclable`, `Bio`).

---

## Recommendation Engine Architecture (`src/engine.js`)

The `PackagingRecommendationEngine` runs a deterministic multi-stage pipeline:

1. **Barrier Requirement Modeling (`calculateBarrierRequirements`)**
   - Computes 1–5 requirement scores for moisture, oxygen, light, and aroma barriers based on sensitivity, fat/moisture levels, water activity (`aw`), respiration rate, and category.
   - Applies a shelf-life multiplier (`1.0x`, `1.15x`, or `1.3x` for longer target durations) and derives flags such as `needsBreathability`, `isPerishable`, `isLowMoisture`, `isHighFat`, and `isAcidic`.

2. **Compatibility Pre-Filtering & Weighted Scoring (`scoreMaterials`)**
   - Eliminates unsuitable materials (e.g., non-liquid-compatible films for liquids, high-oxygen-barrier films for actively respiring produce, or materials unable to withstand frozen storage temperatures).
   - Scores remaining materials across 9 weighted criteria:
     - Moisture Barrier (`20%` default / `25%` shelf-life mode)
     - Oxygen Barrier (`20%` default / `25%` shelf-life mode; inverted for breathable produce)
     - Light Barrier (`10%`)
     - Aroma Barrier (`8%`)
     - Temperature Compatibility (`10%`)
     - Mechanical Strength (`8%`)
     - Sealability (`6%`)
     - Cost (`8%` default / `25%` cost mode / `5%` sustainability mode)
     - Sustainability (`10%` default / `25%` sustainability mode / `5%` cost mode)

3. **Specification Synthesis (`buildRecommendation`)**
   - Computes contextual `OTR` and `WVTR` guidance and scales recommended film thickness based on net weight, transportation stress, and desired shelf life.
   - Generates descriptive tags (e.g., `Biodegradable`, `Recyclable`, `High O₂ Barrier`, `Breathable`, `Freezer Safe`, `Cost Effective`).

4. **Supplementary Analyses**
   - Estimates shelf-life extension using category baselines and material multipliers (`analyzeShelfLife`).
   - Also computes Modified Atmosphere Packaging (`MAP`) gas mixtures (`getMapRecommendation`), detailed sustainability breakdowns (`analyzeSustainability`), top eco-friendly alternatives (`getEcoAlternatives`), and regulatory compliance notes (`getComplianceNotes` covering FDA, EU Regulation EC No 1935/2004, HACCP, export, and labeling). *(Note: the UI currently surfaces the top 3 material cards, shelf-life estimates, and the 11-parameter comparison table.)*

---

## Knowledge Base (`src/data.js`)

- **`MATERIALS_DB` (24 materials across 4 categories):**
  - *Conventional (7):* LDPE, HDPE, PET, PP, BOPP, PVDC (Saran), PA (Nylon)
  - *Specialty (6):* EVOH, Aluminum Foil, Micro-Perforated Film, Breathable Film, Glass, Tinplate / Aluminum Can
  - *Laminate (6):* Metalized PET, Metalized BOPP, Al Foil Laminate, PET/PE Laminate, Wax-Coated Paper, Vacuum Pouch (PA/PE)
  - *Biodegradable (5):* PLA, PBAT, Cellulose Film, Starch-Based Film, Kraft Paper
- **`COMMODITIES_DB` (110 commodities across 12 food categories):**
  - Fruits (`16`), Vegetables (`15`), Grains & Cereals (`9`), Dairy (`9`), Meat & Poultry (`8`), Seafood (`7`), Bakery (`8`), Snacks (`8`), Beverages (`8`), Spices & Herbs (`9`), Oils & Fats (`6`), Confectionery (`7`).
- **Supporting Datasets:**
  - `MAP_DATA` (recommended O₂/CO₂/N₂ ratios), `SHELF_LIFE_BASE`, `MATERIAL_SHELF_MULTIPLIER`, and `SUSTAINABILITY_SCORES`.

---

## Tech Stack

- **Framework:** React 19
- **Build Tooling:** Vite 8 + Oxlint
- **Styling & Theme:** Tailwind CSS v3, CSS custom properties (OKLCH color tokens), `tw-animate-css`, Geist Variable font (`@fontsource-variable/geist`)
- **UI Components & Icons:** shadcn/ui (`base-nova` style built on `@base-ui/react`), ReUI components (including `Stepper` and `Badge`), and `lucide-react`

---

## Project Structure

```text
PackSmart AI/
├── index.html                   # SPA HTML entry point
├── components.json              # shadcn/ui & ReUI registry configuration
├── package.json                 # Project metadata and dependencies
├── tailwind.config.js           # Tailwind theme configuration
├── vite.config.js               # Vite config and @ -> ./src alias
└── src/
    ├── main.jsx                 # React entry point
    ├── App.jsx                  # Header, Wizard (4 steps), and MaterialDatabase view
    ├── engine.js                # Multi-parameter packaging recommendation engine
    ├── data.js                  # Materials, commodities, MAP, shelf-life, and sustainability data
    ├── index.css                # Tailwind directives and theme variables
    ├── lib/
    │   └── utils.js             # Class-merging utility (cn)
    └── components/
        ├── ui/                  # shadcn/ui base primitives
        └── reui/                # ReUI stepper, badge, and data-grid components
```
