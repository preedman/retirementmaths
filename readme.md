# Retirement Maths

A Java-based retirement planning utility built with Spring Boot. This project provides mathematical tools to calculate drawdown scenarios, helping users understand how long their savings will last, how much they need to start with, or what their sustainable withdrawal rate is.

## Disclaimer

Retirement Maths and its calculators are provided for general information and educational purposes only. They are intended to illustrate possible scenarios and do not constitute personal financial, investment, legal, or tax advice, or a recommendation to take any particular action.

Calculations and simulation results depend on the assumptions, data, and inputs used. They are estimates for illustration, not forecasts or guarantees of future results, and may not reflect your individual circumstances. Historical data is not a reliable indicator of future performance. Check that the assumptions and results are appropriate for your situation before relying on them.

Consider seeking independent advice from a suitably qualified financial, legal, or tax professional before making decisions. The project is provided without warranties as to accuracy, completeness, or suitability and, to the extent permitted by law, its contributors accept no liability for loss arising from use of or reliance on the project or its results. External links are provided for convenience; their inclusion does not imply endorsement, and linked sites have their own terms and notices.

## Features

The core logic is contained in the `Drawdown` class, which implements the following formulas:

*   **Drawdown Time ($t$):** Calculates how many years a balance will last given a withdrawal rate, return, and inflation.
    *   *Formula:* $t = \frac{1}{r - i} \cdot \ln \left( \frac{c}{c - W(r - i)} \right)$
*   **Required Starting Balance ($W$):** Calculates the capital needed to support a specific retirement duration.
    *   *Formula:* $W = \frac{c}{r - i} \left( 1 - e^{-(r - i)t} \right)$
*   **Initial Withdrawal ($c$):** Calculates the maximum annual withdrawal allowed for a specific timeframe.
    *   *Formula:* $c = \frac{W(r - i)}{1 - e^{-(r - i)t}}$
    *   **Yaari Optimal Spending:** Calculates spending based on Menahem Yaari's lifecycle model, incorporating mortality risk (hazard rate) and time preference.
        *   *Formula:* $c = W(\rho + \lambda)$
    *   **Gompertz-Makeham Mortality:** Calculates the age-dependent hazard rate ($\lambda$) used in the Yaari model.
        *   *Formula:* $\mu(x) = \alpha + \beta e^{\eta x}$
    *   **Regional Mortality Support:** Includes preset parameters for US and Australian mortality data (ALT) to refine optimal spending calculations based on localized longevity.

*Key: $r$ = Real rate of return, $i$ = Inflation, $W$ = Starting balance, $c$ = Initial withdrawal, $\rho$ = Subjective discount rate, $\lambda$ = Hazard (mortality) rate, $x$ = Age.*

### Monte Carlo Simulation (Bootstrap AU Returns + Inflation)

In addition to the deterministic formulas above, the project includes a **Monte Carlo drawdown simulation** that models uncertainty in:

- **Nominal returns** (sampled from historical AU observations)
- **Inflation** (sampled from the same historical year as returns)
- **Withdrawals** that **grow with inflation** each year

**Method:** A yearly **bootstrap** simulation is used. For each simulated year, the engine randomly samples a historical `(nominal_return, inflation)` pair **with replacement** from:

- [`src/main/resources/data/au_return_inflation.csv`](src/main/resources/data/au_return_inflation.csv)

**Nominal return definition:** See [`src/documentation/NominalReturnDefinition.md`](src/documentation/NominalReturnDefinition.md) for how the `nominal_return` series is constructed (balanced 60/40 using All Ords Accumulation + AU government bonds all maturities).

**Outputs:** Probability of ruin and ending-balance percentiles (P5 / P50 / P95).

---

## Documentation & Examples

For detailed mathematical walkthroughs and worked examples of the core functions, please refer to the following guides:

*   [Calculating Drawdown Time](src/documentation/CalculateTimeForDrawdown.md)
*   [Calculating Required Starting Balance](src/documentation/CalculateStartingBalance.md)
*   [Calculating Initial Withdrawal](src/documentation/CalculateInitalWithdrawal.md)
*   [Yaari Optimal Spending (Australian Mortality)](src/documentation/CalculateYaariSpendingAustralianMortality.md)
*   [Subjective Discount Rate Defined](src/documentation/SubjectDiscountRateDefined.md)
*   [Monte Carlo Simulation (Worked Example)](src/documentation/MonteCarloSimulationWorkedExample.md)
*   [Nominal Return Definition (60/40)](src/documentation/NominalReturnDefinition.md)

### Screenshots

*   [Drawdown Calculator Screenshot](src/documentation/drawdowncalculator.md)
*   [Calculate Optimal Spending Screenshot](src/documentation/calculateoptimalspending.md)
*   [Monte Carlo Simulation Screenshot](src/documentation/montecarlo.md)
*   [Starting Balance Screenshot](src/documentation/startingbalance.md)


The mathematical logic and formulas implemented in this project are based on the concepts found in:
*   [The 7 Most Important Equations for Your Retirement](https://www.wiley.com/en-us/The+7+Most+Important+Equations+for+Your+Retirement%3A+The+Fascinating+People+and+Ideas+Behind+Planning+Your+Retirement+Income-p-9781118291535) by Moshe A. Milevsky.
*   [Gompertz–Makeham law of mortality](https://en.wikipedia.org/wiki/Gompertz%E2%80%93Makeham_law_of_mortality) (Wikipedia).
*   [The force of mortality at the finest level](https://pmc.ncbi.nlm.nih.gov/articles/PMC11090256/) (NIH/PMC).
*   [Australian Life Tables 2020–22](https://aga.gov.au/publications/life-tables/australian-life-tables-2020-22) (Australian Government Actuary).
*   [Menahem Yaari](https://en.wikipedia.org/wiki/Menahem_Yaari) (Wikipedia).
*   [The Fisher Equation](https://corporatefinanceinstitute.com/resources/economics/fisher-equation/) (Corporate Finance Institute).

## Tech Stack

*   **Java 17**
*   **Spring Boot 3.5.8**
*   **JUnit 5 & AssertJ** (for mathematical validation)
*   **Maven**

## Getting Started

### Prerequisites
*   JDK 17 or higher
*   Maven

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/retirementmaths.git
   ```
2. Navigate to the project directory:
   ```bash
   cd retirementmaths
   ```
3. Build the project:
   ```bash
   ./mvnw clean install
   ```

### Running Tests
To verify the mathematical accuracy of the drawdown formulas, run the included test suite:
```bash
./mvnw test
```