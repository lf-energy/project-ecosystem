# OpenSTEF

**Last Updated:** 2026-12-02

## Table of Contents

- [Basic Info](#basic-info)
- [Description](#description)
- [Overview](#overview)
- [Technical Profile](#technical-profile)
- [Grid Context](#grid-context)
- [Related Projects](#related-projects)
- [Maturity & Adoption](#maturity--adoption)
- [Learn More](#learn-more)
- [Additional Notes](#additional-notes)

## Basic Info

- LF Energy webpage: https://lfenergy.org/projects/openstef/
- Website:	https://openstef.energy/
- Code: https://github.com/OpenSTEF
- Documentation:
	- Code: https://openstef.github.io/openstef/index.html
 	- Community: https://lf-energy.atlassian.net/wiki/x/VofsAQ
- Calendar:	https://zoom-lfx.platform.linuxfoundation.org/meetings/openstef?view=month
- LinkedIn:	https://www.linkedin.com/showcase/openstef/
- Community:
	- Mailing List:	https://lists.lfenergy.org/g/openstef
	- Slack: https://lfenergy.slack.com/archives/C04P56MSM40
- LFX Insights: https://insights.linuxfoundation.org/project/openstef

## Description

OpenSTEF provides automated machine learning pipelines that forecast energy load at specific locations up to two weeks ahead.

## Overview

OpenSTEF is collaboratively developed by a growing community of grid operators, technology vendors, researchers, and energy-sector experts, and is hosted at LF Energy. It generates probabilistic forecasts for hours to days ahead for any given energy signal, enabling grid operators, energy companies, and researchers to anticipate congestion, support grid safety analysis, and optimize flexible assets. The latest release, OpenSTEF 4, introduces a fully redesigned modular architecture that broadens the range of forecasting applications and reduces implementation effort.

## Technical Profile

### What It Does

Produces automated short-term probabilistic forecasts of energy load at specific locations, using machine learning models trained on historical measurements and external predictors including weather, market prices, and (for electricity grids) behind-the-meter generation estimates.

### Problem(s) Solved

Enables grid operators to forecast load at substations and feeder routes without building custom ML pipelines, providing the forward-looking visibility needed for congestion management, flexibility market participation, and operational planning. Replaces manual or spreadsheet-based forecasting with automated, continuously retrained models that adapt as the grid evolves.

### Key Capabilities

- Data preprocessing, feature engineering, model training, inference and evaluation
- Probabilistic output: forecasts include uncertainty bands, not just point estimates
- Self-correcting: the forecasts adapt as grid conditions and consumption patterns evolve
- Includes effective backtesting tooling through OpenSTEF-BEAM
- Plug-and-play architecture: extend or replace components without rebuilding the full pipeline
- Compatible with any IT infrastructure environment
- High forecasting performance including ensemble and foundation models
- Grid operations: congestion management, grid safety analysis, asset optimization
- Trading, flexibility optimization, and other forecasting-driven use cases
- Thermal systems: district heating and combined heat and power

### Relevant Standards

None. OpenSTEF is an ML forecasting framework and does not directly implement grid communication or data model standards.

## Grid Context

### Grid Segment

Distribution (primary), Transmission (secondary — transport forecasts at DSO-to-TSO coupling points)

### Function

Planning & Analysis

### Industry Solution Categories

#### Solution Type

- Load Forecasting: Provides automated short-term energy load forecasting using machine learning, with probabilistic output for risk-based decision making.

#### Component of

- ADMS: Supplies the forecasting capability needed for forward-looking congestion management within distribution grid operations.

### Cross-Cutting Tags

- **Project Intent:** Applied
- **AI/ML:** Yes
- **Deliverable Type:** Software

## Related Projects

- **Power Grid Model**: Complementary — OpenSTEF produces load forecasts that feed into Power Grid Model power flow calculations for forward-looking congestion analysis. At Alliander, OpenSTEF forecasts at MV feeder routes are combined with PGM network calculations for congestion management.
- **Shapeshifter**: Complementary — within Alliander's Grid-as-a-Service congestion management pipeline, OpenSTEF forecasts load, Power Grid Model identifies congestion, and Shapeshifter handles flexibility market coordination to resolve it.
- **SOGNO**: SOGNO's ProLoaF provides probabilistic load forecasting with a research focus, while OpenSTEF provides production-grade operational forecasting.
- **FlexMeasures**: Complementary — OpenSTEF forecasts energy load at grid locations, FlexMeasures optimizes flexible assets to manage consumption in response. In a congestion management workflow, OpenSTEF identifies where congestion will occur and FlexMeasures could determine how flexible assets should respond.
- **RTC-Tools**: Complementary — OpenSTEF can provide load and price forecasts as inputs to RTC-Tools asset optimization models for hydropower scheduling and BESS trading.

## Maturity & Adoption

### LF Energy Stage

Incubation

### Deployment Maturity

Production

### Supporting / Adopting Organizations

- Alliander (primary developer; production user — operational forecasts at thousands of grid locations)
- Sigholm (production user — forecasting engine for Aurora by Sigholm district heating optimization platform; as of December 2025, serving ~40% of Sweden's district heating production)
- SIA & Partners (contributor and support provider)
- RTE (contributor)
- RTE International (contributor)
- E.ON (production user)
- Stedin (Production user)

## Learn More

- [OpenSTEF Delivers Operational Forecasts at Hundreds of Grid Locations for Alliander](https://lfenergy.org/openstef-delivers-operational-forecasts-at-hundreds-of-grid-locations-for-alliander/)
	- Date: 2022-12-19
	- Type: Case Study
- [Net Congestion Forecasting at Liander](https://lfenergysummit2024.sched.com/event/1ehJO/net-congestion-forecasting-daan-van-es-alliander)
	- Date: 2024-09-06
	- Type: Presentation
- [The Value of Open Source Short-term Energy Forecasting Demonstrated Through Real-world Use Cases](https://lfenergysummiteu2025.sched.com/event/26Ixh/the-value-of-open-source-short-term-energy-forecasting-demonstrated-through-real-world-use-cases-bart-pleiter-alliander-jan-maarten-van-doorn-sigholm)
	- Date: 2025-09-10
	- Type: Presentation
- [Optimizing Nordic District Heating: How OpenSTEF Powers 40% of Sweden's Heat Production](https://lfenergy.org/openstef-sigholm-nordic-heating-case-study/)
	- Date: 2025-12-16
	- Type: Case Study

## Additional Notes

OpenSTEF originated at Alliander to address an acute operational need: the Netherlands faces severe grid congestion, with transmission capacity unavailable or under congestion management across most of the country for both consumption and generation connections. Forecasting is the prerequisite for all market-based congestion management approaches — operators must predict overloads before they occur to activate flexibility through bilateral agreements, redispatch markets, or curtailment. This regulatory and operational context (particularly relevant in the Netherlands but increasingly across Europe) is the primary adoption driver.

The project's architecture separates the core ML library (`openstef`) from the database connector (`openstef-dbc`) and a reference implementation (`openstef-reference`) that includes database schemas, a Grafana dashboard, and deployment tooling. This modularity allows adopters like Sigholm to embed OpenSTEF's forecasting engine into their own platforms while using entirely different data infrastructure and domain applications. All components are licensed under MPL-2.0.
