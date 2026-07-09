# M-AMRS

**Multi-Dimensional Adaptive Model Routing System**

M-AMRS is a routing algorithm that automatically selects the most cost-effective AI model for a given query from a catalog of candidate models — without retraining the router every time the model catalog changes.

Instead of sending every query to the biggest, most expensive model, M-AMRS looks at what a query actually needs (reasoning depth, code, instruction-following, multilingual scope), matches that against what each candidate model is good at, and combines that match with confidence, latency, and cost to pick a winner — automatically, per query.

---

## Table of Contents

- [Overview](#overview)
- [How It Works — A Simple Example](#how-it-works--a-simple-example)
- [Formal Definition](#formal-definition)
  - [1. Query Requirement Prediction](#1-query-requirement-prediction)
  - [2. Model Capability Representation](#2-model-capability-representation)
  - [3. Capability Matching](#3-capability-matching)
  - [4. Cost-Aware Routing Objective](#4-cost-aware-routing-objective)
  - [5. Model Selection](#5-model-selection)
- [Algorithm (Pseudocode)](#algorithm-pseudocode)
- [Tuning the Weights](#tuning-the-weights)
- [Diagram](#diagram)
- [Notes](#notes)

---

## Overview

Every query is mapped to a small, model-independent **requirement vector** describing how much it needs reasoning, code, instruction-following, and multilingual support. Every candidate model has a matching **capability profile** on the same four dimensions.

M-AMRS scores each `(query, model)` pair on:

- how well the model's capabilities match the query's requirements,
- how confident the system is in that match,
- how fast the model responds, and
- how much the model costs to run,

then routes the query to whichever model scores highest overall.

> Every query becomes a small numeric "needs" profile, every model has a matching numeric "skills" profile, and M-AMRS scores every `(query, model)` pair on fit, confidence, speed, and cost — then routes to whichever model wins.

---

## How It Works — A Simple Example

**Step 1 — The query.** A user asks: *"Write a Python function that sorts a list, and briefly explain how it works."* A requirement predictor estimates the query's needs:

```
Cq = [ 0.3 (reasoning), 0.9 (code), 0.6 (instruction), 0.1 (multilingual) ]
```

**Step 2 — The candidate models.** Three models are in the catalog:

| Model | Profile | Reasoning | Code | Instruction | Multilingual |
|---|---|---|---|---|---|
| **A** | Small / open-source, low cost, fast | 0.4 | 0.3 | 0.8 | 0.6 |
| **B** | Medium LLM, balanced cost | 0.8 | 0.9 | 0.9 | 0.8 |
| **C** | Frontier LLM, max capability | 1.0 | 1.0 | 1.0 | 1.0 |

**Step 3 — Capability matching.** M-AMRS computes the cosine similarity between `Cq` and each model's profile `Pm`. Model B lines up closely with the query's needs, so its match score is strong — almost as strong as Model C's, even though Model C's raw numbers are all higher.

**Step 4 — Scoring.** Match is combined with confidence, latency, and cost into a single score:

| Model | Score | Why |
|---|---|---|
| A | 0.61 | Cheap and fast, but a mediocre match for a code-heavy task |
| **B** | **0.84** | **Highest score** — strong match at a fraction of Model C's cost/latency |
| C | 0.71 | Best possible match, but latency and cost penalties drag it down |

**Step 5 — Selection.** M-AMRS picks the model with the highest score: **Model B**. The query is routed there — capable enough to do the job well, without paying frontier-model prices for a task that didn't need them.

---

## Formal Definition

### 1. Query Requirement Prediction

Every incoming query `q` is mapped, model-independently, to a requirement vector with each dimension normalized to `[0, 1]`:

```
Cq = [ c_reasoning, c_code, c_instruction, c_multilingual ]ᵀ        (Eq. 1)
```

### 2. Model Capability Representation

Every candidate model `m` is represented by a static capability profile on the same four dimensions:

```
Pm = [ p_reasoning, p_code, p_instruction, p_multilingual ]ᵀ        (Eq. 2)
```

Capability profiles are decoupled from routing logic, so administrators can add, remove, or update models in the catalog without retraining the router.

### 3. Capability Matching

Compatibility between a query and a model is the cosine similarity between the two vectors:

```
Match(q, m) = cos(Cq, Pm)        (Eq. 3)
```

A higher similarity means a stronger capability match.

### 4. Cost-Aware Routing Objective

Routing decisions combine capability alignment, confidence, latency, and cost into one weighted score:

```
AMRS(q, m) = β1·Match(q, m) + β2·Confq − β3·Latency(m) − β4·Cost(m)        (Eq. 4)
```

where:

- **Confq** — confidence score from the Confidence Engine for this query
- **Latency(m)** — expected inference latency of model `m`
- **Cost(m)** — expected token expenditure / monetary cost of model `m`
- **β1, β2, β3, β4** — tunable weights letting operators favor quality, speed, or cost

### 5. Model Selection

The model that maximizes the AMRS objective across the catalog is selected:

```
m* = argmax_m  AMRS(q, m)        (Eq. 5)
```

---

## Algorithm (Pseudocode)

**Algorithm 2 — M-AMRS Routing**

```
Input:  Query q, Model Catalog M
Output: Selected Model m*

1. Compute the requirement vector Cq for the incoming query.
2. Retrieve the capability profiles Pm for every model m in the catalog M.
3. Calculate the capability similarity score Match(q, m) for each model.
4. Incorporate the confidence estimate Confq from the Confidence Engine.
5. Evaluate the latency and cost figures, Latency(m) and Cost(m), for each model.
6. Compute the combined routing score AMRS(q, m) for all candidate models.
7. Select the model m* with the maximum routing score.
8. Forward the request to the chosen model m* and return its response.
```

---

## Tuning the Weights

`β1–β4` control the routing personality of the system:

- Raise **β1** (capability match) to favor accuracy on specialized queries.
- Raise **β2** (confidence) to lean more heavily on the Confidence Engine's certainty.
- Raise **β3** (latency penalty) for latency-sensitive applications (chat, voice).
- Raise **β4** (cost penalty) to bias harder toward cheaper models at scale.

Because `Cq`, `Pm`, and the weights are all decoupled, these can be tuned — or A/B tested — without retraining the requirement predictor or touching the model catalog.

---

## Diagram

![M-AMRS routing pipeline](assets/M-AMRS_diagram.png)

*Figure 1. M-AMRS routing pipeline — from query to final response. The example above traces the query through requirement prediction, capability matching, AMRS scoring, and final selection, with Model B winning at a score of 0.84.*

---

## Notes

- All vector dimensions are normalized to `[0, 1]`, so `Match(q, m)` (cosine similarity) is also bounded in `[0, 1]` for non-negative profiles.
- The routing decision is stateless per query — no session history is required — which keeps the router simple to scale horizontally.
- Model capability profiles (`Pm`) are expected to be periodically re-benchmarked as models are updated, even though the router itself does not need retraining.
