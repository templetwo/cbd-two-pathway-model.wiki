# Getting Started

## Quick Start Guide

This guide will help you get the CBD Two-Pathway Model up and running on your local machine.

## Prerequisites

### Required Software

- **Python 3.8+**
- **pip** (Python package manager)
- **git** (for cloning the repository)

### Required Python Packages

```bash
pip install numpy matplotlib scipy
```

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/templetwo/cbd-two-pathway-model.git
cd cbd-two-pathway-model
```

### Step 2: Verify Installation

```bash
python --version  # Should show 3.8 or higher
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**Note**: If `requirements.txt` doesn't exist, manually install:

```bash
pip install numpy==1.24.0 matplotlib==3.7.0 scipy==1.10.0
```

## Running Your First Simulation

### The "Honest" Model (V4)

This is the latest, most accurate simulation demonstrating the Bioenergetic Resilience paradigm.

```bash
cd simulation
python simulation_v4_honest.py
```

### Expected Output

You should see:
1. **Console output** showing simulation progress
2. **A PNG file** generated: `v4_honest_resilience.png`
3. **Terminal summary** of results

### Interpreting Results

The simulation generates 4 subplots:

#### Healthy Cell (Top)
- **Left**: Membrane Potential (Ψ) - Should stay above death threshold
- **Right**: ROS Levels - Transient spike, then recovery

#### Cancer Cell (Bottom)
- **Left**: Membrane Potential - Collapses below threshold
- **Right**: ROS Levels - Sustained elevation leading to death

## Customizing Parameters

### Edit the Simulation

Open `simulation_v4_honest.py` in your favorite editor:

```python
# Key parameters to modify
Kd_VDAC = 11.0          # CBD-VDAC binding affinity (µM)
EC50_TRPV1 = 3.5        # TRPV1 activation threshold (µM)

# GSH scavenging capacity (adjust for different cell types)
healthy_gsh_rate = 0.5  # High capacity
cancer_gsh_rate = 0.05  # Low capacity
```

### Run Custom Scenarios

```python
# Test different CBD doses
cbd_concentration = 40.0  # µM (supratherapeutic)

# Test with GSH supplementation
initial_gsh_healthy = 12.0  # Boosted GSH
initial_gsh_cancer = 3.0    # Slightly elevated
```

## Repository Structure

```
cbd-two-pathway-model/
├── README.md                    # Project overview
├── LICENSE                      # MIT License
├── CITATION.cff                 # Citation metadata
├── paper/                       # Manuscripts and documentation
│   ├── The-Dual-Pathway-Mechanism.pdf
│   ├── CBD_Resilience_Manuscript.md
│   └── manuscript.tex
├── figures/                     # Generated visualizations
│   ├── diagram1_dual_pathway.png
│   ├── diagram2_stress_test.png
│   ├── diagram3_dose_affinity.png
│   ├── diagram4_proposed_experiment.png
│   └── v4_honest_resilience.png
└── simulation/                  # Python simulation scripts
    ├── simulation_v1.py
    ├── simulation_v2.py
    ├── simulation_v3.py
    └── simulation_v4_honest.py      ← Start here!
```

## Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'numpy'"

**Solution**:
```bash
pip install numpy matplotlib scipy
```

### Issue: "Permission denied" when running script

**Solution**:
```bash
chmod +x simulation/simulation_v4_honest.py
```

### Issue: Plot doesn't display

**Solution**: Add this to the end of the script:
```python
import matplotlib.pyplot as plt
plt.show()  # Force display
```

## Next Steps

- Read [[Theory Overview|Theory-Overview]] to understand the science
- Explore [[Simulation Guide|Simulation-Guide]] for advanced usage
- Check out [[Key Findings|Key-Findings]] for research highlights
- Review [[Computational Validation|Computational-Validation]] for IRIS Gate results

## Need Help?

Open an [Issue](https://github.com/templetwo/cbd-two-pathway-model/issues) on GitHub or contact:

Anthony J. Vasquez Sr.  
Delaware Valley University  
Temple of Two Research Group

---

[[← Back to Home|Home]]