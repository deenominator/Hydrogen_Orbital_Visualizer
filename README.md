# Hydrogen Orbital Visualizer — 3D Quantum Probability Cloud

An interactive 3D visualization tool for exploring **hydrogen-like atomic orbitals** using real spherical harmonics and radial probability distributions.  
Built entirely with **JavaScript, Three.js, and TailwindCSS**, this project simulates the probability density cloud of an electron based on quantum numbers **n**, **l**, and **m**.

## **Live Site:**  
https://deenominator.github.io/Hydrogen_Orbital_Visualizer/

---

## Features

-  **Real-time UI Controls**
  - Select Principal Quantum Number (**n**)
  - Angular Momentum Quantum Number (**l**)
  - Magnetic Quantum Number (**m**)

-  **3D Interactive Rendering**
  - Rotate orbitals with mouse (OrbitControls)
  - Smooth point-cloud rendering
  - Additive blending for glowing effect
  - Auto-coloring based on probability density

-  **Physics & Math Accurate**
  - Probability density uses:
    - Radial probability distribution R(n, l)
    - Angular distribution from spherical harmonics Y(l, m)
  - Supports s, p, d, and limited f-like functions

-  **Optimized Rendering**
  - 100,000+ points with Monte-Carlo rejection sampling
  - Dynamic color mapping from low→high density

---

##  Quantum Mechanics Behind It

For a hydrogen-like atom, the electron probability is:
P(r, θ, φ) = |ψ(n, l, m)(r, θ, φ)|²
= R(n, l, r)² × Y(l, m, θ, φ)²

- **Radial Part R(n, l, r):**  
  Approximated using simplified hydrogenic wavefunctions with exponential decay.

- **Angular Part Y(l, m, θ, φ):**  
  Uses real-valued spherical harmonics to generate:
  - s orbital (sphere)
  - px, py, pz orbitals (dumbbells)
  - d orbitals (clover and donut shapes)
  - partial support for f-like structures

- **Sampling:**  
  Points are randomly generated and accepted based on probability density ("Monte-Carlo rejection sampling").

---

## Tech Stack

| Library/Framework | Purpose |
|------------------|---------|
| **HTML5** | Base UI structure |
| **TailwindCSS** | Styling and layout |
| **JavaScript (ES6)** | Logic + Quantum functions |
| **Three.js** | Rendering engine |
| **OrbitControls** | Camera rotation |
| **WebGL** | Hardware-accelerated rendering |

---

## Project Structure
/
├── index.html # Main application
├── tailwind (CDN) # Styling
├── three.js (CDN) # WebGL rendering
└── OrbitControls.js (CDN) # Mouse interaction


Everything is inside **index.html**, including:
- UI controls
- Quantum math functions
- Rendering logic
- Three.js scene setup
- Animation loop

---

## Running the Project Locally

No installation is required.

1. Download or clone the repo:
   ```bash
   git clone https://github.com/deenominator/Hydrogen_Orbital_Visualizer.git


<img width="1365" height="438" alt="image" src="https://github.com/user-attachments/assets/5394e69a-dfb8-4c6d-9540-f9f5ae904741" />

<img width="1344" height="526" alt="image" src="https://github.com/user-attachments/assets/fb0ceea9-f912-4b7d-970a-f97bb9469a72" />

<img width="1348" height="597" alt="image" src="https://github.com/user-attachments/assets/60f313fb-a6ca-449d-9fbc-d5fbef545e35" />
