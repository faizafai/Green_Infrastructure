# Financial Feasibility and Environmental Cost-Effectiveness of Residential Green Infrastructure

**A household-level assessment of financial constraints, environmental performance and uncertainty in Portland, Maine**

## Overview

Environmentally beneficial decisions are not always financially accessible. Homeowners may recognize the importance of sustainable practices but struggle to implement them because of high upfront costs, limited financial resources and uncertain returns.

I developed this independent research project to explore that tension. Rather than identifying the cheapest green infrastructure option, I wanted to understand how financial feasibility, household affordability and potential environmental benefits interact, and how financial incentives could change the decisions available to households.

The study compares three residential stormwater management alternatives:

- **Rain gardens:** planted depressions that can intercept runoff, promote infiltration and help improve water quality and habitat.
- **Rain barrels:** rooftop rainwater harvesting systems that can reduce runoff and displace some purchased water used for nonpotable purposes.
- **Permeable pavement:** surfaces that allow rainfall to pass through to underlying storage or soil, potentially reducing surface runoff.

Portland, Maine, serves as the case study. The analysis combines published secondary data with a transparent, hypothetical residential property configuration and household scenarios. This is an exploratory modeling study, not a field experiment or a survey of Portland homeowners.

## Research Objectives

- Estimate installation, maintenance and discounted life-cycle costs.
- Assess private financial feasibility using net present value (NPV), benefit-cost ratio (BCR) and payback period.
- Examine household affordability across income and investment-budget scenarios.
- Investigate the effect of hypothetical financial incentives on adoption barriers.
- Evaluate uncertainty through sensitivity analysis and Monte Carlo simulation.
- Compare modeled stormwater interception and environmental cost-effectiveness.

## Data and Sources

The raw dataset contains **22 baseline source parameters**, rather than 22 household observations. The source documentation records the units, provenance and limitations of these inputs.

| Source | Data used |
| --- | --- |
| [Fu et al. (2019), Science of the Total Environment, Table 1](https://doi.org/10.1016/j.scitotenv.2019.06.439) | Installation and maintenance costs, assumed lifespans and design parameters; Ohio-based planning benchmarks |
| [University of Maine Cooperative Extension, Bulletin #2702](https://extension.umaine.edu/publications/2702e/) | Historical DIY and professional rain garden cost estimates, retained as comparison benchmarks |
| [Portland Water District](https://www.pwd.org/rates/) | 2026 marginal water rate of $3.21 per hundred cubic feet (HCF) and water-volume conversion |
| [City of Portland, Stormwater Service Charge](https://www.portlandmaine.gov/stormwater-service-charge) | Stormwater fee of $7.75 per billing unit per month; billing and conditional credit context |
| [NOAA NCEI, U.S. Climate Normals](https://www.ncei.noaa.gov/products/land-based-station/us-climate-normals) | Portland International Jetport (USW00014764), 1991–2020 annual precipitation normal of 48.12 inches |
| [U.S. Census Bureau, QuickFacts: Portland city, Maine](https://www.census.gov/quickfacts/fact/table/portlandcitymaine/INT100224) | 2020–2024 median household income benchmark of $79,540 (2024 dollars) |

Historical construction costs were not harmonized to a common price year or validated using current Maine contractor quotations. Property characteristics, household investment budgets, storage utilization, discount rates, simulations and policy incentives are explicit modeling assumptions, not observed data.

See the [raw dataset](data/green_infrastructure_raw_inputs.csv) and [source documentation](data/green_infrastructure_data_documentation.md) for details.

## Methodology

The Python notebook follows a twelve-phase workflow:

| Phase | Analysis |
| --- | --- |
| 1 | Data preparation and validation |
| 2 | Representative property and infrastructure configuration |
| 3 | Installation and maintenance cost assessment |
| 4 | Estimation of annual direct financial benefits |
| 5 | Life-cycle cost and discounted cash flow analysis |
| 6 | NPV, BCR and payback period |
| 7 | Household affordability and funding gaps |
| 8 | Financial incentives and break-even subsidy thresholds |
| 9 | Sensitivity analysis and break-even thresholds |
| 10 | Monte Carlo simulation: 10,000 draws per alternative |
| 11 | Scenario-based environmental cost-effectiveness |
| 12 | Integrated findings, policy implications and conclusions |

The deterministic baseline uses a 20-year analysis horizon, a 5% discount rate and no approved stormwater credits. The hypothetical property has 2,000 ft² of impervious area.

The three alternatives are evaluated independently: a 400 ft² garden, one four-barrel set and 300 ft² of permeable pavement.

## Key Findings

| Indicator | Rain garden | Rain barrels | Permeable pavement |
| --- | ---: | ---: | ---: |
| Installation cost | $2,800.10 | $218.84 | $2,129.90 |
| Discounted life-cycle cost | $4,495.08 | $218.84 | $2,265.36 |
| Net present value | −$4,495.08 | −$4.09 | −$2,265.36 |
| Benefit-cost ratio | 0.0000 | 0.9813 | 0.0000 |
| Lower-income household funding gap¹ | $1,607.00 | $0.00 | $936.80 |
| Baseline simulated feasibility² | 0% | 17.67% | 0% |
| Modeled runoff interception³ | 100% | 17.89% | 15.00% |
| Levelized interception cost⁴ | $4.25/m³ | $1.16/m³ | $14.27/m³ |
| Simulated feasibility with combined incentives² ⁵ | 0% | 100% | 46.32% |

¹ Moderate household investment-budget scenario: $1,193.10 for the hypothetical lower-income household.

² Percentage of the 10,000 model draws with nonnegative NPV; conditional on the assumed uncertainty distributions, not observed success or adoption rates.

³ Share of modeled baseline property impervious-surface runoff intercepted during a one-inch rainfall event, assuming fully available storage and idealized routing.

⁴ Gross equivalent annual life-cycle costs divided by hypothetical annual interception for 20 identical one-inch events with storage restored between events.

⁵ Hypothetical 50% installation subsidy plus 50% stormwater fee credit, assessed independently for each alternative; not confirmed program entitlements.

![Integrated assessment of financial feasibility, household affordability, environmental performance and policy scenarios](figures/phase12_integrated_results.svg)

The results reveal a trade-off between private financial returns, affordability and modeled stormwater interception. Rain gardens provide the greatest absolute interception under the specified scenario, while rain barrels have the lowest modeled levelized interception cost and the smallest upfront financial barrier.

No alternative achieves positive NPV in the deterministic baseline.

The findings also suggest that financial incentives could affect the alternatives differently. An installation subsidy may reduce upfront barriers without addressing long-term maintenance expenditure.

## Tools and Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Monte Carlo simulation
- Discounted cash flow modeling
- Markdown

## Reproducing the Analysis

1. Download or clone the repository.
2. Open `green_infrastructure_analysis.ipynb` in Google Colab or Jupyter.
3. Make `data/green_infrastructure_raw_inputs.csv` accessible to the notebook.
4. Install any packages listed in the notebook imports.
5. Run the cells in sequence, starting with the data preparation phase.
6. Review the assumption cells before changing model parameters. Use the saved random seed, if specified, to reproduce Monte Carlo results.

## Limitations and Future Research

The analysis does not establish actual investment outcomes, environmental performance or adoption behavior among Portland households.

Important limitations include:

- Historical, nonlocal installation and maintenance cost benchmarks.
- Simplified runoff and storage calculations.
- Hypothetical household income and investment-budget scenarios.
- Uncalibrated Monte Carlo parameter distributions.
- Unverified stormwater credit eligibility.
- Limited quantification of broader ecological benefits.

Actual municipal incentive rules and additional ecological outcomes, including water quality, habitat and flood mitigation, would also strengthen the assessment.

## Research Motivation

This project reflects my broader interest in understanding how people make environmentally sustainable decisions when financial resources and decision-relevant information are limited.

The central lesson is that environmental value, the ability to afford an investment and its private financial return are distinct considerations. A credible decision-support framework should examine all three rather than treating them as interchangeable.
