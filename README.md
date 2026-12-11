# Order Book Microstructure & Execution Cost Sandbox

[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A Python simulation and analytics sandbox modeling Limit Order Book (LOB) queue dynamics, Order Flow Imbalance (OFI), and trade execution slippage (TWAP/VWAP and block impact) for evaluating transaction costs and liquidity risk[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

---

## Core Microstructure & Execution Modules

* **Order Flow Imbalance (OFI):** Quantifies net top-of-book bid/ask volume changes across consecutive order book snapshots to study short-term supply/demand pressure[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span).
* **Execution Slippage Simulator:** Applies linear market impact approximations (Kyle's Lambda) to estimate execution slippage across simulated TWAP/VWAP schedules and block orders[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span).
* **Spread & Liquidity Analytics:** Tracks simulated order book depth, bid-ask spread evolution, and liquidity resilience under volume shocks[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).

---

## Mathematical Specifications

### 1. Order Flow Imbalance (OFI)

$$\text{OFI}_t = \Delta V_t^{\text{Bid}} - \Delta V_t^{\text{Ask}}$$

Measures the net change in top-of-book bid depth relative to ask depth between consecutive order book states[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).

### 2. Kyle's Lambda (Market Impact)

$$\Delta P_t = \alpha + \lambda Q_t + \epsilon_t$$

Where $\lambda$ (Kyle's Lambda) estimates price impact per unit of signed net order flow $Q_t$[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).

---

## System Architecture & Data Flow

```text
+-------------------------------------------------------------------+
|                     SIMULATED L2 / L3 LOB FEED                    |
|        (Historical / Synthetic Bid-Ask Depth & Queue Ticks)       |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                   MICROSTRUCTURE & IMPACT ENGINE                  |
|  * Order Flow Imbalance (OFI)      * Kyle's Lambda Estimation     |
|  * Bid-Ask Spread & Depth Metrics  * Queue Depletion Dynamics     |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                   EXECUTION & SLIPPAGE SIMULATOR                  |
|  * TWAP / VWAP Execution Schedules * Block Impact Cost Modeling   |
+-------------------------------------------------------------------+
