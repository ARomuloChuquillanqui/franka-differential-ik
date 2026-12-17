# Differential Inverse Kinematics of the Franka Emika Panda

Numerical modeling of the differential kinematics of the **Franka Emika Panda** (7-DoF redundant manipulator) for a pick-and-place task: comparison of Jacobian inversion methods and numerical integrators.

> Research article and poster for **Numerical Methods (CC2104)**, Universidad de Ingeniería y Tecnología (UTEC), Lima, Peru — 2026-2.

📄 [Article (PDF)](docs/article.pdf) · 🖼️ [Poster (PDF)](docs/poster.pdf) · 🌐 [Project page](https://aromulochuquillanqui.github.io/projects/4_franka_ik/)

## Question

For a redundant robot, what matters more for accuracy: **how the Jacobian is inverted** or **how the joint velocities are integrated**?

The control law (open loop) is

```
qdot = J_DLS * v_d(t) + (I - J_DLS * J) * k_rest * (q_rest - q)
```

where `J_DLS` is the damped least-squares inverse of the Jacobian and the second term is a secondary task in the null space.

## Method

- Forward kinematics and Jacobian from **elementary transformations (ETS)**, validated against MATLAB's Robotics System Toolbox.
- Inversions: **Moore–Penrose pseudoinverse** and **damped least squares (DLS)**.
- Integrators: **Euler**, **Runge–Kutta 4 (RK4)** and **Adams–Bashforth–Moulton (ABM)**, plus an optional per-sample **Newton–Raphson** correction.
- Parameters varied: damping λ, time step h, joint configuration and null-space gain k_rest.

## Main results

- The model reproduced the reference kinematics with differences of about 1e-12 m.
- Measured convergence orders: 1 (Euler), 4 (RK4) and about 3 (ABM).
- With RK4 and ABM, the Cartesian error depended on the **damping and the null-space leakage**, not on the step size. With λ = 0.05 the grasp failed in every configuration.
- The Newton correction reduced the tool error to about 1e-8 m.

| Drift vs. step size | Drift vs. computation time |
| :---: | :---: |
| ![drift vs step](docs/figures/franka_drift_step.png) | ![drift vs time](docs/figures/franka_drift_time.png) |

![singularity test](docs/figures/franka_singularity.png)

## Repository structure

```
src/
├── parametros.mlx            shared constants (geometry, tolerances, test cases)
├── main_pick_place.mlx       experiment 1: pick-and-place task, integrator comparison
├── main_singularidades.mlx   experiment 2: singularities, pseudoinverse vs. DLS
└── main_espaciovacio.mlx     experiment 3: null-space motion (k_rest, λ, h)
docs/
├── article.pdf
├── poster.pdf
└── figures/
```

## How to run

1. Open the `src/` folder in **MATLAB** (live scripts, `.mlx`).
2. Run any `main_*.mlx`; each one calls `parametros` first.
3. The model only needs base MATLAB. `main_pick_place.mlx` uses the **Robotics System Toolbox** (`loadrobot`) to validate the model and animate the robot; set `DO_VALID = false` and `DO_ANIM = false` to skip it.

## Authors

Stephano Luque Bresciani · Nelly Abigail Huaman Diaz · Franco Luciano Marcelo Carrasco Abarca · Abel Romulo Chuquillanqui Maraví

Advisors: Patricia Reynoso Quispe, Dan Oneill Arie Aguilar Palomino — UTEC.
