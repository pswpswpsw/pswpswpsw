I am an Assistant Professor in the [Department of Mechanical, Aerospace, and Nuclear Engineering](https://mane.rpi.edu/) at [Rensselaer Polytechnic Institute](https://www.rpi.edu/), where I lead the [**Computational Scientific Machine Learning (CSML) Lab**](https://github.com/csml-rpi). I am also affiliated with the [Rensselaer–IBM Artificial Intelligence Research Collaboration](https://airc.rpi.edu/people/faculty).

My group develops numerical and machine learning methods for prediction, inverse problems, and control in complex physical systems. Fluid dynamics is a central application, from modeling turbulence to developing AI tools that help researchers run and evaluate simulations.

## Research Directions

- **Scientific machine learning for physical systems.** We combine governing equations and data to build models for simulation and inference. Our work includes physics-informed learning, neural operators, and data-driven turbulence closures.
- **Dynamical systems and reduced-order modeling.** We use Koopman methods to identify, predict, and control nonlinear dynamics. We develop compact representations of spatiotemporal fields for modeling large-scale systems.
- **AI for scientific computing.** We build agents and fine-tune language models for scientific simulation. Our work in computational fluid dynamics (CFD) spans OpenFOAM case setup, study design, and analysis. We develop benchmarks for scientific task formulation and simulation, and explore scientific foundation models.

## Research Software, Benchmarks, and Data

### AI for Scientific Computing

- [**Foam-Agent**](https://github.com/csml-rpi/Foam-Agent) — AI agents for setting up and running OpenFOAM simulations
- [**FoamGPT**](https://github.com/csml-rpi/FoamGPT) — fine-tuning open-weight language models for OpenFOAM workflows
- [**AI-CFD-Scientist**](https://github.com/csml-rpi/AI-CFD-Scientist) — agent-based workflows for designing, running, and analyzing CFD studies

### Benchmarks and Datasets

- [**CFDLLMBench**](https://github.com/NLR-Theseus/cfdllmbench) — benchmarks for CFD knowledge, numerical reasoning, and OpenFOAM workflows
- [**SciConvBench**](https://github.com/csml-rpi/SciConvBench) — evaluates how well language models clarify ambiguous or inconsistent computational science tasks
- [**DiagramBank**](https://github.com/csml-rpi/DiagramBank) — dataset of scientific schematics paired with figure and paper context

### Dynamical Systems and Model Reduction

- [**PyKoopman**](https://github.com/dynamicslab/pykoopman) — Python library for data-driven Koopman operator learning
- [**NIF**](https://github.com/pswpswpsw/nif) — neural implicit representations for mesh-agnostic reduced-order modeling
- [**stirk**](https://github.com/csml-rpi/stirk) — research code for noise-robust Koopman learning and control
- [**Deep Autoencoder with SVD Convergence**](https://github.com/csml-rpi/deep-ae-with-svd-convergence) — hybrid autoencoders for dimensionality reduction of simulation data

## Selected Papers

[Full publication list](https://www.shaowupan.com/projects.html)

<details>
<summary>Browse selected papers by topic</summary>

### CFD, Turbulence, and Data-Driven Closures

- [Combustion Heat-Release Effects on Supersonic Compressible Turbulent Boundary Layers](https://doi.org/10.2514/1.J053585)
- [The role of bulk viscosity on the decay of compressible, homogeneous, isotropic turbulence](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/role-of-bulk-viscosity-on-the-decay-of-compressible-homogeneous-isotropic-turbulence/96619135BA0A3ACB20EAC44ADF8261D1)
- [Data-driven Discovery of Closure Models](https://arxiv.org/abs/1803.09318)
- [Prediction of Aerodynamic Flow Fields Using Convolutional Neural Networks](https://link.springer.com/article/10.1007/s00466-019-01740-0)

### Koopman Dynamics and Nonlinear Systems

- [Long-time predictive modeling of nonlinear dynamical systems using neural networks](https://arxiv.org/abs/1805.12547)
- [Physics-Informed Probabilistic Learning of Linear Embeddings of Non-linear Dynamics With Guaranteed Stability](https://arxiv.org/abs/1906.03663)
- [On the Structure of Time-delay Embedding in Linear Models of Non-linear Dynamical Systems](https://arxiv.org/abs/1902.05198)
- [Sparsity-promoting algorithms for the discovery of informative Koopman-invariant subspaces](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/sparsitypromoting-algorithms-for-the-discovery-of-informative-koopmaninvariant-subspaces/F52F03ED181023369A661EF09B57281A)
- [On the lifting and reconstruction of nonlinear systems with multiple invariant sets](https://link.springer.com/article/10.1007/s11071-024-09581-0)
- [Learning Noise-Robust Stable Koopman Operator for Control With Hankel DMD](https://arxiv.org/abs/2408.06607)
- [PyKoopman: A Python Package for Data-Driven Approximation of the Koopman Operator](https://joss.theoj.org/papers/10.21105/joss.05881)

### Physics-Informed Learning, Neural Representations, and Operator Learning

- [Surrogate Modeling for Fluid Flows Based on Physics-Constrained Deep Learning Without Simulation Data](https://arxiv.org/abs/1906.02382)
- [Stiff-PINN: Physics-Informed Neural Network for Stiff Chemical Kinetics](https://arxiv.org/abs/2011.04520)
- [Particle reconstruction of volumetric particle image velocimetry with strategy of machine learning](https://link.springer.com/article/10.1186/s42774-021-00087-6)
- [Neural Implicit Flow: a mesh-agnostic dimensionality reduction paradigm of spatio-temporal data](https://arxiv.org/abs/2204.03216)
- [Grad–Shafranov equilibria via data-free physics informed neural networks](https://arxiv.org/abs/2311.13491)
- [Surrogate modeling of heat transfer under flow fluctuation conditions using Fourier Basis-Deep Operator Network with uncertainty quantification](https://www.sciencedirect.com/science/article/abs/pii/S0149197025002938)
- [Characterization of DeepONet Performance for Neutron Transport Modeling](https://doi.org/10.1080/00295639.2025.2586955)

### Reduced-Order Modeling and Scientific Computing
- [Neural Implicit Flow: a mesh-agnostic dimensionality reduction paradigm of spatio-temporal data](https://arxiv.org/abs/2204.03216)
- [Beyond the Kolmogorov Barrier: A Learnable Weighted Hybrid Autoencoder for Model Order Reduction](https://arxiv.org/abs/2410.18148)

### AI Agents for Scientific Computing

- [Foam-Agent: Towards Automated Intelligent CFD Workflows](https://arxiv.org/abs/2505.04997)
- [FoamGPT: Fine-Tuning Large Language Model for Agentic Automation of CFD Simulations with OpenFOAM](https://ml4physicalsciences.github.io/2025/files/NeurIPS_ML4PS_2025_271.pdf)
- [Code2MCP: Transforming Code Repositories into MCP Services](https://arxiv.org/abs/2509.05941)

</details>
