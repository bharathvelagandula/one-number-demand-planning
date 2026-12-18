# One-Number Demand Planning

**Live page:** https://bharathvelagandula.github.io/one-number-demand-planning/

**Live demo agent:** https://bharathvelagandula.github.io/one-number-demand-planning/agent.html (opens on phone or laptop; try Research → Use +5% → Apply → Approve)

A demand management process built from scratch for a quick-service restaurant that ordered inventory and scheduled labor with no forecast, no demand review and no accuracy measure. One approved number now drives the labor plan and the replenishment order every week.

## What is here

| File | What it is |
|---|---|
| `index.html` | 8-slide glimpse; its last slide opens the full 20-slide presentation |
| `agent.html` | Working demo of the planning agent: weekly forecast, research feed with suggestions, adjust and approve, crew plan, vendor order and accuracy. Restaurant name and town hidden. |
| `One-Number-Demand-Planning.pptx` | The full presentation as a PowerPoint file |

## The blueprint

- **Process:** a weekly S&OE demand review built on Plan, Communicate, Influence and Prioritize demand, turned by PDCA every Sunday
- **Model:** ETS baseline × ridge-regression driver lift × planner input, plus a high-demand estimate for ordering
- **Outputs:** Wednesday–Tuesday crew-hours and the Sunday vendor order in full cases
- **Governance:** every planner change logged, capped at ±30% and scored with forecast value added (FVA)

## Results (agent records vs point-of-sale actuals, Nov 4–29, 2026)

| Metric | System forecast | Approved plan |
|---|---|---|
| Daily WAPE | 11.4% | 8.9% |
| Weekly WAPE | 5.8% | 4.7% |
| Bias | +1.3% | +0.7% |

22% less daily forecast error after the demand review. In back-tests (Jan–Sep 2026) the model's daily WAPE was 14.9% vs 20.1% for a naive forecast (+5.2 pts FVA).
