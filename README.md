# Awesome Sustainable Architecture [![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists)

[![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) 
[![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) 
[![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) 
[![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) 
[![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ) <br />
[![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) 
[![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists)

> A curated list of resources for sustainable architecture, building energy modeling (BEM), embodied carbon calculation, passive house design, mass timber structural analysis, daylight simulation, and green building certification frameworks.

Sustainable architecture integrates environmental performance analysis, low-impact materials, biophilic principles, and energy-efficient building envelopes into architectural design workflows. By leveraging open-source simulation engines, dynamic thermal modeling tools, embodied carbon calculators, and environmental databases, architects and building performance engineers optimize building orientation, reduce operational and embodied carbon, ensure indoor air quality, and meet net-zero targets. This list is intended for architects, building performance analysts, structural engineers, sustainability consultants, and green building researchers.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Contents

- [Building Energy Modeling (BEM) & Thermal Simulation](#building-energy-modeling-bem--thermal-simulation)
- [Embodied Carbon & Whole Building LCA](#embodied-carbon--whole-building-lca)
- [Daylight, Solar & Microclimate Simulation](#daylight-solar--microclimate-simulation)
- [Mass Timber & Low-Carbon Materials](#mass-timber--low-carbon-materials)
  - [Bio-Based & Regenerative Materials](#bio-based--regenerative-materials)
  - [Passive House & Enclosure Toolkits](#passive-house--enclosure-toolkits)
- [Open Green Building Rating Toolkits](#open-green-building-rating-toolkits)
- [Related Awesome Lists](#related-awesome-lists)

## Building Energy Modeling (BEM) & Thermal Simulation

Energy calculation engines, parametric performance plugins, and dynamic thermal analysis software for buildings.

- [EnergyPlus](https://github.com/NREL/EnergyPlus) — Flagship open-source whole building energy simulation engine developed by the U.S. Department of Energy for modeling energy consumption and thermal loads.
- [OpenStudio](https://github.com/NREL/OpenStudio) — Cross-platform collection of software tools and SDKs supporting whole-building energy modeling via EnergyPlus and Radiance.
- [Ladybug Tools](https://github.com/ladybug-tools) — Comprehensive collection of open-source computer-aided design plugins (Grasshopper/Rhino) for environmental design and energy simulation.
- [eQUEST](https://www.doe2.com/equest/) — Building energy use analysis tool providing visual interface wrappers around the DOE-2 energy simulation engine.
- [Modelica Buildings Library](https://github.com/lbl-srg/modelica-buildings) — Free open-source library featuring Modelica models for building energy and control systems.

## Embodied Carbon & Whole Building LCA

Tools, databases, and calculation software for measuring embodied carbon, global warming potential (GWP), and structural lifecycle impacts.

- [EC3 (Embodied Carbon in Construction Calculator)](https://github.com/BuildingTransparency) — Open-access database and tool using verified Environmental Product Declarations (EPDs) to evaluate embodied carbon in building materials.
- [tally (TallyLCA)](https://choosetally.com/) — Life Cycle Assessment app integrated with Revit allowing architects to compute environmental impacts of BIM building components.
- [cove.tool](https://www.covetool.com/) — Automated building performance platform calculating operational carbon, embodied energy, daylight, and HVAC optimization in early design stages.
- [cmlCA](https://github.com/indecol) — Lifecycle impact assessment package evaluating architectural structural components against international CML environmental baseline standards.

## Daylight, Solar & Microclimate Simulation

Physics-based lighting simulators, solar radiation engines, and computational fluid dynamics (CFD) for urban microclimates.

- [Radiance](https://github.com/NREL/Radiance) — Validated ray-tracing software system for analyzing and visualizing daylighting and synthetic lighting in architectural space.
- [ClimateStudio](https://www.solemma.com/climatestudio) — High-performance environmental analysis software for Grasshopper and Rhino predicting daylight, visual comfort, thermal energy, and solar access.
- [ENVI-met](https://www.envi-met.com/) — High-resolution 3D microclimate model simulating fluid dynamics, heat exchanges, vegetation, and urban heat island effects.
- [Honeybee](https://github.com/ladybug-tools/honeybee) — Python library connecting Grasshopper and Rhino to validated simulation engines including Radiance, EnergyPlus, and OpenStudio.

## Mass Timber & Low-Carbon Materials

Structural design calculators, biophilic material databases, and high-performance enclosure design frameworks.

### Bio-Based & Regenerative Materials

- [Mass Timber Calculator](https://www.woodworks.org/) — Open design tools for analyzing cross-laminated timber (CLT) and glued laminated timber (glulam) structural assemblies and carbon sequestration.
- [CarbonSmart Materials Palette](https://materialspalette.org/) — Open-source architectural guidance platform providing strategies for identifying low-carbon, carbon-storing, and regenerative materials.

### Passive House & Enclosure Toolkits

- [PHPP (Passive House Planning Package)](https://passivehouse.com/) — Building performance modeling workbook and software for designing high-performance ultra-low energy and zero-heating buildings.
- [THERM](https://windows.lbl.gov/software/therm) — Two-dimensional building heat-transfer analysis software developed by LBNL for evaluating thermal bridges and window frame performance.
- [fenestration-code-tools](https://github.com/aigoup/fenestration-code-tools) — MIT-licensed TypeScript library for window envelope checks: California 2025 Title 24 window U-factor and SHGC limits by ZIP code, U-factor/R-value conversions between IP and SI, and IRC R310 egress opening checks.

## Open Green Building Rating Toolkits

Open datasets, scoring plugins, and compliance calculators for rating systems like LEED, BREEAM, and the Living Building Challenge.

- [USGBC Credit Library API](https://www.usgbc.org/developer) — Open web API giving developers access to LEED credit requirements, regional priority points, and baseline benchmarks.
- [ILFI Living Building Challenge Resources](https://living-future.org/) — Open guidance, Red List material compliance rules, and energy performance protocols for regenerative buildings.
- [EDGE Buildings App](https://www.edgebuildings.com/) — Free software system for assessing energy, water, and embodied energy efficiency in developing market architecture.

## Related Awesome Lists

- [Awesome Environmental Data](https://github.com/brandonhimpfen/awesome-environmental-data) — Satellite Earth observation feeds, climate archives, and atmospheric telemetry.
- [Awesome Circular Economy](https://github.com/brandonhimpfen/awesome-circular-economy) — Material flow analysis, life cycle assessment, and eco-design toolkits.
- [Awesome Renewable Energy](https://github.com/brandonhimpfen/awesome-renewable-energy) — Solar PV modeling, wind assessment, battery storage frameworks, and smart grids.
- [Awesome Open Source](https://github.com/brandonhimpfen/awesome-open-source) — Best practices, licensing standards, and community governance for open repositories.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-sa.svg)](http://creativecommons.org/licenses/by-sa/4.0/)
