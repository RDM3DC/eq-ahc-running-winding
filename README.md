# AHC Running Winding + Parity

**ID:** `eq-ahc-running-winding`  
**Tier:** derived  
**Score:** 79  
**Units:** OK  
**Theory:** PASS  

## Equation

$$
w_k=\mathrm{round}\!\Big(\frac{\theta_{R,k}-\theta_{R,0}}{2\pi}\Big),\qquad b_k=(-1)^{w_k}
$$

## Description

Live winding number and parity from the lifted-phase trajectory. w_k counts total accumulated windings; b_k = (-1)^w_k gives the sheet parity at each step.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
