# Théophile Faure

**Research-oriented computer scientist** focusing on **quantum compilation**, **machine learning**, and **low-level algorithmic optimization**.

I work primarily in **C/C++** and **Python**, combining mathematical foundations with hardware-aware engineering. My projects sit at the intersection of theoretical algorithms and bare-metal performance — from quantum circuit optimization and information-theoretic solvers to hand-coded neural heuristics and real-time physical simulations.

---

## Research Interests

- **Quantum Computing:** Hardware-aware compilation, topology constraints, qubit mapping & routing, ZX-calculus circuit optimization.
- **Artificial Intelligence & Game Theory:** Game-tree search, neural evaluation heuristics, combinatorial game AI.
- **Algorithms, Simulation & Systems:** Information theory, collective motion / multi-agent simulation, low-level performance engineering (C/C++, Intel x86 Assembly).

---

## Selected Projects

### 1. FYCH — Hardware-Aware Quantum Compiler
*Python · Year-long team research project (PSC, team of 4) · Supervised by Thomas Ayral* · [Repository](https://github.com/TOMgrec/FYCH)

Built **FYCH**, a modular, hardware-aware quantum compiler implementing gate decomposition, qubit mapping and routing, and ZX-calculus simplification.
- Reduced **CX gate count by ~10%** compared to Qiskit across the full pipeline (at the cost of higher compilation runtime).
- Focused on **hardware topology constraints**, designing **DIST**, a new routing/mapping algorithm achieving a **500× speedup** over HAIL while maintaining comparable compilation performance.

---

### 2. AIthello — Othello AI with Hand-Coded Neural Heuristic
*C++ / C* · [Repository](https://github.com/TOMgrec/AIthello)

Experimental platform for designing and evaluating Othello-playing AI agents combining **game-tree search** with machine learning.
- Features an evaluation heuristic powered by a **hand-coded neural network** implemented from scratch (without external ML frameworks), providing full low-level control over memory layout and inference overhead during search.

---

### 3. Mastermind Solver — Information-Theoretic Strategy Generator
*C* · [Repository](https://github.com/TOMgrec/Mastermind-Solver)

Exact solver that generates an optimal decision strategy to break any Mastermind code in the minimum number of turns.
- Formulates move selection via **information theory**, choosing at every step the query that maximizes **Shannon information gain** over the remaining candidate space.

---

### 4. FBVaS — Realistic Fish School Simulation & 3D Visualization
*Real-time 3D Simulation & Rendering · Team project with Thomas Marucheau de Chanaud* · [Repository](https://github.com/TOMgrec/FBVaS)

Real-time 3D simulation and physically inspired visualization of fish schooling behavior in an underwater environment.
- **Collective Dynamics & Avoidance:** Multi-agent flocking model governed by tunable **repulsion, alignment, and attraction** rules, physical constraints (**weight, drag, maximum speed**, stochasticity), and 3D **terrain and obstacle avoidance** (seabed and shipwrecks).
- **Underwater Light Simulation:** Realistic underwater optics including water-surface refraction (Snell's window), depth-dependent water fog and light attenuation, and a configurable lighting model (ambient, diffuse, specular).
- **Interactive Exploration:** Real-time control interface allowing live tuning of both behavioral physics and rendering parameters.

---

## Technical Stack

| Area | Details |
| :--- | :--- |
| **Languages** | C, C++, Python, Intel x86 Assembly, Java |
| **Domains** | Quantum Compilation, Machine Learning, Applied & Fundamental Mathematics, Game-Tree Search, Physical Simulation |
| **Systems & Tools** | Low-level Optimization, Reverse Engineering, Git, SFML, CLion, Visual Studio |

---

## Research Philosophy

- **First-principles implementation:** Rebuilding core systems from scratch (compilers, neural networks, exact solvers, simulations) to master their mathematical and computational bottlenecks.
- **Hardware-aware engineering:** Designing algorithms close to underlying physical and architectural constraints — from classical CPU/memory budgets to quantum qubit topologies.
- **Open science:** Sharing clean, reproducible code and experimental results.
