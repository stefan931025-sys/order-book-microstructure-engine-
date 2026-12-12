# Order Book Microstructure & Transaction-Cost Research

[![Microstructure CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/order-book-microstructure-engine-/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A Python research and simulation framework modeling Limit Order Book (LOB) top-of-book depth dynamics, Order Flow Imbalance (OFI), and market-impact cost estimation for evaluating liquidity and transaction-cost sensitivity.

---

## Core Microstructure & Cost Modules

* **Order Flow Imbalance (OFI):** Measures net changes in top-of-book bid and ask volume across consecutive book states to evaluate short-term order-flow pressure.
* **Market Impact & Slippage Modeling:** Applies Kyle's Lambda price-impact relationships to test transaction-cost sensitivity across order sizes and participation schedules.
* **Spread & Liquidity Diagnostics:** Tracks bid-ask spread behavior, book depth, and liquidity resilience under order-flow shocks.

---

## Mathematical Specifications

### 1. Order Flow Imbalance (OFI)

$$\text{OFI}_t = \Delta V_t^{\text{Bid}} - \Delta V_t^{\text{Ask}}$$

Captures net top-of-book bid depth relative to ask depth changes between consecutive order-book states.

### 2. Kyle's Lambda (Market Impact)

$$\Delta P_t = \alpha + \lambda Q_t + \epsilon_t$$

Where $\lambda$ represents linear price impact per unit of signed net order flow $Q_t$.

---

## Research Flow & Repository Structure

1. **Order-Book Input Layer:** Loads historical or synthetic L2/L3 depth and queue-state snapshots.
2. **Microstructure & Impact Engine (`core/`):** Computes OFI, spread/depth metrics, and Kyle's Lambda impact estimates.
3. **Cost & Sensitivity Evaluation (`main.py`):** Summarizes transaction-cost sensitivity across order-flow regimes.

```text
order-book-microstructure-engine-/
├── .github/
│   └── workflows/
│       └── main.yml                  # GitHub Actions automated test workflow
├── .devcontainer/                    # Devcontainer configuration
├── core/                             # Microstructure & impact modules
├── tests/                            # Automated test suite
├── .gitignore
├── LICENSE
├── main.py                           # Research & simulation entry point
├── README.md                         # Framework documentation
└── repo_auditor.py                   # Static AST analysis governance tool
