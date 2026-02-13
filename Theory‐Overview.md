# Theory Overview

## The Evolution: From Selectivity to Resilience

### Original Hypothesis: Structural Selectivity
Initially, we proposed that CBD **selectively targeted VDAC1 in cancer cells** based on structural differences. This "lock-and-key" model suggested cancer cells had unique VDAC1 conformations that CBD could exploit.

### The Paradigm Shift: Bioenergetic Resilience
Through computational validation via IRIS Gate Evo, we discovered that CBD is **not selective in its initial hit**. Instead:

1. CBD affects **both** VDAC1 and VDAC2 universally
2. All cells experience mitochondrial stress
3. The difference lies in **resilience**, not targeting

## Core Mechanisms

### 1. Universal VDAC Engagement

At doses >10 µM, CBD induces:
- Increased VDAC1 conductance
- VDAC2-mediated BAK displacement
- Mitochondrial outer membrane permeabilization (MOMP) pressure

### 2. The GSH Shield

**Glutathione (GSH)** acts as the primary buffer:

```
Healthy Cell:      GSH Pool: 8-10 mM  → Can neutralize ROS surge
Cancer Cell:       GSH Pool: 2-4 mM   → Overwhelmed by oxidative stress
```

### 3. Mitochondrial Reserve Capacity

The ability to maintain ATP production under stress:
- **Healthy cells**: High reserve capacity, can compensate
- **Cancer cells**: Operating near maximum, no buffer

## Mathematical Framework

The model uses ordinary differential equations (ODEs) to simulate:

```python
# Core state variables
state[0] = Mitochondrial Membrane Potential (Ψ)
state[1] = Apoptotic Factors (Cytochrome C)
state[2] = ROS Levels
```

### Critical Thresholds

| Parameter | Healthy Cell | Cancer Cell |
|-----------|--------------|-------------|
| **GSH Scavenging Rate** | 0.5 s⁻¹ | 0.05 s⁻¹ |
| **Respiratory Capacity** | High | Low |
| **Death Threshold (Ψ)** | 0.5 V | 0.5 V |

## The "Path to Hope"

> *"The Path to Hope lies not in avoiding the hit, but in the cell's capacity to absorb the resulting punch."*

This reframes CBD's mechanism from **precision targeting** to **metabolic stress testing**:

- **Robust cells**: Weather the storm
- **Fragile cells**: Collapse under pressure

## Falsifiable Predictions

### H1: Universal VDAC Engagement
**IF** CBD is administered at >10 µM, **THEN** VDAC1-mediated conductance increases across both healthy and cancer cells.

**Experimental Test**: Patch-clamp electrophysiology on isolated mitochondria

### H2: The VDAC2 "Canary" Effect
**IF** CBD binds VDAC2 and displaces pro-apoptotic BAK, **THEN** survival is contingent on the cell's ability to scavenge the resulting ROS.

**Experimental Test**: BAK immunoprecipitation + ROS measurement

### H3: Nutri-Pharmacological Rescue
**IF** vulnerable cells are pre-treated with GSH precursors (e.g., N-acetylcysteine), **THEN** the CBD-induced cytotoxicity is attenuated.

**Experimental Test**: Cell viability assays with/without NAC pre-treatment

## Clinical Translation

### Risk Stratification

Potential biomarkers for "Good Scavengers" vs "Poor Scavengers":

1. **Baseline GSH levels** (blood test)
2. **Liver function markers** (ALT, AST, GGT)
3. **Mitochondrial function tests** (lactate/pyruvate ratio)

### Therapeutic Windows

```
Low Risk (Good Scavengers):     Can tolerate 20-40 µM CBD
Moderate Risk:                  10-20 µM with monitoring
High Risk (Poor Scavengers):    <10 µM or avoid
```

## Related Pages

- [[Computational Validation|Computational-Validation]] - IRIS Gate Evo results
- [[Key Findings|Key-Findings]] - Summary of discoveries
- [[Simulation Guide|Simulation-Guide]] - Run the model yourself

---

[[← Back to Home|Home]]