# Recap: From $F=ma$ to Quantum Fields

This page retraces the route from Newton's second law to quantum field theory in 21 steps. Each step is one of four kinds, and every step uses only the steps before it.

- A **classical** step rewrites $F=ma$ in a new form without adding any physics.
- An **empirical** step brings in a measured fact. There is one, the de Broglie relations, which carry Planck's constant $\hbar$.
- A **derived** step follows from earlier steps by calculation.
- A **postulate** is assumed rather than derived. There are two, steps 14 and 19.

We keep $\hbar$ explicit because it marks where the empirical input enters, and we set $c=1$ in the field steps.

```mermaid
flowchart TD
  A["1–9 Classical mechanics<br/>F = ma → Lagrangian → Hamiltonian → Poisson bracket → oscillator"]
  B["10 de Broglie relations<br/>(empirical)"]
  C["11–13 p̂ = −iħ∂ₓ and [x̂, p̂] = iħ<br/>(derived)"]
  D["14 Correspondence rule<br/>(postulate)"]
  E["15–16 Schrödinger equation, quantum oscillator<br/>(derived)"]
  F["17–18 Classical fields and modes<br/>(classical)"]
  G["19 Field commutator<br/>(postulate)"]
  H["20–21 Field quanta and Fock space<br/>(derived)"]
  A --> B --> C --> D --> E --> F --> G --> H
```

## Classical mechanics without new postulates

Steps 1 to 9 restate Newtonian mechanics in forms that carry over to quantum theory and to fields. None of them adds physics, and the chapter [Classical Mechanics](classical-mechanics.md) develops each one in detail.

### 1. Newton's second law

Newton's law $F=ma$ says that force causes acceleration. It works well for a few particles in Cartesian coordinates, but constraints make it awkward, because every constraint needs its own force, and it does not extend directly to fields or to quantum mechanics. Those limits motivate the reformulations that follow.

### 2. Kinetic and potential energy

Kinetic energy $T=\tfrac12 mv^2$ depends on velocity, and potential energy $V(x)$ depends on position. The force is $F=-dV/dx$, and for a closed system the total energy $E=T+V$ stays constant.

### 3. The Lagrangian and the action

The Lagrangian is $L(q,\dot q,t)=T-V$, and the action is its time integral $S=\int L\,dt$. The true path makes $S$ stationary. We take $T-V$ because only that sign makes this stationary condition reproduce $F=ma$, which step 4 checks.

### 4. The Euler–Lagrange equations

Requiring $\delta S=0$ gives

$$\frac{d}{dt}\frac{\partial L}{\partial\dot q_i}-\frac{\partial L}{\partial q_i}=0.$$

For $L=\tfrac12 m\dot x^2-V(x)$ this is $m\ddot x=-dV/dx$, which is $F=ma$. The equations hold in any coordinates $q_i$, so we can choose coordinates that build the constraints in and never write the constraint forces.

### 5. The Hamiltonian

Define the canonical momentum $p_i=\partial L/\partial\dot q_i$ and take the Legendre transform $H=\sum_i p_i\dot q_i-L$, written as a function of $q$ and $p$. For the standard Lagrangian of step 3, $H=T+V$, so the Hamiltonian is the total energy expressed through positions and momenta.

### 6. Hamilton's equations

The equations of motion become

$$\dot q_i=\frac{\partial H}{\partial p_i},\qquad \dot p_i=-\frac{\partial H}{\partial q_i}.$$

Each second-order equation from step 4 becomes two first-order equations, and $q$ and $p$ enter on nearly equal footing.

### 7. The Poisson bracket

For any two functions $A(q,p)$ and $B(q,p)$, define

$$\{A,B\}=\sum_i\left(\frac{\partial A}{\partial q_i}\frac{\partial B}{\partial p_i}-\frac{\partial A}{\partial p_i}\frac{\partial B}{\partial q_i}\right).$$

The bracket is antisymmetric and bilinear, and it satisfies the Jacobi identity. For the coordinates themselves it gives $\{q_i,p_j\}=\delta_{ij}$. This bracket is the algebraic structure that quantum mechanics will replace in step 14.

### 8. The Hamiltonian generates time evolution

For any quantity $f(q,p)$ without explicit time dependence, the chain rule and Hamilton's equations give

$$\dot f=\{f,H\}.$$

Setting $f=q_i$ returns $\dot q_i=\partial H/\partial p_i$, and setting $f=p_i$ returns $\dot p_i=-\partial H/\partial q_i$, so this one equation contains all of step 6.

### 9. The classical harmonic oscillator

For a mass on a spring,

$$H=\frac{p^2}{2m}+\frac12 m\omega^2 x^2.$$

Hamilton's equations give $\ddot x=-\omega^2 x$, so

$$x(t)=A\cos(\omega t+\theta),\qquad p(t)=-m\omega A\sin(\omega t+\theta).$$

The energy $E=\tfrac12 m\omega^2A^2$ depends on the amplitude and can take any non-negative value. Nothing here involves $\hbar$, discrete levels, or a wave function. The oscillator matters because any Hamiltonian quadratic in its variables separates into independent oscillators of this kind. Step 21 relies on that fact, since every mode of a free field turns out to be one of them.

## The empirical input

### 10. The de Broglie relations

Experiments on electron diffraction show that a particle of energy $E$ and momentum $p$ behaves as a wave with

$$E=\hbar\omega,\qquad p=\hbar k.$$

These are $E=hf$ and $\lambda=h/p$ written with $\hbar=h/2\pi$, $\omega=2\pi f$ and $k=2\pi/\lambda$. A free particle is then described by the plane wave

$$\psi(x,t)=e^{i(kx-\omega t)}=e^{i(px-Et)/\hbar}.$$

We measure $\hbar$; no classical argument produces it. Everything quantum from here on combines this input with the classical structure of steps 1 to 9. The chapter [Quantum Ideas](quantum-ideas.md#_8-what-sets-the-phase-matter-waves) motivates these relations.

## Quantum mechanics from de Broglie and the classical structure

### 11. The momentum operator

Differentiating the plane wave of step 10 in $x$ pulls out its momentum, $-i\hbar\,\partial_x\psi=p\,\psi$, so the operator whose eigenvalue is $p$ is

$$\hat p=-i\hbar\,\partial_x.$$

Because $p=\hbar k$ and $k$ is the spatial frequency of $e^{ikx}$, momentum measures how fast the phase of the wave turns along $x$. [First Quantization](first-quantization.md#_3-position-and-momentum-operators) works through this.

### 12. The energy operator

Differentiating in $t$ pulls out the energy, $i\hbar\,\partial_t\psi=E\,\psi$, so

$$\hat E=i\hbar\,\partial_t.$$

Substituting $\hat E$ and $\hat p$ into $E=p^2/2m$ gives the wave equation of a free particle. Step 15 adds a potential.

### 13. The canonical commutator

Position acts by multiplication, $\hat x\psi=x\psi$. Applying $\hat x\hat p$ and $\hat p\hat x$ to a test function and subtracting gives

$$[\hat x,\hat p]=i\hbar.$$

<details>
<summary>The computation</summary>

$$[\hat x,\hat p]\psi=x(-i\hbar\partial_x\psi)-(-i\hbar\partial_x)(x\psi)=i\hbar\psi.$$

</details>

This result is a direct computation from step 11 and needs no further assumption.

### 14. The correspondence rule

Compare step 13 with step 7. Classically $\{x,p\}=1$, and quantum mechanically $[\hat x,\hat p]=i\hbar$, so the commutator divided by $i\hbar$ reproduces the bracket for this pair. The correspondence rule extends that match to every pair of observables:

$$\{A,B\}\;\longrightarrow\;\frac{1}{i\hbar}[\hat A,\hat B].$$

For example, the classical angular-momentum brackets $\{L_i,L_j\}=\epsilon_{ijk}L_k$ become $[\hat L_i,\hat L_j]=i\hbar\epsilon_{ijk}\hat L_k$. Step 13 derived this rule for one pair, so applying it to all pairs is the first postulate. [First Quantization](first-quantization.md#_4-the-bracket-becomes-a-commutator) develops it.

### 15. The Schrödinger equation

Applying the correspondence rule (step 14) to the classical evolution law of step 8 gives the Heisenberg equation for any observable,

$$\frac{d\hat A}{dt}=\frac{1}{i\hbar}[\hat A,\hat H],\qquad \hat H=\frac{\hat p^2}{2m}+V(\hat x).$$

Moving the time dependence from the observables to the state gives the Schrödinger equation, which describes the same physics:

$$i\hbar\,\partial_t\psi=\hat H\psi=-\frac{\hbar^2}{2m}\partial_x^2\psi+V(x)\psi.$$

<details>
<summary>Checking that the two forms agree</summary>

If $i\hbar\,\partial_t|\psi\rangle=\hat H|\psi\rangle$, then $\partial_t\langle\psi|=-\tfrac{1}{i\hbar}\langle\psi|\hat H$ because $\hat H$ is Hermitian. For a fixed $\hat A$,

$$\frac{d}{dt}\langle\psi|\hat A|\psi\rangle=\frac{1}{i\hbar}\langle\psi|(\hat A\hat H-\hat H\hat A)|\psi\rangle=\frac{1}{i\hbar}\langle\psi|[\hat A,\hat H]|\psi\rangle,$$

which is the commutator law for every average.

</details>

For $V=0$ this is the equation of step 12. [First Quantization](first-quantization.md#_10-the-schrodinger-equation) reaches it from states of definite energy.

### 16. The quantum harmonic oscillator

Now apply steps 11 to 15 to the oscillator of step 9. To find its energy levels, combine $\hat x$ and $\hat p$ into

$$\hat a=\sqrt{\frac{m\omega}{2\hbar}}\left(\hat x+\frac{i\hat p}{m\omega}\right),\qquad \hat a^\dagger=\sqrt{\frac{m\omega}{2\hbar}}\left(\hat x-\frac{i\hat p}{m\omega}\right).$$

The commutator $[\hat x,\hat p]=i\hbar$ from step 13 gives $[\hat a,\hat a^\dagger]=1$, and the Hamiltonian becomes

$$\hat H=\hbar\omega\left(\hat a^\dagger\hat a+\tfrac12\right),\qquad E_n=\hbar\omega\left(n+\tfrac12\right),\quad n=0,1,2,\dots$$

<details>
<summary>The computation</summary>

Multiplying out,

$$\hat a^\dagger\hat a=\frac{m\omega}{2\hbar}\left(\hat x^2+\frac{\hat p^2}{m^2\omega^2}\right)+\frac{i}{2\hbar}[\hat x,\hat p]=\frac{\hat H}{\hbar\omega}-\frac12,$$

since $[\hat x,\hat p]=i\hbar$ and $\hat H=\hat p^2/2m+\tfrac12 m\omega^2\hat x^2$. The same expansion gives $[\hat a,\hat a^\dagger]=-\tfrac{i}{\hbar}[\hat x,\hat p]=1$.

</details>

Repeated raising builds the states,

$$|n\rangle=\frac{(\hat a^\dagger)^n}{\sqrt{n!}}|0\rangle.$$

The continuous classical energy of step 9 has become a ladder with equal spacing $\hbar\omega$. [The Harmonic Oscillator](harmonic-oscillator.md#_5-climbing-the-ladder) derives the ladder in full.

## Fields

### 17. Classical fields

A field assigns a quantity to every point of space and time. It can be a scalar $\phi(\mathbf x,t)$, a vector $A_\mu(\mathbf x,t)$, or a spinor $\psi(\mathbf x,t)$. One way to picture a field is as the continuum limit of a lattice of coupled oscillators, with one degree of freedom at each point. Its dynamics come from a Lagrangian density $\mathcal L(\phi,\partial_\mu\phi)$ and the action $S=\int\mathcal L\,d^4x$, in the same way that steps 3 and 4 gave a particle's dynamics. For the free scalar field, $\mathcal L=\tfrac12(\partial_\mu\phi)(\partial^\mu\phi)-\tfrac{m^2}{2\hbar^2}\phi^2$, and varying $S$ gives the Klein–Gordon equation

$$\left(\Box+\frac{m^2}{\hbar^2}\right)\phi=0.$$

[Action and Lagrangians](qft-action.md) builds these Lagrangians.

### 18. Modes

A free field obeys a linear wave equation, so any solution is a sum of independent normal modes. In open space these are plane waves $e^{i(\mathbf k\cdot\mathbf x-\omega_k t)}$, and in a box they are standing waves. Each mode is labeled by its wave vector $\mathbf k$, which corresponds to momentum $\hbar\mathbf k$, by its frequency $\omega_k$, and by its polarization or spin. Each mode is a pattern $u_k(\mathbf x)$ spread over all of space with a single time-dependent amplitude $q_k(t)$:

$$\phi(\mathbf x,t)=\sum_k q_k(t)\,u_k(\mathbf x).$$

Expanding in modes is a change of basis, from labeling the field by points to labeling it by wave vectors. [Fields and Quanta](qft.md#_2-a-classical-field-and-its-modes) introduces modes with pictures.

## Quantizing the field

### 19. The field commutator

To quantize the field we need an algebra for $\phi$ and its conjugate momentum. For the scalar field the conjugate momentum is $\pi=\partial\mathcal L/\partial\dot\phi=\dot\phi$, and the classical bracket is $\{\phi(\mathbf x),\pi(\mathbf y)\}=\delta^3(\mathbf x-\mathbf y)$. Following step 14, we impose at equal times

$$[\hat\phi(\mathbf x,t),\hat\pi(\mathbf y,t)]=i\hbar\,\delta^3(\mathbf x-\mathbf y),\qquad [\hat\phi,\hat\phi]=[\hat\pi,\hat\pi]=0.$$

At one point this matches step 13. The new assumption is that $\hat\phi$ and $\hat\pi$ commute at different points, which makes each point an independent degree of freedom. Steps 10 to 16 describe a single particle and cannot supply this, so it is the second postulate.

### 20. Quantizing point by point

With the commutator of step 19, $\hat\phi(\mathbf x)$ and $\hat\pi(\mathbf x)$ become operators, and the Hamiltonian of the free scalar field is

$$\hat H=\int\mathcal H\,d^3x,\qquad \mathcal H=\tfrac12\hat\pi^2+\tfrac12(\nabla\hat\phi)^2+\frac{m^2}{2\hbar^2}\hat\phi^2.$$

We call this quantization local because step 19 imposes the algebra point by point, and its delta function makes operators at different points commute. The gradient term $(\nabla\hat\phi)^2$ still couples neighbouring points, so $\hat H$ does not split into one oscillator per point.

### 21. Quantizing mode by mode

To separate the oscillators, change to the mode basis of step 18. Take real, orthonormal modes with $\int u_k u_{k'}\,d^3x=\delta_{kk'}$, such as standing waves in a box. The step-19 commutator then becomes one oscillator commutator per mode,

$$[\hat q_k,\hat\pi_{k'}]=i\hbar\,\delta_{kk'},$$

and the Hamiltonian separates into a sum of independent oscillators,

$$\hat H=\sum_k\left(\frac{\hat\pi_k^2}{2}+\frac{\omega_k^2\hat q_k^2}{2}\right),\qquad \omega_k^2=|\mathbf k|^2+\frac{m^2}{\hbar^2}.$$

<details>
<summary>The change of basis</summary>

Define $\hat q_k=\int u_k\hat\phi\,d^3x$ and $\hat\pi_k=\int u_k\hat\pi\,d^3x$. The delta function of step 19 collapses the double integral,

$$[\hat q_k,\hat\pi_{k'}]=i\hbar\int u_k u_{k'}\,d^3x=i\hbar\,\delta_{kk'}.$$

Substituting $\hat\phi=\sum_k\hat q_k u_k$ and $\hat\pi=\sum_k\hat\pi_k u_k$ into $\hat H$, orthonormality turns $\int\hat\pi^2$ into $\sum_k\hat\pi_k^2$ and $\int\hat\phi^2$ into $\sum_k\hat q_k^2$. Integrating the gradient term by parts and using $-\nabla^2u_k=|\mathbf k|^2u_k$ gives $\sum_k|\mathbf k|^2\hat q_k^2$.

</details>

Each term is the oscillator of step 9 with unit mass, so step 16 quantizes it. Define $\hat a_k$ and $\hat a_k^\dagger$ for each mode, with $[\hat a_k,\hat a_{k'}^\dagger]=\delta_{kk'}$, and the Hamiltonian becomes

$$\hat H=\sum_k\hbar\omega_k\left(\hat a_k^\dagger\hat a_k+\tfrac12\right),\qquad |n_k\rangle=\frac{(\hat a_k^\dagger)^{n_k}}{\sqrt{n_k!}}|0\rangle.$$

The sum of the constants $\tfrac12\hbar\omega_k$ diverges, and we measure energies from the vacuum so that it drops out.

Each step up a mode's ladder adds energy $\hbar\omega_k$. **A particle is a quantum of a mode.** It carries the energy $\hbar\omega_k$ and the spin or polarization of its mode. The vacuum $|0\rangle$ contains no quanta, $\hat a_k^\dagger$ creates one, and $\hat a_k$ removes one. We call the space of states with any number of quanta in each mode Fock space, and this structure is free quantum field theory. [Field Quantization](field-quantization.md) carries out the same construction with plane waves, which give each quantum the definite momentum $\hbar\mathbf k$, and then for the Dirac field, where anticommutators replace commutators.

---

Previous: [Field Quantization](./field-quantization.md)

Next: [Quantum Electrodynamics](./qed.md)
