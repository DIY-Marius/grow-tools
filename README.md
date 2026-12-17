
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
| PPFD Calculator | Dedicated PPFD calculations | Planned |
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

The first tool in this collection is the **DLI Calculator**.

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
│   ├── ppfd-calculator/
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

Grow Tools is an evolving project.

New calculators, improvements and additional features will be added over time.

Suggestions, feedback and technical discussions are welcome.

## Project Websites

The calculators are developed in connection with the following websites:

- **Cannabis-Beleuchtung.de** – Information and tools related to plant lighting technology.
- **Growbox-selber-bauen.de** – Guides and tools for indoor growing equipment and ventilation.

## Disclaimer

All calculators are provided for informational and educational purposes only.

Results are estimates based on the entered values and the formulas used. We cannot guarantee their accuracy or suitability for every application.

Users are responsible for checking the results before making technical decisions.

## Project Maintainer

**DIY-Marius**

GitHub: [@DIY-Marius](https://github.com/DIY-Marius)

Project: [Grow Tools](https://github.com/DIY-Marius/grow-tools)
