# Grow Tools

### Practical Calculators for Indoor Gardening & Plant Lighting

**Grow Tools** is a collection of practical, browser-based calculators designed to make technical calculations for indoor gardening, plant lighting and grow room equipment easier.

The project is developed by **DIY-Marius** and brings together tools from:

- [Cannabis-Beleuchtung.de](https://cannabis-beleuchtung.de)
- [Growbox-selber-bauen.de](https://growbox-selber-bauen.de)

Our goal is to provide useful, accessible and easy-to-use calculators for growers, indoor gardeners and anyone interested in plant lighting technology.

## Available Tools

### Lighting Calculators

| Tool | Description | Status |
|---|---|---|
| DLI Calculator | Calculate DLI, PPFD and lighting duration | Available |
| Lux to PPFD Calculator | Convert illuminance in lux to PPFD using spectrum-specific conversion factors | Available |
| PPFD Calculator | Calculate DLI, lighting duration, estimated PPFD and required light power | Available |
| PPF & Coverage Area Calculator | Estimate the required PPF or illuminated area based on target PPFD and utilization factor | Available |
| Light Cycle & Switch Timing Planner | Estimate flowering stretch and determine when to switch to a 12/12 light cycle | Available |
| Watt per Square Meter Calculator | Calculate lighting power density | Planned |

### Ventilation Calculators

| Tool | Description | Status |
|---|---|---|
| Exhaust Air Calculator | Calculate the required ventilation capacity for grow rooms | Available |

### Energy & Other Calculators

| Tool | Description | Status |
|---|---|---|
| Electricity Cost Calculator | Calculate energy consumption and electricity costs | Planned |

---

## DLI Calculator

The **DLI Calculator** provides three calculation modes for working with Daily Light Integral (DLI), PPFD and lighting duration.

**[Open the English DLI Calculator](https://diy-marius.github.io/grow-tools/lighting/dli-calculator/)**

**[Visit the original German DLI Calculator at Cannabis-Beleuchtung.de](https://www.cannabis-beleuchtung.de/rechner/dli)**

It provides three calculation modes:

1. Calculate DLI from PPFD and lighting duration.
2. Calculate PPFD from DLI and lighting duration.
3. Calculate lighting duration from DLI and PPFD.

### Calculation Formulas

**Daily Light Integral (DLI)**

DLI describes the total amount of photosynthetically active light received by a surface over a 24-hour period.

Formula:

`DLI = PPFD × Lighting Hours × 0.0036`

**Calculate PPFD**

`PPFD = DLI / (Lighting Hours × 0.0036)`

**Calculate Lighting Duration**

`Lighting Hours = DLI / (PPFD × 0.0036)`

### Units

- DLI: mol/m²/day
- PPFD: µmol/m²/s
- Lighting Duration: hours

### Technical Features

- Pure HTML, CSS and JavaScript
- No external libraries or dependencies
- Responsive design for desktop and mobile
- Input validation and error handling
- Accessible form controls and result messages
- English interface
- Runs directly in a modern web browser

---

## Lux to PPFD Calculator

The **Lux to PPFD Calculator** converts illuminance measured in lux into photosynthetic photon flux density (PPFD).

**[Open the English Lux to PPFD Calculator](https://diy-marius.github.io/grow-tools/lighting/lux-to-ppfd-calculator/)**

**[Visit the original German Lux to PPFD Calculator at Cannabis-Beleuchtung.de](https://www.cannabis-beleuchtung.de/rechner/lux-in-ppfd)**

The calculator provides approximate conversion factors for different light sources and spectra.

### Calculation Formula

`PPFD = Lux × K`

Where:

- **Lux** is the measured illuminance.
- **K** is the conversion factor for the selected light source or spectrum.
- **PPFD** is expressed in µmol/m²/s.

### Supported Light Sources

The calculator includes approximate conversion factors for:

- Sunlight and full-spectrum LEDs
- Warm, neutral and cool white LEDs
- Red-dominant and blue-dominant LEDs
- Blurple LEDs
- HPS / DE-HPS
- CMH / LEC
- Metal halide
- Fluorescent / CFL
- Mixed spectra

Users can also enter a custom conversion factor.

### Important Notes

Lux and PPFD measure different properties of light. The conversion factor depends on the actual light spectrum, which means that no universal lux-to-PPFD conversion factor exists.

For more precise results, a calibrated PAR / quantum sensor is recommended.

---

## PPF & Coverage Area Calculator

The **PPF & Coverage Area Calculator** estimates the illuminated area a grow light can cover at a selected target PPFD, or calculates the PPF required for a given area.

**[Open the English PPF & Coverage Area Calculator](https://diy-marius.github.io/grow-tools/lighting/ppf-coverage-calculator/)**

**[Visit the original German guide at Cannabis-Beleuchtung.de](https://www.cannabis-beleuchtung.de/grow-led)**

The calculator uses the following inputs:

- Light output in PPF (µmol/s)
- Target PPFD (µmol/m²/s)
- Utilization factor (CU)

### Calculation Formulas

**Calculate illuminated area**

`Area = PPF × CU / Target PPFD`

**Calculate required PPF**

`PPF = Area × Target PPFD / CU`

The utilization factor (CU) estimates how much of the fixture's total photon output reaches the intended growing area.

### Indicative PPFD Targets

The calculator provides reference ranges for different growth phases:

- Seedling: 100–300 µmol/m²/s
- Vegetative growth: 300–600 µmol/m²/s
- Flowering without additional CO₂: 600–900 µmol/m²/s
- Flowering with additional CO₂: 900–1200 µmol/m²/s

These values are indicative targets. Actual requirements depend on factors such as lighting duration, plant development, temperature and CO₂ availability.

### Important Notes

The utilization factor is an estimate, not a measured value. Actual light distribution depends on fixture design, mounting height, optics and growing area geometry.

The calculated coverage area does not guarantee uniform PPFD across the entire canopy. A PPFD measurement map is recommended to evaluate light distribution.

---

## PPFD Calculator

The **PPFD Calculator** combines DLI calculations with estimates of light output and required grow light power.

**[Open the English PPFD Calculator](https://diy-marius.github.io/grow-tools/lighting/ppfd-calculator/)**

**[Visit the original German PPFD, PPF & PAR guide and calculator at Cannabis-Beleuchtung.de](https://www.cannabis-beleuchtung.de/par-ppfd)**

The calculator provides three main calculation modes with four calculation functions:

1. Calculate DLI from PPFD and lighting duration.
2. Calculate the required lighting duration for a target DLI and given PPFD.
3. Estimate PPFD from fixture power, number of lights, fixture efficacy, illuminated area and light share.
4. Calculate the required lighting power for a selected growth phase and target DLI range.

### Calculation Formulas

**Calculate DLI**

`DLI = PPFD × Lighting Hours × 0.0036`

**Calculate Lighting Duration**

`Lighting Hours = Target DLI / (PPFD × 0.0036)`

**Estimate PPFD from Light Power**

`PPFD = (Total Watts × PPE × Light Share) / Growing Area`

**Calculate Required Light Power**

`Required Watts = Target PPFD × Growing Area / (PPE × Light Share)`

Where:

- **PPE** is the photosynthetic photon efficacy of the complete fixture in µmol/J.
- **Light Share** is the assumed percentage of the fixture's photon output reaching the growing area.
- **Growing Area** is expressed in m².

### DLI Reference Ranges

The calculator uses the following indicative DLI ranges:

| Growth Phase | DLI Range |
|---|---:|
| Seedling | 10–16 mol/m²/day |
| Vegetative growth | 20–40 mol/m²/day |
| Flowering | 30–50 mol/m²/day |

### Important Notes

PPFD estimates based on electrical power, PPE and growing area are simplified calculations. They assume an even distribution of light and do not replace actual PPFD measurements.

The selected light share is an assumption. At 100%, the calculated result represents a theoretical ideal rather than a guaranteed real-world value.

---

## Light Cycle & Switch Timing Planner

The **Light Cycle & Switch Timing Planner** estimates plant height after the flowering stretch and helps determine when to switch photoperiod plants to a 12/12 light cycle.

**[Open the English Light Cycle & Switch Timing Planner](https://diy-marius.github.io/grow-tools/lighting/light-cycle-planner/)**

**[Visit the original German Light Cycle guide at Cannabis-Beleuchtung.de](https://www.cannabis-beleuchtung.de/lichtzyklus)**

The calculator considers:

- Grow tent height
- Pot height
- Space required above the LED fixture
- Minimum distance between the LED and plant canopy
- Plant height at the time of switching to 12/12
- Estimated flowering stretch factor

### Calculation Method

The calculator estimates the plant's height after the flowering stretch:

`Height After Stretch = Plant Height × Stretch Factor`

The maximum available plant height is calculated as:

`Maximum Plant Height = Tent Height - Space Above LED - LED Distance - Pot Height`

The remaining height clearance is:

`Height Clearance = Maximum Plant Height - Height After Stretch`

A negative clearance indicates that the estimated plant height exceeds the available space.

### Stretch Factors

The calculator provides approximate stretch presets for different genetic tendencies:

- Indica-dominant
- Indica / Sativa mix
- Sativa-dominant
- Sativa / Haze

A custom stretch factor can also be entered.

### Important Notes

Flowering stretch varies considerably depending on genetics, plant development, lighting conditions, temperature and growing techniques.

The calculated height is an estimate, not a guarantee. Always consider the manufacturer's recommended minimum distance between the grow light and the plant canopy.

The 12/12 light cycle is intended for photoperiodic plants. Autoflowering varieties do not require a change to 12/12 to initiate flowering.

---

## Grow Exhaust Air Calculator

The **Grow Exhaust Air Calculator** helps estimate the ventilation capacity required for a grow tent or grow room.

**[Open the English Grow Exhaust Air Calculator](https://diy-marius.github.io/grow-tools/ventilation/exhaust-calculator/)**

**[Visit the original German Grow Exhaust Calculator at Growbox-selber-bauen.de](https://www.growbox-selber-bauen.de/growbox-abluft)**

The calculator considers several factors:

- Grow tent dimensions and internal air volume
- Desired air exchange rate
- Electrical heat input
- Intake air temperature
- Desired maximum tent temperature
- Preferred duct air velocity

### Calculation Method

The calculator determines two separate airflow requirements.

**1. Air Exchange Requirement**

The required airflow is calculated from the grow tent volume and the selected air exchange interval.

`Airflow = Tent Volume × (60 / Exchange Interval in Minutes)`

The available planning options correspond to:

- Every 3 minutes: 20 air changes per hour
- Every 2 minutes: 30 air changes per hour
- Every minute: 60 air changes per hour

**2. Heat Removal Requirement**

The airflow required to remove heat is estimated using the electrical heat input and the temperature difference between intake air and the grow room.

`Airflow = Heat Input / (0.34 × Temperature Difference)`

The result is expressed in m³/h.

**3. Recommended Planning Airflow**

The higher of the two calculated airflow requirements is used as the baseline.

An additional 25% planning allowance is applied:

`Planning Airflow = Baseline Airflow × 1.25`

### Duct Sizing

The calculator also estimates a suitable duct diameter based on the selected maximum air velocity.

Two operating modes are available:

- Compact setup: maximum 4 m/s
- Quiet operation: maximum 2.5 m/s

The duct recommendation is a simplified estimate based on airflow velocity. Actual system pressure losses must be considered separately when selecting an exhaust fan.

### Important Notes

The calculator assumes that all entered electrical power is released as heat within the ventilated space.

The 25% planning allowance is a general estimate and does not replace a pressure loss calculation.

Actual fan performance depends on the complete ventilation system, including carbon filters, ducting, bends and silencers. Always check the manufacturer's fan performance curve.

---

## Project Structure

```text
grow-tools/
│
├── lighting/
│   ├── dli-calculator/
│   │   └── index.html
│   │
│   ├── lux-to-ppfd-calculator/
│   │   └── index.html
│   │
│   ├── ppf-coverage-calculator/
│   │   └── index.html
│   │
│   ├── ppfd-calculator/
│   │   └── index.html
│   │
│   ├── light-cycle-planner/
│   │   └── index.html
│   │
│   └── watt-per-m2/
│
├── ventilation/
│   └── exhaust-calculator/
│       └── index.html
│
├── energy/
│   └── electricity-cost-calculator/
│
└── README.md
```

## Technology

The calculators are built using standard web technologies:

- HTML5
- CSS3
- Vanilla JavaScript

The goal is to keep every calculator lightweight, independent and easy to maintain.

## Development & Contributions

Grow Tools is an evolving
