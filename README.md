# Order Book Microstructure Engine

![CI Workflow](https://github.com/stefan931025-sys/order-book-microstructure-engine/actions/workflows/ci.yml/badge.svg)
![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

A high-performance market microstructure analytics suite modeling Limit Order Book (LOB) queue dynamics, Order Flow Imbalance (OFI), and trade execution slippage for quantitative trading strategies[span_1](start_span)[span_1](end_span).

## 🚀 Core Microstructure & Execution Modules

* **Order Flow Imbalance (OFI):** Quantifies order book delta pressure across bid/ask volume queues to forecast short-term price movements[span_2](start_span)[span_2](end_span).
* **Execution Slippage Simulator:** Applies market impact metrics (Kyle's Lambda approximation) to simulate realistic TWAP/VWAP and block execution costs[span_3](start_span)[span_3](end_span).
* **Spread & Liquidity Analytics:** Monitors real-time depth, bid-ask spread evolution, and book resilience under simulated volume shocks[span_4](start_span)[span_4](end_span).

---

## 📊 Mathematical Specifications

### 1. Order Flow Imbalance (OFI)

$$\text{OFI}_t = I(B_t \ge B_{t-1}) \cdot W(B_t) - I(B_t \le B_{t-1}) \cdot W(B_{t-1}) - \dots$$

Quantifying the net change in top-of-book bid and ask volumes and prices between consecutive states[span_5](start_span)[span_5](end_span).

### 2. Kyle's Lambda (Market Impact)

$$\Delta P_t = \alpha + \lambda \cdot Q_t + \epsilon_t$$

Where $\lambda$ (Kyle's Lambda) measures illiquidity as the price response per unit of net order flow $Q_t$[span_6](start_span)[span_6](end_span).

---

## ⚙️ System Architecture & Data Flow

```text
+-------------------------------------------------------------------+
|                   LEVEL 2 / LEVEL 3 LOB STREAM                    |
|        (Real-Time Bid/Ask Depth, Queue Updates, & Ticks)          |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               MICROSTRUCTURE & IMPACT ENGINE                      |
|  * Order Flow Imbalance (OFI)      * Kyle's Lambda Estimation     |
|  * Bid-Ask Spread & Depth Metrics  * Queue Depletion Dynamics     |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               EXECUTION & SLIPPAGE SIMULATOR                      |
|  * TWAP / VWAP Execution Schedules * Block Impact Cost Modeling   |
+-------------------------------------------------------------------+
