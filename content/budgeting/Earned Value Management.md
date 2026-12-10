---
title: Earned Value Management
date: 2026-12-10
tags:
  - budgeting
  - scheduling
---

## Overview
**Earned Value Management (EVM)** is a method that measures project performance by combining scope, schedule, and cost into one system. Regular [[Budget Tracking]] only tells you how much money was spent. EVM also tells you how much *work* that money actually got done, which gives a more honest picture of project health.

## The Three Core Values

| Value | Abbreviation | Meaning |
| --- | --- | --- |
| Planned Value | **PV** | The value of the work that was *supposed* to be done by now |
| Earned Value | **EV** | The value of the work that was *actually* done |
| Actual Cost | **AC** | What the completed work *actually* cost |

## Key Formulas
- **Cost Variance:** `CV = EV − AC` (negative means over budget)
- **Schedule Variance:** `SV = EV − PV` (negative means behind schedule)
- **Cost Performance Index:** `CPI = EV ÷ AC` (below 1.0 means over budget)
- **Schedule Performance Index:** `SPI = EV ÷ PV` (below 1.0 means behind schedule)

### Example
A project has a total budget of $100,000. By the end of month 3:
- It was planned to be 50% complete, so **PV = $50,000**
- It is actually 40% complete, so **EV = $40,000**
- It has spent **AC = $45,000**

Results:
- CV = 40,000 − 45,000 = **−$5,000** (over budget)
- SV = 40,000 − 50,000 = **−$10,000** (behind schedule)
- CPI = 40,000 ÷ 45,000 = **0.89**
- SPI = 40,000 ÷ 50,000 = **0.80**

This project is both over budget and behind schedule, which is a warning sign that should be raised in [[Status Reports]] and the [[Risk Register]].

## When EVM Is Used
EVM is common on large projects, especially government and defense contracts, where detailed performance reporting is required. On smaller projects, it may be more effort than it is worth.

## Pros and Cons
EVM gives early warning signs and uses numbers that are hard to argue with. However, it depends on accurately measuring how much work is done, which can be hard for tasks that are not easy to measure. It also requires a detailed [[Work Breakdown Structure]] and schedule.

## My Experience
I have not used full EVM at work yet, but learning about it changed how I look at budget reports. A project that has spent less money than planned is not always doing well. It might just be behind schedule.

> Spending less isn't the same as performing better.

## Sources
- Wikipedia, "Earned value management." See [[references]].
