# N-Body Orbital & Gravitational Simulation

A numerical N-body simulation in Python (`NumPy`, `Matplotlib`) modelling coupled Newtonian gravitational dynamics, orbital stability, and multi-body trajectories across single-planet, two-planet, hierarchical planet–moon–star, and binary-star systems.

## 3-Body Hierarchical System: Star, Planet & Moon

![Star, Planet, and Moon Orbital Animation](results/sun_planet_moon.gif)

*3-year numerical integration of a hierarchical three-body system ($M_{\text{star}} = 1.5 \times 10^{30}\text{ kg}$, $M_{\text{planet}} = 1.5 \times 10^{28}\text{ kg}$, $M_{\text{moon}} = 8.2 \times 10^{22}\text{ kg}$, timestep $\Delta t = 10^{-3}\text{ yr}$), illustrating the epicyclic lunar orbit superimposed on the primary planetary trajectory.*

---

## Simulated Physical Systems & Investigations

1. **Two-Body Central Force Benchmark & Parameter Sensitivity:**
   - Integrates coupled Cartesian equations of motion $\ddot{\mathbf{r}}_i = \sum_{j \neq i} G m_j (\mathbf{r}_j - \mathbf{r}_i) / \vert{}\mathbf{r}_j - \mathbf{r}_i\vert{}^3$ from first principles.
   - Analyses how variations in central stellar mass $M$, initial orbital radius $r_0$, tangential velocity $v_0$, and integration step $\Delta t$ govern circular, eccentric, and hyperbolic escape trajectories.
2. **Non-Interacting vs. Gravitationally Coupled Two-Planet Systems:**
   - Isolates mutual planetary perturbations ($\mathbf{F}_{AB}$) to demonstrate orbital resonance, close-encounter gravitational slingshots, and mass-ratio-dependent trajectory destabilisation.
3. **Hierarchical 3-Body System (Star–Planet–Moon):**
   - Tunes initial tangential velocities and orbital separations within the planet's Hill sphere to maintain a bound lunar satellite over multiple solar revolutions.
4. **Restricted Three-Body Binary Star Dynamics:**
   - Models a test planet moving in the superposition field of two fixed stars ($M_1 = 0.4 \times 10^{30}\text{ kg}$, $M_2 = 1.0 \times 10^{30}\text{ kg}$), exploring figure-of-eight transfer orbits and chaotic sensitivity to initial conditions.

---

## Repository Structure

```text
N-Body-Orbital-Simulation/
├── n_body_simulation.ipynb   # Equations of motion, multi-body experiments & animation pipeline
├── results/
│   └── sun_planet_moon.gif   # Animated 3-body Star–Planet–Moon trajectory
├── requirements.txt          # Python dependencies (numpy, matplotlib, pillow)
└── README.md
