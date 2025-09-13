# Monte Carlo Simulation of Lattice φ⁴ Field Theory

This project implements a **lattice discretization of scalar φ⁴ quantum field theory** in one dimension and studies its dynamics using **Metropolis Monte Carlo sampling**. From ensembles of lattice field configurations, we compute two-point correlation functions and extract the **effective particle mass**.  

The project demonstrates how **path integrals, lattice methods, and stochastic sampling** are used in modern theoretical and computational physics, providing a simplified but realistic example of techniques also applied in **lattice QCD** and high-energy physics research.

---

## ✨ Features
- Discretized φ⁴ field theory on a 1D lattice  
- Metropolis algorithm for generating field configurations  
- Measurement of:  
  - Field expectation value ⟨φ⟩  
  - Two-point correlation function C(t)  
  - Effective mass from exponential decay of C(t)  
- Visualization of simulation results (thermalization, correlation decay, mass fit)  

---

## 📜 Physics Background
The Euclidean action on a 1D lattice is given by:

\[
S[\phi] = \sum_x \left[ \tfrac{1}{2}(\phi(x+1)-\phi(x))^2 + \tfrac{1}{2} m^2 \phi(x)^2 + \lambda \phi(x)^4 \right]
\]

Field configurations are sampled with probability:

\[
P[\phi] \propto e^{-S[\phi]}
\]

The two-point correlation function,

\[
C(t) = \langle \phi(x)\phi(x+t) \rangle,
\]

decays exponentially at large t, from which we can extract the effective mass:

\[
C(t) \sim e^{-m_{\text{eff}}t}.
\]

---

## 🖥️ Installation & Requirements
Clone the repository and install dependencies:

```bash
git clone <your_repo_url>
cd lattice-phi4-simulation
conda env create -f environment.yml   # or use pip install -r requirements.txt
conda activate phi4
```

**Dependencies:**  
- Python 3.9+  
- NumPy  
- Matplotlib  
- SciPy  

---

## ▶️ Running the Simulation
Open the Jupyter notebook:

```bash
jupyter notebook "Lattice φ⁴ Simulation.ipynb"
```

Inside, run all cells to:
1. Generate Monte Carlo field configurations  
2. Compute correlation functions  
3. Fit exponential decay to extract the effective mass  

---

## 📊 Example Results
- **Thermalization of field average** ⟨φ⟩  
- **Two-point correlator** C(t), plotted in linear and log scale  
- **Effective mass fit** from exponential decay of C(t)  

Example plot (log-scale correlator with fit):  

*(You can add your plot PNG here once saved.)*

---

## 🚀 Possible Extensions
- Use local ΔS updates for efficiency  
- Implement Hybrid Monte Carlo (HMC)  
- Study finite-size scaling and phase transitions  
- Extend to 2D/3D lattices  

---

## 📚 References
- M. Creutz, *Quarks, Gluons and Lattices* (1983)  
- C. Gattringer & C. Lang, *Quantum Chromodynamics on the Lattice* (2010)  
- Montvay & Münster, *Quantum Fields on a Lattice* (1994)  

---

## ✍️ Author
Project by **Prakhar Mathur**  
As part of portfolio preparation for research positions in theoretical and computational physics.
