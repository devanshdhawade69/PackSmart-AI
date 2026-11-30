# PackSmart AI — Complete Project Context

## 1. Project Overview

**PackSmart AI** is an intelligent food packaging material recommendation engine built as a single-page web application. It helps food scientists, packaging engineers, and supply-chain professionals select the optimal packaging material for any given food commodity based on its physico-chemical properties, storage conditions, logistics requirements, and sustainability preferences.

The tool operates entirely **client-side** — there is no backend server or external API. All data, scoring logic, and recommendation algorithms run in the browser using JavaScript, making it fully offline-capable once loaded.

---

## 2. Problem Statement (Practical Context)

### Why does this exist?

Choosing the right packaging material for food products is a complex, multi-variable decision. A packaging engineer must simultaneously consider:

- **Barrier properties** — How well does the material block oxygen, moisture, light, and aroma transfer?
- **Temperature tolerance** — Will it survive frozen storage or high-temperature retorting?
- **Mechanical strength** — Can it withstand transportation stress from export shipping?
- **Shelf-life impact** — How many extra days does a given material add vs. no packaging?
- **Cost** — Is the material economically viable for the product's price point?
- **Sustainability** — Is it recyclable, biodegradable, or compostable?
- **Regulatory compliance** — Does it meet FDA/EU food contact regulations?
- **Modified Atmosphere Packaging (MAP)** — Does the product need a specific gas atmosphere (O2/CO2/N2)?

PackSmart AI automates this entire decision-making process by running a **multi-parameter weighted scoring algorithm** that evaluates every material in its database against the user's specific inputs and returns ranked recommendations with full technical specifications.

### Real-World Use Cases

| User | Scenario |
|------|----------|
| Food startup founder | Needs to pick packaging for a new line of dried fruit snacks |
| Packaging engineer at a dairy company | Evaluating eco-friendly alternatives for cheese packaging |
| Export logistics manager | Selecting export-grade packaging for fresh seafood shipments |
| R&D food scientist | Comparing barrier properties across candidate materials |
| University student | Learning about food packaging science with an interactive tool |

---

## 3. Technical Architecture

### 3.1 Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Framework** | React | 19.2.x |
| **Build Tool** | Vite | 8.3.x |
| **Styling** | Tailwind CSS | 3.4.x |
| **UI Components** | shadcn/ui (base-nova style) + ReUI | 4.21.x |
| **Icons** | Lucide React | 1.48.x |
| **Font** | Geist Variable (via @fontsource) | - |
| **Linter** | oxlint | 1.81.x |
| **CSS Utilities** | class-variance-authority (cva) | 0.7.x |
| **Class Merge** | cn (wrapper around clsx + twMerge) | 0.4.x |
| **Animations** | tw-animate-css | 1.4.x |
### 3.2 Project Structure

```
PackSmart AI/
+-- index.html                    # HTML entry point (SPA shell)
+-- vite.config.js                # Vite config with @ alias -> ./src
+-- tailwind.config.js            # Tailwind v3 config with CSS variable theming
+-- postcss.config.js             # PostCSS (autoprefixer + tailwindcss)
+-- components.json               # shadcn/ui component registry config
+-- package.json                  # Dependencies and scripts
|
+-- src/
|   +-- main.jsx                  # React 19 entry point (StrictMode + createRoot)
|   +-- App.jsx                   # Main application (all views in one file)
|   +-- App.css                   # Legacy CSS from Vite scaffold (unused by app)
|   +-- index.css                 # Global styles, Tailwind directives, CSS variables
|   +-- engine.js                 # Core recommendation algorithm
|   +-- data.js                   # Complete food and material database
|   |
|   +-- components/
|   |   +-- ui/                   # shadcn/ui primitives (15 files)
|   |   |   +-- button.jsx, card.jsx, input.jsx, label.jsx
|   |   |   +-- select.jsx, slider.jsx, radio-group.jsx
|   |   |   +-- tabs.jsx, table.jsx, checkbox.jsx
|   |   |   +-- popover.jsx, dropdown-menu.jsx, separator.jsx
|   |   |   +-- skeleton.jsx, spinner.jsx
|   |   |
|   |   +-- reui/                 # ReUI extended components
|   |   |   +-- badge.jsx         # Badge with variants
|   |   |   +-- stepper.jsx       # Multi-step wizard navigation
|   |   |   +-- data-grid/        # Data grid (not currently used in app)
|   |   |
|   |   +-- examples/             # Component examples (not used in app)
|   |
|   +-- lib/
|       +-- utils.js              # Re-exports cn from the cn package
|
+-- dist/                         # Production build output
```

### 3.3 Key Design Decisions

1. **Single-file component architecture** — All 7 view-level components (App, Wizard, Step1Product, Step2Params, Step3Storage, Step4Results, MaterialDatabase) live in App.jsx. This keeps the project compact for a focused tool.

2. **No routing** — Instead of react-router, a simple activeTab state toggles between the Wizard view and the Database view using a tab bar in the header.

3. **No backend** — The entire application is client-only. All data and algorithms are bundled into the JavaScript payload. This is deliberate: the tool does not need user accounts, persistence, or external data fetches.

4. **Separation of concerns** — Despite being small, the project cleanly separates:
   - **Presentation** -> App.jsx (React components)
   - **Business logic** -> engine.js (recommendation algorithm)
   - **Data** -> data.js (materials database, commodity database, constants)

---

## 4. Data Layer — data.js (721 lines, ~42KB)

The data layer is the knowledge backbone of the application. It contains **5 major exports**:

### 4.1 MATERIALS_DB — Packaging Materials Database

An array of **23 packaging materials**, each with the following properties:

| Property | Type | Description |
|----------|------|-------------|
| id | string | Unique identifier (e.g., ldpe, met-pet, pla) |
| name | string | Short display name (e.g., LDPE, Metalized PET) |
| fullName | string | Full chemical/commercial name |
| category | string | One of: conventional, specialty, laminate, biodegradable |
| otr | object | Oxygen Transmission Rate range {min, max, unit} — cc/m2/day |
| wvtr | object | Water Vapor Transmission Rate range {min, max, unit} — g/m2/day |
| thickness | object | Recommended thickness range {min, max, unit} — microns |
| tempRange | object | Operating temperature {min, max} — degrees C |
| sealability | string | Quality of heat-seal (Excellent/Good/Moderate/Requires...) |
| clarity | string | Visual transparency (Excellent/Good/Translucent/Opaque) |
| mechanicalStrength | string | Physical durability (Excellent/Good/Moderate/Low/Brittle) |
| gasPermeability | string | Overall gas transmission description |
| costIndex | number | Relative cost (1.0 = cheapest LDPE baseline, 5.0 = most expensive EVOH) |
| sustainability | object | {recyclable, biodegradable, recycleCode, carbonFootprint} |
| bestFor | array | List of ideal use-case commodities |
| barrierRating | object | Normalized 0-5 scores for {moisture, oxygen, light, aroma} barriers |
| uses | string | Practical applications description |

**Materials covered:**

| Category | Materials |
|----------|-----------|
| **Conventional** | LDPE, HDPE, PET, PP, BOPP, PVDC (Saran), PA (Nylon) |
| **Specialty** | EVOH, Aluminum Foil, Micro-Perforated Film, Breathable Film, Glass, Tinplate/Al Can |
| **Laminate** | Metalized PET, Metalized BOPP, Al Foil Laminate, PET/PE Laminate, Wax-Coated Paper, Vacuum Pouch (PA/PE) |
| **Biodegradable** | PLA, PBAT, Cellulose Film, Starch-Based Film, Kraft Paper |

### 4.2 COMMODITIES_DB — Food Commodities Database

A categorized dictionary with **12 food categories** containing **~120 individual commodities**. Each commodity has:

| Property | Type | Description |
|----------|------|-------------|
| name | string | Display name (e.g., Apple, Chicken Fresh) |
| moisture | number | Moisture content (%) |
| fat | number | Fat content (%) |
| ph | number | pH level |
| aw | number | Water activity (0-1 scale) |
| respiration | number | Respiration rate (mg CO2/kg/hr at 20C; 0 for non-respiring) |
| sensitivity | string | Primary degradation factor |
| form | string | Physical form: whole, granular, powder, liquid, semi-solid, frozen |
| climacteric | boolean | (fruits only) Whether the fruit continues ripening after harvest |

**Categories:** Fruits (16), Vegetables (15), Grains and Cereals (9), Dairy (9), Meat and Poultry (8), Seafood (7), Bakery (8), Snacks (8), Beverages (8), Spices and Herbs (9), Oils and Fats (6), Confectionery (7)

**Sensitivity types:** microbial, oxidation, moisture-loss, moisture-gain, respiration, aroma-loss, light, texture

### 4.3 MAP_DATA — Modified Atmosphere Packaging Gas Compositions

Recommended gas ratios (O2, CO2, N2) for categories that benefit from MAP:
- **Fruits** — split into climacteric vs. non-climacteric recommendations
- **Vegetables** — split into high-respiration vs. low-respiration
- **Meat, Seafood, Bakery, Dairy (cheese)** — each with specific atmospheres

### 4.4 SHELF_LIFE_BASE — Baseline Shelf-Life Data

Days of shelf life per category across storage regimes (ambient, chilled, frozen, controlled). Example: Fresh fruit at ambient = 5 days, chilled = 14 days, frozen = 180 days.

### 4.5 MATERIAL_SHELF_MULTIPLIER

A multiplier per material showing how much it extends base shelf life. Ranges from 1.0x (Starch Film, Kraft Paper) to 10.0x (Tinplate/Aluminum Can).

### 4.6 SUSTAINABILITY_SCORES

Per-material sustainability breakdown on a 0-100 scale across 4 dimensions:
- **Recyclability** — How widely recyclable the material is
- **Biodegradability** — Whether it breaks down naturally
- **Carbon Footprint** — Manufacturing environmental impact (inverted: higher = worse)
- **Overall** — Weighted composite score
---

## 5. Recommendation Engine — engine.js (385 lines, ~18KB)

The engine is implemented as a JavaScript class PackagingRecommendationEngine with a singleton export engine. It contains no external dependencies.

### 5.1 Algorithm Overview

```
User Input -> Barrier Requirements -> Material Scoring -> Top 3 Selection -> Full Recommendation Build
```

### 5.2 Step-by-Step Engine Pipeline

#### Step 1: calculateBarrierRequirements(input)

Translates user inputs into **barrier need scores** (1-5 scale):

| Barrier | Logic |
|---------|-------|
| **Moisture barrier** | Driven by sensitivity (moisture-gain=5, moisture-loss=4), moisture content, and shelf-life factor |
| **Oxygen barrier** | Driven by sensitivity (oxidation=5), fat content, aw, respiration rate. High-respiration items get LOW oxygen barrier (they need breathability) |
| **Light barrier** | Driven by sensitivity (light=5), fat+oxidation=4, aroma-loss=3 |
| **Aroma barrier** | Driven by sensitivity (aroma-loss=5), spices/beverages category=4 |
| **Temp resistance** | Mapped from storageType (frozen/chilled/ambient) |
| **Mechanical need** | Set to high for export transport, liquids, or heavy products (>1kg) |

Also calculates derived boolean flags: needsBreathability, isPerishable, isLowMoisture, isHighFat, isAcidic.

A **shelf-life factor** (1.0x / 1.15x / 1.3x) amplifies barrier requirements when the user targets longer shelf life (>30 or >90 days).

#### Step 2: scoreMaterials(reqs, input)

Weighted multi-criteria scoring of all 23 materials against the barrier requirements.

**Default weight distribution:**

| Criterion | Weight |
|-----------|--------|
| Moisture Barrier | 20% |
| Oxygen Barrier | 20% |
| Light Barrier | 10% |
| Aroma Barrier | 8% |
| Temperature Compatibility | 10% |
| Mechanical Strength | 8% |
| Sealability | 6% |
| Cost | 8% |
| Sustainability | 10% |

**Weight adjustment by priority:**

| Priority | Adjustments |
|----------|-------------|
| cost | Cost weight=25%, Sustainability=5% |
| sustainability | Sustainability weight=25%, Cost=5% |
| shelf-life | Moisture barrier=25%, Oxygen barrier=25% |
| balanced | Default weights |

**Pre-filtering:** Before scoring, materials are eliminated if:
- Product is liquid and material cannot hold liquids
- Product has high respiration and material has too-high oxygen barrier (would suffocate produce)
- Storage is frozen and material cannot survive sub-zero temps

**Match scoring function** (matchScore):
- Perfect match (diff = 0) = 1.0
- Off by 1 = 0.8
- Off by 2 = 0.5
- Off by 3 = 0.2
- Off by 4+ = 0.05

**Special handling for breathable products:** Instead of maximizing oxygen barrier, the algorithm inverts the score — materials with LOW oxygen barrier score HIGHER, since produce needs gas exchange.

#### Step 3: buildRecommendation(scoredItem, input, rank)

For each of the top 3 materials, generates a full recommendation object including:
- **OTR specification** — With contextual notes (e.g., High OTR needed for active respiration)
- **WVTR specification** — With moisture-sensitivity-specific notes
- **Thickness recommendation** — Base midpoint adjusted for weight (+15% for >500g, +30% for >1kg), transport (+10% domestic, +20% export), and shelf-life duration
- **Tags** — Auto-generated badges (Biodegradable, Recyclable, Excellent Seal, High O2 Barrier, Freezer Safe, etc.)

#### Step 4: Supplementary Analyses

| Analysis | Method | Output |
|----------|--------|--------|
| **Shelf Life** | analyzeShelfLife() | Base days x material multiplier = estimated days |
| **MAP Recommendation** | getMapRecommendation() | Optimal O2/CO2/N2 gas mix based on category and respiration |
| **Sustainability** | analyzeSustainability() | Per-material recyclability, biodegradability, carbon footprint |
| **Eco Alternatives** | getEcoAlternatives() | Top 2 eco-friendly materials even if not in top 3 overall |
| **Compliance Notes** | getComplianceNotes() | FDA, EU (EC No 1935/2004), HACCP, export, labeling guidance |
| **Specs Table** | buildSpecsTable() | Side-by-side table of all 3 materials across 11 parameters |

### 5.3 Final Output Structure

The engine.recommend() call returns an object with:
- commodity and category identifiers
- barrierRequirements (computed barrier need scores)
- recommendations (array of 3 ranked materials with full specs)
- shelfLifeAnalysis (unpackaged, standard, and per-material estimates)
- mapRecommendation (gas composition if applicable)
- sustainabilityAnalysis (per-material eco scores)
- ecoAlternatives (top 2 eco-friendly options)
- specsTable (headers + rows for comparison table)
- complianceNotes (FDA/EU/HACCP/export/labeling)
---

## 6. User Interface — App.jsx (553 lines, ~28KB)

### 6.1 Application Layout

The app has two top-level views, toggled via a tab bar in the header:
- **Wizard** — 4-step guided form that collects inputs and generates recommendations
- **Database** — Read-only reference table of all 23 packaging materials

### 6.2 Wizard View — 4-Step Stepper

The wizard uses a Stepper component from ReUI to guide users through 4 sequential steps:

#### Step 1: Product Profile (Step1Product)
- **Category selector** — Dropdown with 12 food categories
- **Commodity selector** — Dropdown populated based on selected category
- **Auto-fill behavior** — When a commodity is selected, its physico-chemical properties (moisture, fat, pH, aw, respiration, sensitivity, form) are automatically populated into the form state
- **Optimization Priority** — Radio card group with 4 options: Balanced (default), Max Shelf-Life, Eco-Friendly, Cost Effective

#### Step 2: Physico-Chemical Parameters (Step2Params)
- **4 sliders** — Moisture Content (%), Fat Content (%), Water Activity (aw), pH Level
- **2 dropdowns** — Primary Degradation Factor, Product Form
- Values are pre-filled from the commodity selection but can be manually overridden
- Each slider displays its current value in a highlighted badge

#### Step 3: Storage and Logistics (Step3Storage)
- **Net Weight** — Target package weight in grams
- **Desired Shelf-Life** — Target shelf life in days
- **Storage Temperature Regime** — Ambient / Chilled / Frozen
- **Transportation Route** — Local / Domestic / Export

#### Step 4: Results (Step4Results)
Displays after a 1.5-second simulated calculation delay with animated loader.

**Results include:**
1. **Top 3 Material Cards** — Each showing material name, match percentage with progress bar, feature tags, quick specs (thickness, estimated shelf life, cost profile). The number 1 result gets a TOP MATCH badge and indigo ring highlight.

2. **Technical Specifications Comparison Table** — Side-by-side comparison across 11 parameters: OTR, WVTR, Film Thickness, Sealability, Gas Permeability, Mechanical Strength, Temperature Range, MAP Suitability, Relative Cost, Recyclable, Biodegradable.

### 6.3 Database View (MaterialDatabase)
A read-only reference table displaying all 23 materials with: Name (short + full), Category badge, OTR range, WVTR range, Eco profile badges (Recyclable, Biodegradable, or dash).

### 6.4 Component Hierarchy

```
App
+-- Header (inline) — Logo + Title + Tabs (Wizard / Database)
+-- Wizard
|   +-- Stepper (4 steps with StepperNav indicators)
|   +-- StepperPanel
|       +-- Step1Product (Card + Select x2 + RadioGroup)
|       +-- Step2Params (Card + SliderControl x4 + Select x2)
|       +-- Step3Storage (Card + Input x2 + Select x2)
|       +-- Step4Results (Header + Card x3 + Specs Table Card)
|   +-- Navigation (Back / Continue buttons)
+-- MaterialDatabase
    +-- Card (Table of all materials)
```

---

## 7. Styling and Design System

### 7.1 Visual Theme
- **Color palette** — Dark mode with slate-950 background, indigo-500 primary accent, emerald for eco/success, amber for warnings
- **Glassmorphism** — Cards use backdrop-blur-sm and translucent backgrounds (bg-slate-900/60)
- **Gradients** — Header features a subtle tri-color gradient overlay (indigo to purple to emerald)
- **Typography** — Geist Variable font family (by Vercel)
- **Micro-interactions** — Result cards scale on hover, calculation spinner with pulsing glow, step indicators transition colors

### 7.2 CSS Architecture
- index.css — Tailwind directives, CSS custom property theme tokens (oklch color system), light/dark theme variables
- Component classes are applied inline via Tailwind utility classes
- cn() utility merges class names intelligently (handles Tailwind conflicts)

---

## 8. State Management

The app uses React's useState hook exclusively — no external state management library.

### State Flow

```
App
+-- activeTab: wizard or database

Wizard
+-- step: 1-4
+-- isCalculating: boolean
+-- results: null or RecommendationOutput
+-- formData: {
      category, commodity, productForm, priority,
      moisture, fat, ph, aw, respiration, sensitivity,
      weight, storageType, storageTemp, relativeHumidity,
      desiredShelfLife, transportCondition,
      preferences: { eco, regulatory }
    }
```

formData is passed down to step components via props. Each step component receives a data prop (current form state) and an update callback that merges new values into the parent state.

---

## 9. How to Run

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint
npm run lint
```

The dev server runs on http://localhost:5173 by default (Vite).

---

## 10. Limitations and Future Scope

### Current Limitations
- **No persistence** — User selections and results are lost on page refresh
- **No PDF/report export** — Results can only be viewed in-browser
- **Static data** — Material and commodity databases are hardcoded; no admin panel to update them
- **No user authentication** — No saved sessions or user profiles
- **Client-side only** — Not suitable for massive datasets or computationally intensive AI models
- **Some engine outputs unused** — The engine generates mapRecommendation, sustainabilityAnalysis, ecoAlternatives, and complianceNotes but the UI does not currently display all of them
- **No responsive mobile optimization** — The layout uses md: breakpoints but is primarily designed for desktop

### Potential Future Enhancements
- Display MAP gas recommendations, eco-alternatives, and compliance notes in the results view
- Add PDF report generation
- Integrate a real ML model for material scoring (instead of weighted heuristics)
- Add a comparison mode to compare two commodities side-by-side
- Add localStorage persistence for recent analyses
- Build an admin interface to add/edit materials and commodities
- Add cost estimation with regional pricing data

---

## 11. Glossary of Key Terms

| Term | Definition |
|------|-----------|
| **OTR** | Oxygen Transmission Rate — the amount of oxygen that passes through a packaging material per unit area per day (cc/m2/day) |
| **WVTR** | Water Vapor Transmission Rate — the amount of water vapor that passes through packaging per unit area per day (g/m2/day) |
| **aw (Water Activity)** | A measure of free water available for microbial growth (0-1 scale; above 0.90 = high risk) |
| **MAP** | Modified Atmosphere Packaging — replacing air inside a package with a tailored gas mix (O2/CO2/N2) to extend shelf life |
| **Barrier Rating** | A normalized 0-5 score indicating how well a material blocks a specific transmission (moisture, oxygen, light, aroma) |
| **Climacteric** | Fruits that continue ripening after harvest (e.g., banana, mango) vs. non-climacteric (e.g., strawberry, grape) |
| **Respiration Rate** | The rate at which fresh produce consumes O2 and releases CO2 (mg CO2/kg/hr) — higher = faster degradation |
| **PVDC** | Polyvinylidene Chloride (Saran) — highest barrier conventional plastic |
| **EVOH** | Ethylene Vinyl Alcohol — ultra-high oxygen barrier material used as a layer in multilayer structures |
| **PLA** | Polylactic Acid — a biodegradable, plant-derived bioplastic |
| **PBAT** | Polybutylene Adipate Terephthalate — a biodegradable copolyester |
| **BOPP** | Biaxially Oriented Polypropylene — stretched PP film with improved clarity and barrier |
| **Retort** | High-temperature sterilization process (121 degrees C) requiring heat-resistant packaging |
| **HACCP** | Hazard Analysis and Critical Control Points — a food safety management system |