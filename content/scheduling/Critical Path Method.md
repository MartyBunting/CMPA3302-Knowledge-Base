---
title: Critical Path Method
date: 2026-12-10
tags:
  - scheduling
---

## Overview
The Critical Path Method (CPM) is a way to find the longest chain of tasks in a project that depend on each other. This chain is called the **critical path**, and it decides the earliest date the project can finish. If any task on the critical path is late, the whole project is late.

## How to Find the Critical Path
1. List all the tasks from the [[Work Breakdown Structure]].
2. Estimate how long each task will take.
3. Figure out which tasks depend on other tasks.
4. Add up the time for each chain of tasks.
5. The longest chain is the critical path.

## Simple Example
Say a project has two chains of tasks:
- **Chain A:** Design (5 days) → Build (10 days) → Test (4 days) = **19 days**
- **Chain B:** Design (5 days) → Write instructions (6 days) = **11 days**

Chain A is the critical path because it takes the longest. Chain B has some extra time, called **float** or **slack**, so those tasks could slip a little without delaying the project.

## Why It Matters
CPM shows project managers which tasks to watch the closest. Instead of worrying about every task equally, they can focus on the ones that would actually delay the project. Tools like [[Microsoft Project]] can find the critical path automatically.

## Pros and Cons
CPM makes it clear which tasks matter most for the deadline. However, it only works if the time estimates are accurate, and the critical path can change if other tasks fall too far behind.

## My Experience
At Cummins, testing usually can't start until prototype parts arrive, so supplier deliveries are often on the critical path. Knowing this helps me decide which action items to follow up on first.

## Sources
- Wikipedia, "Critical path method." See [[references]].
