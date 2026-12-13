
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
| PPFD Calculator | Dedicated PPFD calculations | Planned |
| Lux Calculator | Convert and calculate lighting values | Planned |
| Watt per Square Meter Calculator | Calculate lighting power density | Planned |

### Ventilation Calculators

| Tool | Description | Status |
|---|---|---|
| Exhaust Air Calculator | Calculate the required ventilation capacity for grow rooms | Planned |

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

## Project Structure

```text
grow-tools/
│
├── lighting/
│   ├── dli-calculator/
│   │   └── index.html
│   │
│   ├── ppfd-calculator/
│   ├── lux-calculator/
│   └── watt-per-m2/
│
├── ventilation/
│   └── exhaust-air-calculator/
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
