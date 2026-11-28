# System Model Derivation

This document derives the plant model used for controller and estimator design. Every assumption is listed explicitly; where the hardware violates one, the gap is discussed in the README's model-vs-reality section.

## Hardware

Pololu #4751 gearmotor: 12 V brushed DC motor with an 18.75:1 gearbox (exact ratio $`\frac{25 \cdot 30 \cdot 30}{10 \cdot 10 \cdot 12} = 18.75`$, three gear stages) and a 64 CPR quadrature encoder on the motor shaft (1200 counts per output revolution).

## Notation

All quantities in SI units. Subscript $\mathrm{m}$ denotes the motor side of the gearbox, $\mathrm{out}$ the output (arm) side.

| Symbol | Meaning | Units | Side |
|---|---|---|---|
| $V$ | Average armature voltage applied by the driver | V | — |
| $i$ | Armature current | A | — |
| $R$ | Resistance of the full armature loop (winding, brushes, driver switches, wiring) | Ω | — |
| $L$ | Armature inductance (lumped) | H | — |
| $e_\mathrm{b}$ | Back-EMF | V | — |
| $K_\mathrm{t}$ | Torque constant | N·m/A | motor |
| $K_\mathrm{e}$ | Back-EMF constant | V·s/rad | motor |
| $\theta_\mathrm{m}, \omega_\mathrm{m}$ | Rotor angle, angular velocity | rad, rad/s | motor |
| $\theta_\mathrm{out}, \omega_\mathrm{out}$ | Output shaft (arm) angle, angular velocity | rad, rad/s | output |
| $J_\mathrm{m}$ | Rotor inertia (includes gearbox internals) | kg·m² | motor |
| $J_\mathrm{arm}$ | Arm inertia | kg·m² | output |
| $b_\mathrm{m}$ | Viscous friction, motor bearings and brushes | N·m·s/rad | motor |
| $b_\mathrm{out}$ | Viscous friction, output bearing | N·m·s/rad | output |
| $\tau_\mathrm{g}$ | Reaction torque of the gearbox on the pinion | N·m | motor |
| $\tau_\mathrm{d}$ | External disturbance torque on the arm | N·m | output |
| $N$ | Gear ratio, $N = 18.75$ | — | — |
| $J_\mathrm{eq}, b_\mathrm{eq}$ | Inertia and friction referred to the motor shaft | kg·m², N·m·s/rad | motor |

## Assumptions

1. **Averaged PWM.** The driver applies a PWM voltage; it is treated as its average $V = D\,V_\mathrm{s}$ (duty times supply). Valid when the PWM period is much shorter than the electrical time constant, $T_\mathrm{PWM} \ll L/R$, and the driver operates in slow-decay (brake) mode so the current does not reach zero within a PWM period.
2. **Lumped, constant electrical parameters.** $R$, $L$, $K_\mathrm{t}$, $K_\mathrm{e}$ are constants. In reality $L$ varies with rotor position and current, and commutation causes torque and back-EMF ripple.
3. **Ideal gearbox.** Rigid, lossless, no backlash.
4. **Linear viscous friction.** Friction torque is proportional to speed. Coulomb (static) friction is omitted here and added later as a nonlinear term in simulation.
5. **No gravity load.** The arm rotates in a horizontal plane.
6. **Output inferred from the motor encoder.** The model output is $y_\mathrm{out} = \theta_\mathrm{out} = \theta_\mathrm{m}/N$. This is not an independent measurement of the arm: backlash between the encoder and the arm is invisible to it.

## 1. Electrical equation

![Armature circuit](figures/motor-model.png)

The armature is a single series loop: the driver voltage $V$, the loop resistance $R$, the inductance $L$, and the back-EMF $e_\mathrm{b}$, a voltage source that depends on rotor speed:

$$e_\mathrm{b} = K_\mathrm{e}\,\omega_\mathrm{m}$$

By Kirchhoff's voltage law, the source voltage equals the sum of the voltage drops around the loop:

$$V = R\,i + L\frac{\mathrm{d}i}{\mathrm{d}t} + K_\mathrm{e}\,\omega_\mathrm{m}$$

$$\boxed{L\frac{\mathrm{d}i}{\mathrm{d}t} = V - R\,i - K_\mathrm{e}\,\omega_\mathrm{m}}$$

## 2. Origin of $K_\mathrm{t}$ and $K_\mathrm{e}$

A conductor of length $\ell$ carrying current $i$ perpendicular to a magnetic field $B$ experiences the Lorentz force $F = B\,i\,\ell$. With $n$ active conductors at radius $r$ from the shaft, the electromagnetic torque is

$$\tau = (n\,B\,\ell\,r)\,i = K_\mathrm{t}\,i$$

A conductor moving at speed $v = r\,\omega_\mathrm{m}$ through the same field generates a voltage $B\,\ell\,v$, so the back-EMF is $(n\,B\,\ell\,r)\,\omega_\mathrm{m} = K_\mathrm{e}\,\omega_\mathrm{m}$ (with $n$ counting conductors in series between the brushes). Both constants come from the same geometry; Section 5 proves $K_\mathrm{t} = K_\mathrm{e}$ from conservation of energy.

## 3. Mechanical equations

![Free-body diagram of the gear mesh](figures/fbd-gear-mesh.png)

The rotor and the arm are treated as two separate bodies connected through the gearbox. Newton's second law for rotation is applied to each:

$$\sum \tau = J\,\frac{\mathrm{d}\omega}{\mathrm{d}t}$$

### 3.1 Rotor (motor side)

Torques acting on the rotor:

- $K_\mathrm{t}\,i$: electromagnetic torque, drives the rotor.
- $b_\mathrm{m}\,\omega_\mathrm{m}$: viscous friction, opposes motion.
- $\tau_\mathrm{g}$: reaction torque from the first gear pushing back on the pinion, opposes motion.

$$J_\mathrm{m}\frac{\mathrm{d}\omega_\mathrm{m}}{\mathrm{d}t} = K_\mathrm{t}\,i - b_\mathrm{m}\,\omega_\mathrm{m} - \tau_\mathrm{g}$$

$\tau_\mathrm{g}$ exists only because the rotor is connected to a load. It is an internal force of the full system and is eliminated in Section 3.4.

### 3.2 Gearbox

At the mesh, the pinion (radius $r_1$) and the gear (radius $r_2$) exert equal and opposite tooth forces $F$ on each other. Torque on each body is force times radius:

$$\tau_\mathrm{g} = F\,r_1, \qquad \tau_\mathrm{out} = F\,r_2 = \frac{r_2}{r_1}\,\tau_\mathrm{g} = N\,\tau_\mathrm{g}$$

The tooth surfaces move together at the contact point, so their surface speeds are equal:

$$r_1\,\omega_\mathrm{m} = r_2\,\omega_\mathrm{out} \quad\Rightarrow\quad \omega_\mathrm{m} = N\,\omega_\mathrm{out}$$

Equivalently, for an ideal gearbox power in equals power out, $\tau_\mathrm{g}\,\omega_\mathrm{m} = \tau_\mathrm{out}\,\omega_\mathrm{out}$, which gives the same result. For the three-stage gearbox the stage ratios multiply: $2.5 \cdot 3 \cdot 2.5 = 18.75$.

### 3.3 Arm (output side)

Torques acting on the output gear and arm:

- $N\,\tau_\mathrm{g}$: torque from the pinion through the gearbox, drives the arm.
- $b_\mathrm{out}\,\omega_\mathrm{out}$: viscous friction in the output bearing, opposes motion.
- $\tau_\mathrm{d}$: external disturbance (an added mass or a hand push), opposes motion under this sign convention.

$$J_\mathrm{arm}\frac{\mathrm{d}\omega_\mathrm{out}}{\mathrm{d}t} = N\,\tau_\mathrm{g} - b_\mathrm{out}\,\omega_\mathrm{out} - \tau_\mathrm{d}$$

### 3.4 Eliminating the reaction torque

Solving the arm equation for $\tau_\mathrm{g}$:

$$\tau_\mathrm{g} = \frac{1}{N}\left(J_\mathrm{arm}\frac{\mathrm{d}\omega_\mathrm{out}}{\mathrm{d}t} + b_\mathrm{out}\,\omega_\mathrm{out} + \tau_\mathrm{d}\right)$$

Substituting $\omega_\mathrm{out} = \omega_\mathrm{m}/N$:

$$\tau_\mathrm{g} = \frac{J_\mathrm{arm}}{N^2}\frac{\mathrm{d}\omega_\mathrm{m}}{\mathrm{d}t} + \frac{b_\mathrm{out}}{N^2}\,\omega_\mathrm{m} + \frac{\tau_\mathrm{d}}{N}$$

Substituting into the rotor equation and collecting terms:

$$\underbrace{\left(J_\mathrm{m} + \frac{J_\mathrm{arm}}{N^2}\right)}_{J_\mathrm{eq}}\frac{\mathrm{d}\omega_\mathrm{m}}{\mathrm{d}t} = K_\mathrm{t}\,i - \underbrace{\left(b_\mathrm{m} + \frac{b_\mathrm{out}}{N^2}\right)}_{b_\mathrm{eq}}\omega_\mathrm{m} - \frac{\tau_\mathrm{d}}{N}$$

The output-side inertia and friction are reduced by $N^2$ (one factor of $N$ from the speed relation, one from the torque relation), while the disturbance is reduced by $N$ only.

## 4. Complete model

$$L\frac{\mathrm{d}i}{\mathrm{d}t} = V - R\,i - K_\mathrm{e}\,\omega_\mathrm{m}$$

$$J_\mathrm{eq}\frac{\mathrm{d}\omega_\mathrm{m}}{\mathrm{d}t} = K_\mathrm{t}\,i - b_\mathrm{eq}\,\omega_\mathrm{m} - \frac{\tau_\mathrm{d}}{N}$$

$$\frac{\mathrm{d}\theta_\mathrm{m}}{\mathrm{d}t} = \omega_\mathrm{m}$$

## 5. Energy check: $K_\mathrm{t} = K_\mathrm{e}$

Multiplying each equation by its flow variable turns it into a power balance.

**Electrical side** (multiply by $i$):

$$V\,i = R\,i^2 + L\,i\frac{\mathrm{d}i}{\mathrm{d}t} + K_\mathrm{e}\,\omega_\mathrm{m}\,i$$

- $V\,i$: power the driver puts into the motor.
- $R\,i^2$: power dissipated as heat in the loop resistance.
- $L\,i\,\frac{\mathrm{d}i}{\mathrm{d}t} = \frac{\mathrm{d}}{\mathrm{d}t}\left(\tfrac{1}{2}L\,i^2\right)$: rate of change of magnetic energy stored in the inductance.
- $K_\mathrm{e}\,\omega_\mathrm{m}\,i$: power the electrical side gives up to the back-EMF.

**Mechanical side** (multiply by $\omega_\mathrm{m}$, with $\tau_\mathrm{d} = 0$):

$$K_\mathrm{t}\,i\,\omega_\mathrm{m} = J_\mathrm{eq}\,\omega_\mathrm{m}\frac{\mathrm{d}\omega_\mathrm{m}}{\mathrm{d}t} + b_\mathrm{eq}\,\omega_\mathrm{m}^2$$

- $K_\mathrm{t}\,i\,\omega_\mathrm{m}$: power the mechanical side receives from the electromagnetic torque.
- $J_\mathrm{eq}\,\omega_\mathrm{m}\,\frac{\mathrm{d}\omega_\mathrm{m}}{\mathrm{d}t} = \frac{\mathrm{d}}{\mathrm{d}t}\left(\tfrac{1}{2}J_\mathrm{eq}\,\omega_\mathrm{m}^2\right)$: rate of change of kinetic energy.
- $b_\mathrm{eq}\,\omega_\mathrm{m}^2$: power dissipated as heat by friction.

**Combining** the two, keeping $K_\mathrm{t}$ and $K_\mathrm{e}$ as separate symbols:

$$V\,i = R\,i^2 + b_\mathrm{eq}\,\omega_\mathrm{m}^2 + \frac{\mathrm{d}}{\mathrm{d}t}\left(\tfrac{1}{2}L\,i^2 + \tfrac{1}{2}J_\mathrm{eq}\,\omega_\mathrm{m}^2\right) + \omega_\mathrm{m}\,i\,(K_\mathrm{e} - K_\mathrm{t})$$

Conservation of energy requires the input power to go only into heat and stored energy. This must hold at every operating point, for any $\omega_\mathrm{m}$ and $i$. Since $\omega_\mathrm{m}\,i$ is not identically zero, the last term vanishes only if

$$K_\mathrm{t} = K_\mathrm{e}$$

This equality holds in SI units. The model contains no gearbox-loss term (Assumption 3); a real gearbox dissipates power in the meshes, which is why a torque constant inferred from output-shaft stall torque comes out smaller than $K_\mathrm{e}$.

## 6. State-space model

Vectors are written in lowercase bold italic and matrices in uppercase bold italic; scalars in plain italic.

State, input and output:


$$
\boldsymbol{x} = \begin{bmatrix} \theta_\mathrm{m} \\ \omega_\mathrm{m} \\ i \end{bmatrix}, \qquad
\boldsymbol{u} = \begin{bmatrix} V \\ \tau_\mathrm{d} \end{bmatrix}, \qquad
y_\mathrm{out} = \theta_\mathrm{out} = \frac{\theta_\mathrm{m}}{N}
$$

Solving each equation of Section 4 for its derivative:


$$
\begin{aligned}
\frac{\mathrm{d}\theta_\mathrm{m}}{\mathrm{d}t} &= \omega_\mathrm{m} \\
\frac{\mathrm{d}\omega_\mathrm{m}}{\mathrm{d}t} &= -\frac{b_\mathrm{eq}}{J_\mathrm{eq}}\,\omega_\mathrm{m} + \frac{K_\mathrm{t}}{J_\mathrm{eq}}\,i - \frac{1}{N J_\mathrm{eq}}\,\tau_\mathrm{d} \\
\frac{\mathrm{d}i}{\mathrm{d}t} &= -\frac{K_\mathrm{e}}{L}\,\omega_\mathrm{m} - \frac{R}{L}\,i + \frac{1}{L}\,V
\end{aligned}
$$

In the form $`\dot{\boldsymbol{x}} = \boldsymbol{A}\,\boldsymbol{x} + \boldsymbol{B}\,\boldsymbol{u}`$, $`y_\mathrm{out} = \boldsymbol{C}_\mathrm{out}\,\boldsymbol{x} + \boldsymbol{D}\,\boldsymbol{u}`$:

$$
\boldsymbol{A} = \begin{bmatrix}
0 & 1 & 0 \\[6pt]
0 & -\dfrac{b_\mathrm{eq}}{J_\mathrm{eq}} & \dfrac{K_\mathrm{t}}{J_\mathrm{eq}} \\[6pt]
0 & -\dfrac{K_\mathrm{e}}{L} & -\dfrac{R}{L}
\end{bmatrix}, \qquad
\boldsymbol{B} = \begin{bmatrix}
0 & 0 \\[6pt]
0 & -\dfrac{1}{N J_\mathrm{eq}} \\[6pt]
\dfrac{1}{L} & 0
\end{bmatrix}
$$

$$
\boldsymbol{C}_\mathrm{out} = \begin{bmatrix} \dfrac{1}{N} & 0 & 0 \end{bmatrix}, \qquad
\boldsymbol{D} = \begin{bmatrix} 0 & 0 \end{bmatrix}
$$

**Remarks.**

- The first column of $`\boldsymbol{A}`$ is zero: no state's derivative depends on $\theta_\mathrm{m}$, because nothing in the plant pulls the rotor toward a particular angle. $`\boldsymbol{A}`$ therefore has an eigenvalue at $s = 0$ (the integrator from $\omega_\mathrm{m}$ to $\theta_\mathrm{m}$), and in open loop a constant disturbance makes the angle drift without bound.
- The remaining two eigenvalues come from the lower-right $2 \times 2$ block, the coupled speed–current subsystem. Comparing them determines whether a reduced second-order model is adequate.
- The encoder quantization step in output units is $2\pi/1200$ rad ($0.3^\circ$).

## 7. Transfer function

To be added.