
# Clay Navier–Stokes Periodic Pressure-Removal Equivalence (Lean 4)

A self-contained, zero-`sorry`, zero-custom-axiom Lean 4 (`v4.19.0` / Mathlib `v4.19.0`) formalization bridging the Clay Mathematics Institute's periodic-velocity formulation of the 3D incompressible Navier–Stokes equations (Statement B, which permits an arbitrary smooth non-periodic pressure $p$) to the strictly periodic-pressure formulation ($\pi$) via an accelerating Galilean frame transformation.

## Why This Exists
In periodic 3D Navier–Stokes formalizations on the unit three-torus $\mathbb{T}^3 = \mathbb{R}^3 / \mathbb{Z}^3$, Clay's official statement requires $\mathbb{Z}^3$-periodic velocity $u(t,x)$ and smooth pressure $p(t,x)$—allowing a spatially constant harmonic pressure gradient $c(t)$ via Hodge decomposition:
$$\nabla p(t,x) = \nabla \pi(t,x) + c(t), \qquad m'(t) = -c(t)$$
where $\pi$ is $\mathbb{Z}^3$-periodic and $m(t) = \int_{\mathbb{T}^3} u(t,x)\,dx$ is the spatial mean velocity.

This repository provides the machine-checked differential calculus bridge showing that shifting into an accelerating comoving frame eliminates $c(t)$ while preserving initial data, lattice periodicity, incompressibility, and vorticity.

## Main Theorem (`ClayPressureBridge.lean`)
Given $C^2$-smooth fields $u, \pi$ ($\mathbb{Z}^3$-periodic in space) and a $C^2$-smooth shift $a : \mathbb{R} \to \mathbb{R}^3$ satisfying $a(0) = 0$, $a'(0) = 0$, and $a''(t) = -c(t)$, define:
$$v(t,x) := u\bigl(t, x + a(t)\bigr) - a'(t), \qquad q(t,x) := \pi\bigl(t, x + a(t)\bigr)$$

`ClayNavierStokesBridge.clay_pressure_removal_equivalence` formally proves:
1. **Initial Data Preservation:** $v(0,x) = u(0,x)$ for all $x \in \mathbb{R}^3$.
2. **Lattice Periodicity:** Both $v$ and $q$ remain $\mathbb{Z}^3$-periodic in space.
3. **Differential Invariance:** Spatial Fréchet derivative, divergence ($\nabla \cdot v$), vector Laplacian ($\Delta v$), and 3D vorticity ($\nabla \times v$) are preserved up to spatial translation $x \mapsto x + a(t)$.
4. **PDE Equivalence:** If $u$ solves $\partial_t u + (u \cdot \nabla)u = \nu \Delta u - (\nabla \pi + c(t))$, then $v$ solves the unforced Navier–Stokes equations with strictly periodic pressure $q$:
   $$\partial_t v + (v \cdot \nabla)v = \nu \Delta v - \nabla q$$

## Scope & Explicit Hypotheses
* The Hodge decomposition $\nabla p = \nabla \pi + c(t)$ and mean-flow identity $m'(t) = -c(t)$ are taken as explicit input hypotheses to the coordinate transformation so the calculus bridge can be imported directly into existing periodic-box formalizations.
* **Extended Exploratory File (`SRGFT_Complete.lean`):** Also included in this repository is a four-module exploratory Lean 4 file combining this pressure bridge with cubic-vs-quadratic ODE damping barriers and hydrostatic halo profile derivations.

## Verification Status
* **Toolchain:** Lean `4.19.0` + Mathlib `v4.19.0` (`-DwarningAsError=true`)
* **Completeness:** `0` `sorry` placeholders
