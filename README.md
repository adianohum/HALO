# HALO: Hybrid Algorithms Learning on Orbits

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework](https://img.shields.io/badge/Powered%20by-PennyLane-yellow)](https://pennylane.ai/)
[![Framework](https://img.shields.io/badge/Powered%20by-Scikit--Learn-orange)](https://scikit-learn.org/)

This repository contains the official implementation of the **HALO** protocol, a Quantum Federated Learning (QFL) architecture designed to balance Differential Privacy ($\epsilon$-DP) and convergence stability in resource-constrained environments (NISQ era).

## 📌 Overview

Traditional Federated Learning models suffer from severe performance degradation when strict Differential Privacy (DP) noise is applied to their gradients. **HALO** addresses this instability by exploiting the periodic nature of Variational Quantum Circuits (VQCs).

Key features of this implementation:
1. **Geometric Saturation:** Utilizes angular parameters (Bloch sphere rotations) to naturally absorb Laplacian noise, preventing the gradient explosion seen in classical Euclidean spaces.
2. **Federated Learning Loop:** Simulates a distributed environment using a FedAvg-style aggregation.
3. **Privacy vs. Utility Evaluation:** Includes built-in Membership Inference Attack (MIA) vulnerability scoring alongside standard accuracy metrics.
4. **NISQ-Aware:** Compresses input features (64 pixels to 2 PCA coordinates) to operate efficiently on a 2-qubit architecture.

## 🚀 Repository Structure

```text
HALO/
├── figures/                # Project visualizations and plots
│   ├── dataset_viz.png     # Raw pixels vs PCA latent space
│   ├── results_main.png    # Accuracy & MIA bars, CDF distributions
│   └── decision_boundary.png # Classical vs Quantum boundaries
├── halo_def.py             # Main simulation script (Training, DP, MIA)
├── LICENSE                 # MIT License
└── README.md               # This documentation

🛠️ Installation & Setup
Ensure you have Python 3.8+ installed. It is recommended to use a virtual environment.

# Clone the repository
git clone [https://github.com/adianohum/HALO.git](https://github.com/adianohum/HALO.git)
cd HALO

# Install required dependencies
pip install pennylane scikit-learn matplotlib numpy

💻 UsageTo run the full simulation, which compares a Classical Neural Network against the Quantum Model (VQC) across different privacy budgets ($\epsilon$), simply execute:

python halo_def.py

What the script does:Loads and preprocesses the Digits dataset (binary classification 0 vs 1).Runs a Federated Learning loop for both Classical and Quantum models.Applies Laplacian noise based on the privacy budgets [0.5, 1.0, 2.0, 3.0, 10.0, inf].Evaluates test accuracy and Membership Inference Attack (MIA) success rate.Generates comprehensive summary plots (Bar charts and Empirical CDFs).📊 Key ResultsUnder strict privacy constraints ($\epsilon = 2.0$), the classical model exhibits high variance and instability. In contrast, HALO maintains deterministic convergence. Both models respect the privacy threshold, but the quantum approach retains a significantly higher utility curve.🔗 CitationIf you use this code in your research, please cite:

@inproceedings{Maia2026halo,
  title={HALO: Hybrid Algorithms Learning on Orbits for Privacy-Preserving Federated Learning},
  author={Adriano Maia and Maycon Peixoto and QTUM UFBA},
  booktitle={Anais do Simpósio Brasileiro de Redes de Computadores e Sistemas Distribuídos (SBRC)},
  year={2026}
}
