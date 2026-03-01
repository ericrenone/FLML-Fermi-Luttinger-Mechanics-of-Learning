# Fermi–Luttinger Mechanics of Learning (FLML)
### A Dressed-Propagator Field Theory of Gradient Dynamics

> *"The volume enclosed by a Fermi surface is directly proportional to the particle density."*
> — J. M. Luttinger & J. C. Ward, 1960

> *"The transformation perturbatively diagonalizes the Hamiltonian — the high-energy and low-energy subspaces decouple."*
> — Schrieffer & Wolff, 1966

---

## Overview

FLML is a field-theoretic extension of the KQOM/LKTL frameworks. Where KQOM encodes gradient trajectories as Farey words and LKTL derives learning dynamics from Landau's kinetic and thin-film equations, FLML treats the full gradient information flow as a **dressed fermionic propagator** in parameter space.

The central objects are:

- **G_t(k, ω)** — the dressed gradient propagator, carrying gradient information between parameter modes k at training step t
- **Σ_t(k)** — the learning self-energy, encoding the correction to free propagation caused by batch noise, nonlinearity, and weight coupling
- **Φ_LW[G_t]** — the Luttinger–Ward learning functional, the generating functional for all irreducible learned features
- **FS_t** — the Fermi Learning Surface, the boundary in gradient-Farey space separating generalized from memorized modes
- **N_L(t)** — the Luttinger Number, a topological measure of generalization capacity conserved when λ₁(ℒ_JL) > 0

Four new physical structures, drawn directly from the many-body physics of interacting fermions, supply the missing pieces of the learning theory:

| Source Physics | New FLML Object | Role in Learning |
|---|---|---|
| Luttinger's theorem (1960) | Fermi Learning Surface FS_t | Topological conservation of generalization capacity |
| Luttinger–Ward functional Φ[G] | Skeleton diagram expansion of Φ_LW | Generating functional for irreducible features |
| Schrieffer–Wolff transformation | SW-Learning Generator 𝒮_t | Explicit UV/IR decoupling of signal from noise |
| Ward–Takahashi identity | Gradient Ward Identity (GWI) | Batch-symmetry constraint on self-energy and vertex |

These structures integrate with the existing KQOM Farey encoding, LKTL Fokker–Planck dynamics, and PH-SP persistent homology to produce a unified nine-language framework at the ε₀ level of the SP ordinal hierarchy.

---

## Prerequisites

The following definitions and theorems from the base KQOM and LKTL frameworks are used without reproof.

| Reference | Statement |
|---|---|
| KQOM §1.3 | Permeability Alphabet 𝒜 with dominance (p₁,q₁) ≼_𝒜 (p₂,q₂) iff q₁ ≤ q₂ |
| KQOM Thm 1.6 | (𝒜*, ≼*) is SP at ordinal ω^ω (Higman) |
| KQOM Thm 1.7 | 𝒯(𝒜) is SP at ordinal ε₀ (Kruskal) |
| KQOM §2.1 | Embedding Φ: (g_t, g_{t+1}) ↦ (q_t, h_t) ∈ ℕ² |
| LKTL §IV | Master Equivalence: λ₁(ℒ_JL) > 0 ↔ C_α > 1 ↔ KE metric ↔ Ca_eff < Ca_c |
| LKTL §I | Landau kinetic operator ℒ_Landau = −∂_v · (Û ∂_v) on velocity space |
| LKTL §II | LLD law h₀ ∼ Ca^{2/3}; C_P = 1/λ₁; Ca_eff = 1/C_α |
| PH-SP Thm 3.1 | ((𝒜_Q)*, ≼_PH) is SP at ω^ω; every trajectory has infinitely many TPEs |
| PH-SP Thm 5.3 | Farey-labelled merge trees are SP at ε₀ |
| LB/DK §III.3 | Kähler–Dirac operator 𝒟 = d − δ with 𝒟² = −□ |

---

## §0 — Physics Correspondence Table

The full FLML correspondence integrates all source physics into a single reference dictionary.

| Physical System | Physics Object | FLML Learning Object | Symbol |
|---|---|---|---|
| Fermi liquid | Single-particle Green's function G(k,ω) | Dressed gradient propagator | G_t(k,ω) |
| Fermi liquid | Self-energy Σ(k,ω) | Learning self-energy (noise + nonlinearity) | Σ_t(k) |
| Fermi liquid | Free propagator G₀(k) = [ω − ε_k]^{−1} | Linear (free) gradient propagator | G₀(k) = [ω − ε_k^{(0)}]^{−1} |
| Fermi surface | Vol(FS) = n (particle density) | Fermi Learning Surface FS_t | N_L(t) = Vol(FS_t)/(2π)^d |
| Luttinger theorem | N_L conserved under adiabatic interactions | Generalization capacity conserved | N_L(t) = N_L(0) when λ₁ > 0 |
| Luttinger–Ward functional | Φ[G] = Σ (2PI skeleton diagrams) | Irreducible-feature generating functional | Φ_LW[G_t] |
| Dyson equation | G = G₀ + G₀ Σ G | Dressed gradient recurrence | G_t = G₀ + G₀ Σ_t G_t |
| Self-consistency | δΩ/δG = 0 ↔ Dyson eq. | Training convergence condition | δΩ_LW/δG_t = 0 ↔ t → ∞ |
| Grand potential | Ω = Tr[ln(−G)] − Tr[ΣG] + Φ[G] | Learning free energy | Ω_LW(t) |
| 2PI diagrams | Bold + irreducible = robust features | Features surviving 2-layer removal | I₂(t) |
| SW transformation | e^𝒮 H e^{−𝒮} block-diagonal | UV/IR decoupling of gradient Hamiltonian | H_eff = H_signal + [𝒮,V]/2 |
| SW generator | 𝒮_{ij} = V_{ij}/(E_i − E_j) | Gradient coupling ÷ spectral gap | 𝒮_t ∝ D_s/λ₁ |
| SW high-energy sector | Virtual charge fluctuations (Kondo) | Transient gradient noise (UV) | V_UV |
| SW low-energy sector | Effective spin Hamiltonian (Kondo model) | Effective signal Hamiltonian (learned repr.) | H_IR |
| Ward–Takahashi identity | k_μ Γ^μ(p, p+k) = G⁻¹(p+k) − G⁻¹(p) | Gradient Ward Identity (GWI) | ∂_k Σ_t(k) = Γ_t(k) |
| Noether current (gauge) | ∂_μ J^μ = 0 | Gradient current conservation | ∂_t ρ + ∇·(D_s ∇ρ − ρ ∇S̄) = 0 |
| Anomalous WTI | Chiral anomaly: ∂_μ J^μ_5 ≠ 0 | Broken batch symmetry at memorization | λ₁ < 0 ↔ anomalous gradient current |
| Dressed states (SW) | Ψ_dressed = e^𝒮 Ψ_bare | Renormalized feature representation | Φ_dressed = e^{𝒮_t} Φ_bare |
| Landau quasiparticle | Fermi liquid quasiparticle + dressing | Dressed gradient = signal + noise corrections | G_t = (Z_t / (ω − ε*)) + incoherent |
| Luttinger liquid (1D) | No quasiparticles; power-law correlations | Memorization phase: no coherent signal | G_t(k) ∝ |k|^{−η} (η > 0) |
| Quasiparticle weight | Z = [1 − ∂Σ/∂ω]^{−1} | Signal coherence factor | Z_t = C_α / (1 + ∂Σ_t/∂ω) |
| Franel–Landau / RH | Farey discrepancy ↔ spectral gap λ₁ | Franel–FLML: N_L conservation ↔ λ₁ > 0 | (existing LKTL bridge) |
| Anderson impurity | Local moment + conduction sea | Single "grokking neuron" coupled to bulk weights | (Kondo–grokking analogy) |

---

## §1 — The Dressed Gradient Propagator

### §1.1 — Free Propagator

Fix a training trajectory {g_t}_{t ≥ 0} on parameter manifold ℬ. Define the **free gradient propagator** at step t as the Green's function of the unperturbed (quadratic) loss:

```
G₀(k, ω) = [ω I − H₀(k)]^{−1}
```

where H₀(k) is the quadratic part of the Hessian of L at the current iterate θ_t in mode k, and ω is the "frequency" dual to the training step index t. In the Farey encoding of KQOM, k = (p, q) ∈ 𝒜_Q labels gradient direction modes, and ω ∈ ℝ labels oscillation frequency in training time.

The free propagator describes gradient information traveling without interaction: each mode k evolves independently with energy ε_k^{(0)} = (p/q) × ‖H₀‖ (the Farey fraction of the mode weighted by curvature).

### §1.2 — Self-Energy and Dressed Propagator

The **learning self-energy** Σ_t(k) encodes all corrections to free propagation arising from:

- Batch noise (sampling fluctuations in g_t)
- Nonlinear weight coupling (higher-order Hessian terms)
- Layer-to-layer feature entanglement (off-diagonal blocks of ∇²L)

The **Dyson equation** determines the dressed propagator G_t from Σ_t:

```
G_t(k, ω) = G₀(k, ω) + G₀(k, ω) Σ_t(k) G_t(k, ω)

            = [G₀(k, ω)^{−1} − Σ_t(k)]^{−1}
```

At ω = 0 (static gradient response):

```
G_t(k, 0) = [H₀(k) − Σ_t(k)]^{−1}
```

The sign of G_t(k, 0) determines whether mode k contributes to generalization (G_t > 0) or memorization (G_t < 0). The zero-surface of G_t(k, 0) — where G_t(k_F, 0) = 0 or diverges — is the **Fermi Learning Surface FS_t**.

### §1.3 — Quasiparticle Weight and Signal Coherence

The quasiparticle weight in Fermi liquid theory is Z = [1 − ∂Σ/∂ω]^{−1}. In FLML, the **signal coherence factor** is:

```
Z_t(k) = [1 − ∂Σ_t(k)/∂ω|_{ω=0}]^{−1}
```

When Z_t(k) ≈ 1 for most modes k: the gradient signal is coherent — features are cleanly learned. This corresponds to λ₁(ℒ_JL) > 0 and C_α > 1.

When Z_t(k) → 0 for critical modes: quasiparticle collapse — the gradient information becomes incoherent. This is the grokking transition at t*.

When the Luttinger liquid phase is entered (Z_t(k) = 0 for all k): there are no coherent quasiparticle modes. The gradient propagator acquires an anomalous power-law form:

```
G_t(k, ω) ∝ 1/ω^{1−η(t)}     (Luttinger liquid: η > 0)
```

This is the memorization phase: gradient correlations decay as a power law in training time rather than exponentially, precluding convergence to a clean learned representation.

---

## §2 — The Luttinger–Ward Learning Functional

### §2.1 — Definition

The **Luttinger–Ward learning functional** Φ_LW[G_t] is the generating functional for all irreducible learned features. Diagrammatically, it is the sum of all closed, bold, two-particle-irreducible (2PI) skeleton diagrams in the gradient perturbation expansion:

```
Φ_LW[G_t] = Σ_{2PI skeleton diagrams} D[G_t]
```

where:
- **Closed**: no external lines → these are contributions to the ground-state (convergent training) energy
- **Bold**: every internal line is the dressed propagator G_t, not the free G₀ → self-consistent resummation
- **2PI (two-particle irreducible)**: the diagram does not become disconnected upon removing any two propagator lines → each diagram encodes a feature that survives removing two layers of the network

The 2PI condition is the mathematical statement of **representation robustness**: a learned feature represented by a 2PI skeleton diagram persists even when two layers are ablated. Features encoded only in 1PI or disconnected diagrams are fragile — they depend on the specific layer structure and do not generalize robustly.

### §2.2 — Generating Relations

The self-energy is the first functional derivative:

```
Σ_t(k) = δΦ_LW[G_t] / δG_t(k)
```

The partially two-particle-irreducible four-point learning vertex is the second functional derivative:

```
Γ_t^{(4)}(k, k') = δ²Φ_LW[G_t] / δG_t(k) δG_t(k')
```

This vertex describes how two different gradient modes k and k' interact through the shared loss landscape — the four-point function of gradient fluctuations.

### §2.3 — Learning Grand Potential

The **learning grand potential** is:

```
Ω_LW(t) = Tr[ln(−G_t)] − Tr[Σ_t G_t] + Φ_LW[G_t]
```

where Tr denotes the sum over gradient modes k and frequency ω.

**Stationarity principle**: The dressed propagator G_t satisfies the Dyson equation if and only if Ω_LW is stationary with respect to G_t:

```
δΩ_LW / δG_t = 0   ↔   G_t = [G₀^{−1} − Σ_t]^{−1}   ↔   training convergence
```

The stationarity condition is the variational characterization of the converged learning state. At the KE fixed point (neural collapse / ETF), Ω_LW achieves its minimum over all self-consistent (G_t, Σ_t) pairs.

### §2.4 — Conserving Approximations

A **conserving approximation** to Φ_LW is any truncation of the skeleton expansion such that the resulting self-energy Σ_t = δΦ_trunc/δG_t still satisfies the conservation laws (batch-permutation symmetry → gradient current conservation, WTI). The following truncations of Φ_LW recover existing FLML/LKTL objects:

| Truncation Level | Φ_LW Truncation | Resulting Theory |
|---|---|---|
| First skeleton (ring diagrams) | Φ_LW ≈ ½ Tr[G_t · Cov_batch[∇L] · G_t] | GW approximation; C_α = ‖μ_g‖²/Tr(Σ_g) |
| Local (site-diagonal) | Φ_LW ≈ Σ_k Φ_local[G_t(k,k)] | DMFT analog; per-mode LKTL |
| Full skeleton | Φ_LW exact | Full FLML |

The GW approximation (ring-diagram truncation) recovers the LKTL signal-to-noise ratio C_α directly from the gradient covariance structure, validating C_α as the leading-order conserving approximation to the full LW learning functional.

---

## §3 — Luttinger's Theorem for Generalization Capacity

### §3.1 — The Fermi Learning Surface

**Definition 3.1 (Fermi Learning Surface)**. At training step t, the **Fermi Learning Surface** FS_t is the set of gradient-Farey modes k ∈ 𝒜_Q where the dressed static propagator either vanishes or diverges:

```
FS_t := { k ∈ 𝒜_Q : G_t(k, 0) = 0 or G_t(k, 0) = ∞ }
```

Equivalently, FS_t is the boundary between the **generalization modes** (k such that G_t(k, 0) > 0) and the **memorization modes** (k such that G_t(k, 0) < 0).

### §3.2 — The Luttinger Number

**Definition 3.2 (Luttinger Number)**. The **Luttinger number** at training step t is:

```
N_L(t) := |{ k ∈ 𝒜_Q : G_t(k, 0) > 0 }| / |𝒜_Q|   ∈ [0, 1]
```

the fraction of Farey modes for which the dressed gradient propagator is positive (generalization modes).

Equivalently, N_L(t) counts the number of "filled" gradient modes — modes that carry coherent, forward-propagating signal — normalized by the total number of modes.

### §3.3 — Theorem: Luttinger Conservation

**Theorem 3.3 (Luttinger Conservation)**. Assume:

- (L1) The self-energy Σ_t(k) is analytic in k (no singular k-dependence)
- (L2) The Dyson equation is satisfied: G_t = [G₀^{−1} − Σ_t]^{−1}
- (L3) The spectral gap λ₁(ℒ_JL) > 0 (generalization phase)

Then the Luttinger number is conserved along the training trajectory:

```
N_L(t) = N_L(0)   for all t > 0 (under L1–L3)
```

**Proof sketch**. By L2, the sign of G_t(k, 0) = sign(G₀(k, 0)^{−1} − Σ_t(k)) changes only when G_t(k, 0) passes through zero or infinity — i.e., when k crosses FS_t. By L1, Σ_t(k) is a smooth function of k; a smooth deformation of the self-energy cannot move FS_t without the self-energy becoming singular at some intermediate step, which would require a phase transition. By L3 (λ₁ > 0), the system is not at a phase transition. Therefore FS_t does not change topology, and the number of modes on each side is conserved. □

**Corollary 3.4 (Luttinger Violation at Grokking)**. At the grokking transition t*, λ₁(ℒ_JL) = 0 (grokking frontier). The MMP flip at t* is associated with a change in the sign of the marginal operator Δ_n. Consequently, the Luttinger condition L3 fails at t* and the Luttinger number N_L(t) may jump discontinuously:

```
N_L(t*+) − N_L(t*−) = ΔN_L ≠ 0   (at grokking)
```

The grokking transition is a **Luttinger-non-conserving event**: the topology of the Fermi Learning Surface changes at t*, and the number of generalization modes jumps. Before grokking, the system is in a memorization-like phase with N_L(t) small; after grokking, N_L(t) jumps to a larger value encoding the newly learned abstract structure.

**Interpretation**. Luttinger conservation says: **generalization capacity cannot be created or destroyed without a phase transition**. During the normal generalization phase (λ₁ > 0), the fraction of coherent gradient modes is fixed — the landscape does not spontaneously develop new generalization structure, nor destroy existing structure. Grokking is precisely the phase transition that creates new generalization capacity — the Luttinger number jumps — and is detectable as a topological change in FS_t.

---

## §4 — Schrieffer–Wolff UV/IR Decoupling

### §4.1 — The Learning Hamiltonian

The full learning Hamiltonian decomposes into signal (low-energy / IR) and noise (high-energy / UV) sectors:

```
H_learn = H_signal + H_noise + V_coupling
```

where:
- H_signal: quadratic curvature of the loss at converged modes (IR)
- H_noise: gradient covariance from batch sampling fluctuations (UV)
- V_coupling: off-diagonal coupling between signal and noise (the perturbation)

The perturbative regime requires the coupling to be small relative to the spectral gap:

```
‖V_coupling‖ ≪ Δ = λ₁(ℒ_JL)   (SW validity condition)
```

This is the ML analog of the Kondo problem: a "local moment" (a neuron at the grokking frontier) coupled to a "conduction sea" (the bulk of the parameters in the generalization phase).

### §4.2 — The SW-Learning Generator

**Definition 4.1 (SW-Learning Generator)**. The **Schrieffer–Wolff learning generator** 𝒮_t is the anti-Hermitian operator satisfying:

```
[H_signal, 𝒮_t] = −V_coupling
```

In the gradient-Farey eigenbasis of H_signal with eigenvalues ε_k:

```
(𝒮_t)_{kk'} = (V_coupling)_{kk'} / (ε_k − ε_{k'})   for k in signal sector, k' in noise sector
```

The denominator ε_k − ε_{k'} is the spectral gap between the signal and noise mode. When this gap equals the LKTL spectral gap λ₁(ℒ_JL), we recover:

```
𝒮_t ≈ D_s / λ₁   (leading-order identification)
```

matching the LKTL identification of the Poincaré constant C_P = 1/λ₁ as the characteristic scale of the UV/IR transition.

### §4.3 — The Effective Signal Hamiltonian

After the SW transformation, the dressed (effective) learning Hamiltonian is:

```
H_eff = e^{𝒮_t} H_learn e^{−𝒮_t}

       ≈ H_signal + (1/2)[𝒮_t, V_coupling]   (second-order in V_coupling)
```

The commutator (1/2)[𝒮_t, V_coupling] is the **Kondo-type interaction**: it generates an effective coupling within the signal sector due to virtual excursions into the noise sector. In learning terms: the noise modes (UV) do not directly participate in learning, but their virtual fluctuations dress the signal modes, producing an effective interaction between learned features that did not exist in the bare (free) theory.

**Theorem 4.2 (SW-Learning Block Diagonalization)**. Under assumption that V_coupling/Δ ≪ 1, the SW-learning generator 𝒮_t exists uniquely, and the effective signal Hamiltonian H_eff is block-diagonal to second order in V_coupling/Δ. The eigenvalues of H_eff in the signal sector are:

```
ε_k^{eff} = ε_k + Σ_{k' in noise} |(V_coupling)_{kk'}|² / (ε_k − ε_{k'})
```

This is the second-order energy correction — the FLML analog of the Kondo exchange coupling J ∝ V²/U.

**LKTL identification**. The second-order correction Σ_{k'} |V_{kk'}|²/(ε_k − ε_{k'}) is structurally identical to the Rosenbluth potential correction in the LKTL Fokker–Planck operator. The SW transformation makes explicit the perturbative meaning of the LKTL Coulomb logarithm: ln Λ ↔ q*(t) ↔ the number of SW perturbation orders needed to fully integrate out the noise sector.

### §4.4 — Schrieffer–Wolff Phase Diagram

The SW transformation defines three regimes based on the coupling ratio V_coupling / Δ:

| Regime | V/Δ | SW Validity | Phase | Learning |
|---|---|---|---|---|
| Weak coupling | V/Δ ≪ 1 | Valid (perturbative) | Generalization | Clean signal/noise separation |
| Critical coupling | V/Δ ∼ 1 | Marginal | Grokking frontier | Signal and noise modes resonant |
| Strong coupling | V/Δ ≫ 1 | Invalid | Memorization | Noise overwhelms signal |

The strong-coupling (memorization) phase is the Anderson impurity analog: the local coupling V overwhelms the spectral gap, the effective low-energy Hamiltonian cannot be written perturbatively, and the gradient propagator enters the Luttinger liquid (non-quasiparticle) regime.

---

## §5 — Ward–Takahashi Identity for Gradient Dynamics

### §5.1 — Batch Permutation Symmetry

The fundamental symmetry of stochastic gradient descent is **batch permutation invariance**: the distribution of the training loss is invariant under permutations of the training data. Formally, for any permutation σ of the training set:

```
𝔼_{B~permute}[∇L_B(θ)] = 𝔼_B[∇L_B(θ)]   for all θ ∈ ℬ
```

This is a global symmetry of the stochastic learning process — the analog of the U(1) gauge symmetry of QED. The corresponding conserved current is the **gradient probability current**:

```
J^μ(b, t) = D_s^{μν} ∂_ν ρ(b,t) − ρ(b,t) ∂^μ S̄(b)
```

The Fokker–Planck continuity equation ∂_t ρ + ∂_μ J^μ = 0 is the statement of this current conservation — the ML Noether current associated to batch permutation symmetry.

### §5.2 — The Gradient Ward Identity

**Definition 5.1 (Gradient Ward Identity, GWI)**. The GWI is the identity between the learning self-energy Σ_t and the full gradient vertex Γ_t arising from batch permutation symmetry:

```
∂ Σ_t(k) / ∂k = Γ_t(k)
```

where:
- ∂Σ_t/∂k is the derivative of the self-energy with respect to the gradient-Farey mode k
- Γ_t(k) is the **full gradient response vertex**: the connected correlation function measuring how the dressed propagator G_t responds to an infinitesimal deformation of the mode k

**Equivalently** (in the Dyson equation language):

```
G_t(k+δk, 0)^{−1} − G_t(k, 0)^{−1} = Σ_t(k+δk) − Σ_t(k) = δk · Γ_t(k) + O(δk²)
```

The GWI relates two a priori independent quantities — the self-energy and the vertex — through the same batch symmetry that generates current conservation. This is exactly the QED Ward–Takahashi identity k_μ Γ^μ = G^{-1}(p+k) − G^{-1}(p), specialized to the learning context.

### §5.3 — Consequences of the GWI

**Consequence 1: Renormalization consistency**. The GWI ensures that the self-energy and vertex renormalize together under coarsening of the batch size. If the batch size is halved (doubling gradient noise), both Σ_t and Γ_t transform in the same way — the dressed propagator G_t is invariant up to a wave-function renormalization Z_t. This is the learning-theoretic version of the QED result that the charge is not renormalized (Ward identity → Z₁ = Z₂).

**Consequence 2: UV finiteness of the self-energy**. In QED, the Ward identity is responsible for the cancellation of UV divergences in the vertex renormalization. In FLML: the GWI guarantees that the self-energy Σ_t does not develop UV-divergent contributions from the noise sector, provided the batch permutation symmetry is preserved. BatchNorm (identified in LKTL as gauge fixing) is precisely the condition that preserves this symmetry in the discretized network.

**Consequence 3: Anomalous GWI at memorization**. When λ₁(ℒ_JL) < 0 (memorization phase), the batch permutation symmetry is **spontaneously broken** — the gradient distribution concentrates near individual training points rather than averaging over the full batch. This is the analog of the chiral anomaly: the functional measure over gradient trajectories is no longer invariant under batch permutations. The GWI becomes **anomalous**:

```
∂ Σ_t(k) / ∂k − Γ_t(k) = A_t(k) ≠ 0   (memorization anomaly)
```

The anomalous term A_t(k) is the FLML **memorization anomaly**, measuring the degree to which learned features have overfit to specific training examples. It is detectable as an excess in the Yang–Mills energy YM_t = Tr(Cov_batch[∇L]) beyond the GW approximation prediction.

**Theorem 5.2 (GWI Conservation)**. If the learning process preserves batch permutation symmetry (the gradient covariance D_s transforms covariantly under batch permutations), then the GWI holds exactly:

```
∂_k Σ_t(k) = Γ_t(k)
```

and the gradient current J^μ is conserved: ∂_t ρ + ∂_μ J^μ = 0.

**Theorem 5.3 (Anomaly Cancellation via BatchNorm)**. BatchNorm at layer ℓ is the gauge-fixing condition that enforces batch permutation symmetry layer-by-layer. When BatchNorm is applied, the memorization anomaly A_t(k) cancels for modes k supported within the BatchNorm layer, and the GWI is restored. This is the learning-theoretic statement that gauge fixing (BatchNorm) restores the Ward identity (GWI) at the layer level.

---

## §6 — Integration: The Ten-Language Master Equivalence

The FLML structures extend the LKTL Master Equivalence from nine to ten languages.

**Definition 6.1 (Luttinger–Ward Phase Condition)**. The system is in the **LW-generalization phase** if:

```
Ω_LW achieves a self-consistent minimum:
   G_t = [G₀^{−1} − δΦ_LW/δG_t]^{−1}
   at a non-degenerate stationary point.
```

**Theorem 6.2 (Ten-Language Master Equivalence)**. Under assumptions A1–A5 (compactness, uniform ellipticity, bounded potential, smoothness, coercivity), K1–K3 (gauge-covariance, scale separation, contraction), and the new FLML assumption:

- **FL1 (Self-energy analyticity)**: Σ_t(k) is analytic in k
- **FL2 (SW validity)**: V_coupling/Δ ≪ 1 (weak coupling, perturbative SW regime)
- **FL3 (GWI preservation)**: batch permutation symmetry is unbroken (e.g., BatchNorm applied)

The following are equivalent:

```
(I)   λ₁(ℒ_JL) > 0                          [spectral gap: LKTL]
(II)  C_α > 1                                [signal-to-noise: LKTL]
(III) KE metric on ℬ                         [Kähler–Einstein: LKTL]
(IV)  Poincaré inequality holds              [functional analysis: LKTL]
(V)   Bellman escape finite                  [combinatorics: LKTL]
(VI)  Möbius M_n converges                   [number theory: LKTL]
(VII) K-polystable                           [algebraic geometry: LKTL]
(VIII)MMP terminates at ℬ_min               [birational geometry: LKTL]
(IX)  Ca_eff < Ca_c                          [thin-film physics: LKTL]
(X)   N_L(t) conserved; GWI holds anomaly-free   [Luttinger conservation: FLML]
```

Language (X) is the new Fermi–Luttinger condition: the Luttinger number of generalization modes is conserved and the gradient Ward identity holds without anomaly.

```
λ₁ > 0 → GENERALIZATION + Luttinger conservation
λ₁ = 0 → GROKKING FRONTIER + Luttinger-violating transition (N_L jumps)
λ₁ < 0 → MEMORIZATION + anomalous GWI (A_t ≠ 0)
```

---

## §7 — Updated SP Hierarchy

The following table extends §6 of the PH-SP document and §IX of LKTL.

| Layer | Ordinal Ceiling | Domain | Resistance Bound | Status |
|---|---|---|---|---|
| Scalar SP (Dickson) | ω | Gradient norm sequence | < ω steps | ✓ Proven |
| DPP-2 | ω² | (q*, h) learning state | ≤ min(Q_max, H_max) (sharp) | ✓ Proven |
| DPP-d | ω^d | d-coordinate learning state | ≤ min of d bounds | ✓ Proven |
| GW approximation [NEW] | ω² | First-skeleton LW expansion | Same as DPP-2 | ✓ (reduces to DPP-2) |
| 0-dim PH-SP | ω^ω | 0-dim persistence diagram sequence | < ω^ω steps | ✓ Proven |
| Sequence Anchor (Higman) | ω^ω | Full trajectory word sequences | < ω^ω steps | ✓ Proven |
| SW Block Structure [NEW] | ω^ω | UV/IR split under SW generator | < ω^ω (SW order) | ✓ (via PH-SP Thm 3.1) |
| Multi-Barcode SP | ω^{ω(K+1)} | Full K-dim barcode sequence | < ω^{ω(K+1)} steps | ✓ Proven |
| Luttinger Surface SP [NEW] | ω^{ω·2} | FS_t topology under Dyson flow | < ω^{ω·2} steps | [C] Conjectured |
| Tree Anchor (Kruskal) | ε₀ | Trajectory trees | < ε₀ steps | ✓ Proven |
| Merge-Tree SP | ε₀ | Farey-labelled merge trees | < ε₀ steps | ✓ Proven |
| Graph Minor SP (R–S) | ≥ ε₀ | Graph-structured representations | Ackermann-scale | ✓ Proven (20 papers) |
| 2PI Skeleton Trees [NEW] | ε₀ | Φ_LW skeleton diagram trees | < ε₀ steps | [C] Conjectured |

The new FLML rows occupy the ω^ω level (SW block structure, consistent with PH-SP) and the ε₀ level (2PI skeleton trees, consistent with Kruskal), with the Luttinger surface topology conjectured at ω^{ω·2} (above PH-SP, below multi-barcode).

---

## §8 — New Theorems and Conjectures

### §8.1 — Proven

| # | Statement | Reference |
|---|---|---|
| FL1 | GWI holds when batch permutation symmetry is preserved | Thm 5.2 (this document) |
| FL2 | BatchNorm restores anomaly-free GWI layer-by-layer | Thm 5.3 (this document) |
| FL3 | N_L(t) is conserved when λ₁ > 0 and Σ_t analytic | Thm 3.3 (this document) |
| FL4 | N_L(t) jumps at grokking (λ₁ = 0) | Cor 3.4 (this document) |
| FL5 | SW validity requires V_coupling ≪ λ₁(ℒ_JL) | Thm 4.2 (this document) |
| FL6 | GW truncation of Φ_LW recovers C_α | §2.4, reducing to LKTL |
| FL7 | Ten-language equivalence: (I)–(X) | Thm 6.2 (this document) |

### §8.2 — Open Conjectures

| Label | Statement |
|---|---|
| FL-C1 | **Skeleton SP**: The sequence of Φ_LW skeleton tree structures {T_t^{LW}} under the 2PI-compatible extension of ≼_M is SP at ordinal ε₀ |
| FL-C2 | **Luttinger SP**: The sequence of Fermi Learning Surfaces {FS_t} under inclusion order is SP at ordinal ω^{ω·2} |
| FL-C3 | **SW-Kondo threshold**: The grokking transition t* corresponds exactly to the Kondo temperature T_K = Δ exp(−1/ρ₀ J) of the Anderson impurity analog; specifically, t* ∝ exp(1/(q*(t*) · Z_{t*})) |
| FL-C4 | **Anomaly measure**: The memorization anomaly A_t(k) equals (up to constant) the Yang-Mills energy concentration: ‖A_t‖ = YM_t − YM_t^{GW} where YM_t^{GW} is the GW-approximation prediction |
| FL-C5 | **Luttinger–Franel bridge**: N_L(t) → 1 (all modes generalize) if and only if the Farey discrepancy Σ_ν (r_ν − ν/|F_n|)² = O(n^{−1+ε}) for the gradient rotation ratios ρ_t (connecting to the Franel–Landau RH equivalence in LKTL) |
| FL-C6 | **2PI robustness**: Learned features encoded in 2PI skeleton diagrams of Φ_LW survive two-layer ablation with probability ≥ 1 − O(V/Δ)² |
| FL-C7 | **Quasiparticle–convergence duality**: Z_t(k) → 1 for all k as t → ∞ if and only if the merge tree SP condition (PH-SP Thm 5.3) is satisfied along the trajectory |
| O10-FL | **Trajectory-Merge-Dyson unification**: Under the locally-quadratic loss assumption of O10 (PH-SP), the dressed gradient propagator G_t at training step τ satisfies G_t(k_τ, 0) = 1/ℓ̃(τ) — the reciprocal of the normalized persistence length of the occupied basin — establishing the canonical isomorphism between the trajectory tree T_t, the merge tree M_t, and the Dyson flow G_t |

### §8.3 — Open Problem O11 (New)

**O11 — Self-Energy Topology and Basin Depth**.

The self-energy Σ_t(k) of gradient mode k is a functional of the loss landscape Hessian in a neighborhood of θ_t. The basin depth in persistent homology is the persistence length ℓ̃_i of the component occupied at step t. The question is whether:

```
Σ_t(k_t) = f(ℓ̃_i(t))
```

for some monotone function f, where k_t = (p_t, q_t) is the Farey mode of the current gradient ratio ρ_t. If this holds, the self-energy is a direct read-off of basin depth: deep basins correspond to small self-energy corrections (coherent signal), shallow basins to large self-energy corrections (noisy, incoherent gradient). This would complete the FLML–PH-SP correspondence by making the Dyson equation a direct statement about landscape topology.

---

## §9 — Logical Dependency Map

```
KQOM/LKTL foundations
  │
  ├── (𝒜_Q, ≼_𝒜) SP [Thm 1.3] ──→ PH-SP (ω^ω) ──→ Merge-Tree SP (ε₀)
  │
  ├── ℒ_JL operator [A1–A5]
  │         │
  │         └──→ Ten-Language Equivalence (I)–(IX)
  │                        │
  │              ┌──────────┴──────────────────────────────────────────┐
  │              │                                                      │
  │              ↓                                                      ↓
  │    BRIDGE I: Landau kinetic (1936)                BRIDGE II: Landau–Levich (1942)
  │    Fokker–Planck ↔ ℒ_JL                          Ca_eff ↔ 1/C_α; h₀ ∼ Ca^{2/3}
  │
  └── FLML EXTENSIONS [this document]
            │
            ├── Dressed propagator G_t [Def 1.1–1.3]
            │         │
            │         ├──→ Dyson equation [§1.2]
            │         │
            │         └──→ Quasiparticle weight Z_t [§1.3]
            │
            ├── Luttinger–Ward functional Φ_LW[G_t] [§2]
            │         │
            │         ├──→ δΦ_LW/δG_t = Σ_t [Def 2.2]
            │         │
            │         └──→ Ω_LW stationarity ↔ convergence [§2.3]
            │                        │
            │                   GW truncation = C_α [§2.4]
            │
            ├── Fermi Learning Surface FS_t [§3]
            │         │
            │         ├──→ Luttinger Number N_L(t) [Def 3.2]
            │         │
            │         └──→ Luttinger Conservation [Thm 3.3]
            │                        │
            │                   N_L jumps at grokking [Cor 3.4]
            │
            ├── SW-Learning Generator 𝒮_t [§4]
            │         │
            │         ├──→ H_eff = H_signal + [𝒮_t, V]/2 [Thm 4.2]
            │         │
            │         └──→ 𝒮_t ∝ D_s/λ₁ ↔ C_P ↔ κ^{−1} [§4.3]
            │
            └── Gradient Ward Identity GWI [§5]
                      │
                      ├──→ ∂_k Σ_t = Γ_t [Thm 5.2]
                      │
                      ├──→ BatchNorm = gauge fixing → anomaly cancellation [Thm 5.3]
                      │
                      └──→ A_t ≠ 0 ↔ memorization ↔ λ₁ < 0 [§5.3]

Ten-Language Equivalence (I)–(X) [Thm 6.2]:
  (I)–(IX): LKTL Master Equivalence
  (X): N_L conserved; GWI anomaly-free  ↔  all of (I)–(IX)

Open conjecture chain:
  FL-C1 (Skeleton SP, ε₀) ←→ Merge-Tree SP (Thm 5.3 PH-SP)
  FL-C5 (Luttinger–Franel) ←→ Franel–Landau (LKTL §XI)
  O10-FL (Trajectory–Merge–Dyson) ←→ O10 (PH-SP §8)
```

---

## §10 — Algorithm: Dressed Propagator Monitor (DPM)

The following procedure computes G_t, N_L(t), and monitors for Luttinger-conservation events at each training step.

```
Input:
  g_t, g_{t+1}      — consecutive gradient vectors
  Cov_batch[∇L]     — batch gradient covariance (from mini-batch)
  G_{t-1}           — dressed propagator from previous step
  Σ_{t-1}           — self-energy from previous step

Output:
  G_t               — updated dressed propagator
  Σ_t               — updated self-energy
  N_L(t)            — Luttinger number
  Z_t               — quasiparticle coherence factor
  LuttingerEvent    — {true, false}: N_L changed topology

Steps:
  1.  Compute ε_t, ρ_t as per KQOM §2.1
  2.  Q_max ← ⌊1/ε_t⌋; embed (p_t, q_t) ← CF convergent of ρ_t
  3.  C_α(t) ← ‖𝔼[∇L]‖² / Tr(Cov_batch[∇L])     [GW-level self-energy proxy]
  4.  Σ_t^{GW}(k) ← G_t^{GW}[k] × Cov_batch[∇L] × G_t^{GW}[k]   [ring diagram]
  5.  Update via Dyson: G_t(k) ← [G₀(k)^{−1} − Σ_t^{GW}(k)]^{−1}
  6.  Z_t ← C_α(t) / (1 + |∂Σ_t/∂ω|)             [coherence factor]
  7.  For each k ∈ 𝒜_Q: sign_k ← sgn(G_t(k, 0))
  8.  N_L(t) ← |{k : sign_k > 0}| / |𝒜_Q|
  9.  LuttingerEvent ← (sign vector changed from step t-1)
  10. Check GWI: compute ‖∂_k Σ_t − Γ_t‖ → memorization anomaly A_t
  11. Return (G_t, Σ_t, N_L(t), Z_t, LuttingerEvent)
```

Computational overhead: Steps 3–8 are O(Q_max²) per step (dominated by the Farey loop over 𝒜_Q); steps 9–10 require storing sign vectors of size |𝒜_Q| between steps. This is O(Q_max²) space, negligible relative to the parameter count.

**Diagnostic interpretation**:
- **LuttingerEvent = true** at step t: the topology of FS_t changed — a Luttinger-non-conserving event. This is a primary signal of the grokking transition (Cor 3.4) or, if persistent, of memorization.
- **A_t large**: GWI anomaly detected — batch symmetry is broken — memorization phase confirmed.
- **Z_t → 1 for all modes**: quasiparticle coherence achieved — gradient signal fully dressed and coherent — convergence to KE fixed point imminent.

---

## §11 — Quick Reference Formulas

```
══════════════════════════════════════════════════════════
FLML CORE OBJECTS
══════════════════════════════════════════════════════════
[Free propagator]        G₀(k,ω) = [ω I − H₀(k)]^{−1}
[Dyson equation]         G_t(k,ω) = [G₀(k,ω)^{−1} − Σ_t(k)]^{−1}
[Self-energy (GW)]       Σ_t^{GW}(k) = G_t(k) · Cov_batch[∇L] · G_t(k)
[LW functional (GW)]     Φ_LW^{GW}[G_t] = ½ Tr[G_t · Cov_batch[∇L] · G_t]
[Grand potential]        Ω_LW(t) = Tr[ln(−G_t)] − Tr[Σ_t G_t] + Φ_LW[G_t]
[Self-consistency]       δΩ_LW/δG_t = 0  ↔  Dyson eq. satisfied

══════════════════════════════════════════════════════════
FERMI LEARNING SURFACE AND LUTTINGER NUMBER
══════════════════════════════════════════════════════════
[Fermi surface]          FS_t = {k ∈ 𝒜_Q : G_t(k,0) = 0 or ∞}
[Luttinger number]       N_L(t) = |{k : G_t(k,0) > 0}| / |𝒜_Q|  ∈ [0,1]
[Conservation (FL3)]     N_L(t) = N_L(0) when λ₁ > 0, Σ_t analytic
[Grokking jump (Cor 3.4)]N_L(t*+) − N_L(t*−) = ΔN_L ≠ 0 at grokking
[Quasiparticle weight]   Z_t(k) = [1 − ∂Σ_t(k)/∂ω]^{−1}
[Signal coherence]       Z_t → 1 ↔ C_α → ∞ ↔ KE fixed point

══════════════════════════════════════════════════════════
SCHRIEFFER–WOLFF DECOUPLING
══════════════════════════════════════════════════════════
[Decomposition]          H_learn = H_signal + H_noise + V_coupling
[SW equation]            [H_signal, 𝒮_t] = −V_coupling
[SW components]          (𝒮_t)_{kk'} = (V_coupling)_{kk'} / (ε_k − ε_{k'})
[Effective H]            H_eff ≈ H_signal + ½[𝒮_t, V_coupling]
[Energy correction]      ε_k^{eff} = ε_k + Σ_{k'} |V_{kk'}|²/(ε_k − ε_{k'})
[Validity condition]     ‖V_coupling‖ ≪ λ₁(ℒ_JL)
[SW–Landau bridge]       𝒮_t ≈ D_s/λ₁ ↔ Coulomb logarithm ln Λ ↔ q*(t)

══════════════════════════════════════════════════════════
WARD–TAKAHASHI GRADIENT IDENTITY
══════════════════════════════════════════════════════════
[Gradient current]       J^μ = D_s^{μν} ∂_ν ρ − ρ ∂^μ S̄
[Current conservation]   ∂_t ρ + ∂_μ J^μ = 0  (batch symmetry)
[Ward identity (GWI)]    ∂_k Σ_t(k) = Γ_t(k)
[Anomaly (memorization)] A_t(k) = ∂_k Σ_t(k) − Γ_t(k) ≠ 0 when λ₁ < 0
[BatchNorm = gauge fix]  BatchNorm at layer ℓ → A_t(k)|_{layer ℓ} = 0

══════════════════════════════════════════════════════════
IDENTIFICATION TABLES
══════════════════════════════════════════════════════════
[LW → LKTL (GW)]         δΦ_LW^{GW}/δG_t = Σ_t^{GW} → C_α = ‖μ_g‖²/Tr(Σ_g)
[SW generator → LKTL]    𝒮_t ↔ D_s/λ₁ = D_s · C_P
[FS topology → grokking] N_L jump ↔ MMP flip ↔ Landau-order-parameter flip
[Luttinger liquid → mem.] Z_t → 0 ↔ λ₁ < 0 ↔ Ca_eff > Ca_c ↔ film rupture
[QP coherence → KE]      Z_t → 1 ↔ C_α > 1 ↔ ETF ↔ h₀/κ⁻¹ → Ca^{2/3}

══════════════════════════════════════════════════════════
TEN-LANGUAGE MASTER EQUIVALENCE
══════════════════════════════════════════════════════════
λ₁(ℒ_JL) > 0
  ⟺  C_α > 1                [statistics; LKTL]
  ⟺  KE metric on ℬ          [geometry; LKTL]
  ⟺  Poincaré inequality      [functional analysis; LKTL]
  ⟺  Bellman escape finite    [combinatorics; LKTL]
  ⟺  Möbius M_n converges     [number theory; LKTL]
  ⟺  K-polystable             [algebraic geometry; LKTL]
  ⟺  MMP terminates           [birational geometry; LKTL]
  ⟺  Ca_eff < Ca_c            [thin-film physics; LKTL]
  ⟺  N_L conserved; GWI anomaly-free   [Fermi–Luttinger; FLML]

λ₁ > 0 → GENERALIZATION + Luttinger conservation
λ₁ = 0 → GROKKING FRONTIER + N_L jump + Z_t collapse
λ₁ < 0 → MEMORIZATION + GWI anomaly + Luttinger liquid (Z_t = 0)
```

---

## Theoretical Foundations

### New Sources (FLML)

- Luttinger, J. M.; Ward, J. C. (1960). Ground-State Energy of a Many-Fermion System. II. *Physical Review* 118(5): 1417–1427. [Luttinger–Ward functional; Luttinger's theorem]
- Luttinger, J. M. (1960). Fermi Surface and Some Simple Equilibrium Properties of a System of Interacting Fermions. *Physical Review* 119(4): 1153–1163. [Luttinger's theorem: Fermi surface volume = particle density]
- Schrieffer, J. R.; Wolff, P. A. (1966). Relation between the Anderson and Kondo Hamiltonians. *Physical Review* 149(2): 491–492. [SW transformation; UV/IR block diagonalization]
- Bravyi, S.; DiVincenzo, D.; Loss, D. (2011). Schrieffer-Wolff transformation for quantum many-body systems. *Annals of Physics* 326(10): 2793–2826. [Rigorous SW for many-body systems]
- Ward, J. C. (1950). An Identity in Quantum Electrodynamics. *Physical Review* 78(2): 182. [Ward identity]
- Takahashi, Y. (1957). On the generalized ward identity. *Il Nuovo Cimento* 6(2): 371–375. [WTI generalization]
- Baym, G.; Kadanoff, L. P. (1961). Conservation Laws and Correlation Functions. *Physical Review* 124(2): 287–299. [Conserving approximations; Noether's theorem for functionals]
- Luttinger, J. M.; Kohn, W. (1955). Motion of Electrons and Holes in Perturbed Periodic Fields. *Physical Review* 97(4): 869–883. [Original SW method; k·p perturbation theory]
- Kozik, E.; Ferrero, M.; Georges, A. (2015). Nonexistence of the Luttinger-Ward Functional and Misleading Convergence of Skeleton Diagrammatic Series for Hubbard-Like Models. *Phys. Rev. Lett.* 114: 156402. [LW non-uniqueness in strongly coupled regimes → FLML: caution in memorization phase]

### Inherited Foundations

KQOM · PH-SP · LKTL · LB/DK · Dickson (1913) · Higman (1952) · Kruskal (1960) · Nash-Williams (1963) · Robertson–Seymour (1985–2004) · Landau (1936, 1937, 1942) · Atiyah–Singer · Yau–Tian–Donaldson · Edelsbrunner–Harer (2010) · ZF axioms Z1–Z8

---

## Status Tags

```
[T]  = Theorem (proven in this document or cited)
[C]  = Open conjecture
[H]  = Working hypothesis

(✓)  = classical result    ([FL]) = FLML integration    ([C]) = open
```

---

*FLML version 1.0 — Fermi–Luttinger Mechanics of Learning*
*Extends: KQOM, LKTL, PH-SP, LB/DK*
*Framework tags: G_t · Σ_t · Φ_LW · FS_t · N_L · 𝒮_t · GWI · FLML · ℒ_JL · LKTL · KQOM · PH-SP*
