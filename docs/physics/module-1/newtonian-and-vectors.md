---
title: 1.1 Newtonian Foundations & Vector Mechanics
description: Aristotle vs. Galileo, Newton's Three Laws of Motion, particle idealization, principle of transmissibility, Parallelogram Law proof, and vector resultants.
---

# 1.1 Newtonian Foundations & Vector Mechanics

Welcome to **Physics (23IM/IA/IL102)**, instructed by **Dr. Sebin Devasia** (Department of Physics, PSG Institute of Advanced Studies). This course bridges classical physical principles with rigorous analytical mechanics, providing the engineering foundation necessary to analyze everything from micro-mechanisms to aerospace structures.

We begin our journey where modern engineering science was born: the transition from ancient intuition to Newtonian mechanics, formalized through the mathematical language of vector algebra.

---

## 1. Historical Foundations: Aristotle vs. Galileo

Engineering mechanics rests upon understanding why objects move—and why they remain stationary. To appreciate the Newtonian paradigm, we must examine the intellectual breakthrough that replaced two millennia of flawed intuition.

| Era & Thinker | Core Postulate | Key Transition / Mechanism |
| :--- | :--- | :--- |
| **Aristotle** *(384–322 B.C.)* | *"Natural state is rest"* — continuous external force is required to sustain motion. | Refuted experimentally by Galileo on smooth inclined planes. |
| **Galileo Galilei** *(1564–1642)* | **Law of Inertia** — in a vacuum without friction, uniform rectilinear motion persists indefinitely. | Axiomatized via fluxional calculus by Newton. |
| **Sir Isaac Newton** *(1642–1727)* | **Three Laws of Motion** — net force governs the time rate of change of momentum ($\mathbf{F} = \frac{d\mathbf{p}}{dt}$). | Foundation of classical analytical mechanics. |

### Aristotle's Flaw (384–322 B.C.)
For nearly two thousand years, Western natural philosophy accepted Aristotle's assertion that the "natural state" of terrestrial matter is rest. Aristotle posited:
- A body requires a continuous external mover (force) to maintain a steady speed.
- If the mover ceases to apply force, the body immediately comes to rest.

To explain why a thrown arrow continues through the air after leaving the bowstring, Aristotelians invented *antiperistasis*—the idea that displaced air rushes behind the projectile to push it forward. Similarly, a child pulling a toy wagon observes that the wagon halts the instant they release the handle. 

Aristotle's fundamental flaw was confusing an **environmental resistance (friction and drag)** with an **inherent requirement of motion**.

### Galileo's Frictionless Thought Experiment (1564–1642)
Galileo Galilei demolished Aristotle's view using idealized thought experiments (*Gedankenexperimente*) verified on smooth inclined planes:

1. **Downhill Ramp:** A ball rolling down an incline accelerates because gravity assists its motion.
2. **Uphill Ramp:** A ball rolling up an incline decelerates because gravity opposes its motion.
3. **Horizontal Surface:** By logical continuity, if the surface is horizontal, gravity neither accelerates nor decelerates the ball.
4. **Frictionless Limit:** If all surface roughness and air resistance could be eliminated, the ball would travel in a straight line at constant velocity **indefinitely** without any engine or pulling agent.

::: tip Galileo's Golden Insight
Rest and uniform rectilinear motion are dynamically identical states. Both represent zero net force ($\sum \mathbf{F} = \mathbf{0}$). An external force is required only to **change** the state of motion (to accelerate or decelerate), not to **maintain** it. The child pulling the toy wagon is merely supplying a force equal and opposite to the ground's frictional drag.
:::

---

## 2. Sir Isaac Newton's Three Laws of Motion

In *Philosophiae Naturalis Principia Mathematica* (1687), Sir Isaac Newton formalized Galileo's insight into three universal axioms governing particle mechanics.

### Newton's First Law (Law of Inertia)
> **Every body continues in its state of rest, or of uniform motion in a straight line, unless it is compelled to change that state by forces impressed upon it.**

Mathematically, in an inertial reference frame:
$$
\sum \mathbf{F} = \mathbf{0} \implies \mathbf{v} = \text{constant} \quad (\mathbf{a} = \mathbf{0})
$$

An **Inertial Reference Frame** is a coordinate system that is neither accelerating nor rotating relative to distant fixed stars. In such a frame, Newton's laws hold without introducing fictitious inertial forces.

### Newton's Second Law (Law of Momentum Change)
> **The rate of change of momentum of a body is directly proportional to the applied force and takes place in the direction of the straight line in which the force acts.**

Linear momentum $\mathbf{p}$ is defined as the product of mass and velocity:
$$
\mathbf{p} = m\mathbf{v}
$$

Newton expressed the second law in fluxional calculus as:
$$
\mathbf{F} = \frac{d\mathbf{p}}{dt} = \frac{d(m\mathbf{v})}{dt}
$$

For a particle of invariant mass $m$ ($dm/dt = 0$):
$$
\mathbf{F} = m \frac{d\mathbf{v}}{dt} = m\mathbf{a}
$$

::: info Conceptual Focus: The Circular Stone on a String
Consider a stone of mass $m$ whirling in a horizontal circle of radius $r$ at constant speed $v$.
- Is the momentum $\mathbf{p}$ constant? **No.** Although the scalar speed $v$ is constant, the direction of the velocity vector $\mathbf{v}$ continuously changes.
- Because $\frac{d\mathbf{v}}{dt} \ne \mathbf{0}$, an acceleration exists: the centripetal acceleration $\mathbf{a}_n = -\frac{v^2}{r}\mathbf{e}_r$, directed radially inward toward the rotation center.
- By Newton's second law, this acceleration demands a continuous net inward force: the cord tension $T = \frac{mv^2}{r}$. If the cord snaps ($T = 0$), the stone immediately flies off along the instantaneous tangent line, preserving its linear inertia per Newton's First Law.
:::

<LectureFigure
  src="/images/physics/mod1/mod1_circular_momentum.svg"
  caption="Newton's Second Law in circular motion: (a) perspective orbit with inward cord tension T = mv²/r and tangent velocity v; (b) top view showing centripetal acceleration aₙ and straight tangent fly-off when the cord snaps (T = 0)."
  slide="Mod 1 Part 1 · Slide 9"
  maxWidth="780px"
/>

### Newton's Third Law (Action and Reaction)
> **To every action there is always opposed an equal reaction; or, the mutual actions of two bodies upon each other are always equal, and directed to contrary parts.**

If body $A$ exerts a force $\mathbf{F}_{AB}$ on body $B$, then body $B$ simultaneously exerts an equal and opposite force $\mathbf{F}_{BA}$ on body $A$:
$$
\mathbf{F}_{AB} = -\mathbf{F}_{BA} \iff \mathbf{F}_{AB} + \mathbf{F}_{BA} = \mathbf{0}
$$

<LectureFigure
  src="/images/physics/mod1/mod1_spring_third_law.svg"
  caption="Newton's Third Law: equal and opposite action–reaction pairs (F and −F) in (a) a compressed coiled spring, (b) interlocked spring scales, and (c) Earth–Satellite mutual gravity."
  slide="Mod 1 Part 1 · Slide 10"
  maxWidth="840px"
/>

::: warning The Action-Reaction Fallacy: Why They Never Cancel
A frequent rookie trap in structural engineering is arguing: *"If action equals reaction ($\mathbf{F}_{AB} = -\mathbf{F}_{BA}$), why doesn't every force cancel out and prevent everything from ever moving?"*

**The Answer:** Action and reaction forces act on **two distinctly different physical bodies**.
- $\mathbf{F}_{AB}$ acts exclusively on **Body $B$**.
- $\mathbf{F}_{BA}$ acts exclusively on **Body $A$**.

When drawing a Free-Body Diagram (FBD) of body $B$, only forces acting **on** $B$ are drawn. You **never** place both $\mathbf{F}_{AB}$ and $\mathbf{F}_{BA}$ on the same free-body diagram! Furthermore, there is **zero time delay** between action and reaction—they exist simultaneously as mutual facets of a single interaction.
:::

---

## 3. Introductory Lecture Problems

The following four foundational problems from Dr. Sebin Devasia's lecture illustrate Newton's laws in concrete engineering contexts.

::: details Problem 1: Bicycle Braking Deceleration & Retarding Force
**Statement:** A cyclist and bicycle have a combined mass of $m = 63\text{ kg}$. While traveling along a horizontal straight track at an initial speed of $u = 8.5\text{ m/s}$, the rider applies the brakes, bringing the bicycle to a complete stop ($v = 0$) in a time duration of $\Delta t = 3.0\text{ s}$. Determine the average braking force exerted on the bicycle.

**Step-by-Step Solution:**
1. **Kinematics (Constant deceleration assumption):**
   $$
   a = \frac{v - u}{\Delta t} = \frac{0 - 8.5\text{ m/s}}{3.0\text{ s}} = -2.833\text{ m/s}^2
   $$
2. **Kinetics (Newton's Second Law):**
   $$
   F_{\text{brake}} = m a = (63\text{ kg})(-2.833\text{ m/s}^2) = -178.5\text{ N}
   $$
3. **Engineering Conclusion:**
   The retarding braking force has a magnitude of **$178.5\text{ N}$** and acts in the direction opposite to the bicycle's forward velocity.
:::

::: details Problem 2: Rifle Recoil Mechanics (Conservation of Momentum)
**Statement:** A firearm of mass $M = 25\text{ kg}$ rests on a frictionless horizontal mount and fires a projectile of mass $m = 30\text{ g} = 0.03\text{ kg}$ with a muzzle velocity of $v = 200\text{ m/s}$. Find the instantaneous recoil speed $V$ of the firearm.

**Step-by-Step Solution:**
1. **System Identification:** Consider firearm + bullet as a single closed system.
2. **External Forces:** Over the infinitesimal duration of the explosion, the horizontal net external force is zero ($\sum F_{\text{ext},x} = 0$).
3. **Conservation of Linear Momentum:**
   $$
   P_{\text{initial}} = P_{\text{final}} \implies 0 = M V + m v
   $$
4. **Solving for Recoil Velocity $V$:**
   $$
   V = -\frac{m v}{M} = -\frac{(0.03\text{ kg})(200\text{ m/s})}{25\text{ kg}} = -\frac{6.0}{25} = -0.24\text{ m/s}
   $$
5. **Engineering Conclusion:**
   The negative sign denotes that the firearm moves in the direction opposite to the projectile. The recoil speed is **$0.24\text{ m/s}$** (or $24\text{ cm/s}$).
:::

::: details Problem 3: Three Blocks in Contact on a Frictionless Plane
**Statement:** Three rectangular blocks with masses $m_1 = 10\text{ kg}$, $m_2 = 7\text{ kg}$, and $m_3 = 2\text{ kg}$ are placed in physical contact on a smooth, frictionless horizontal surface. A horizontal pushing force $P = 50\text{ N}$ is applied to the leftmost mass $m_1$. 
Calculate:
1. The common acceleration $a$ of the system.
2. The internal contact force between block 1 and block 2 ($F_{12}$).
3. The internal contact force between block 2 and block 3 ($F_{23}$).

**Step-by-Step Solution:**
1. **Whole-System Free-Body Diagram:**
   Because all three blocks move together with identical acceleration $a$:
   $$
   \sum F_x = (m_1 + m_2 + m_3)a \implies 50\text{ N} = (10 + 7 + 2)a = 19 a
   $$
   $$
   a = \frac{50}{19} \approx 2.632\text{ m/s}^2
   $$
2. **Isolating Block 3 (Rightmost):**
   The only horizontal force acting on block 3 is the normal contact force $F_{23}$ exerted by block 2:
   $$
   F_{23} = m_3 a = (2\text{ kg})(2.6316\text{ m/s}^2) = 5.263\text{ N}
   $$
3. **Isolating Block 2 (Middle):**
   Block 2 experiences $F_{12}$ pushing to the right and reaction $F_{23}$ pushing to the left:
   $$
   F_{12} - F_{23} = m_2 a \implies F_{12} = F_{23} + m_2 a
   $$
   $$
   F_{12} = 5.263\text{ N} + (7\text{ kg})(2.6316\text{ m/s}^2) = 5.263 + 18.421 = 23.684\text{ N}
   $$
4. **Verification via Block 1:**
   $$
   P - F_{12} = m_1 a \implies 50 - 23.684 = 26.316\text{ N} = (10\text{ kg})(2.6316\text{ m/s}^2) \quad \checkmark
   $$
5. **Engineering Conclusion:**
   Acceleration $a = \mathbf{2.63\text{ m/s}^2}$, contact forces $F_{12} = \mathbf{23.68\text{ N}}$, and $F_{23} = \mathbf{5.26\text{ N}}$. Notice how the internal contact force decreases along the line of transmission!
:::

::: details Problem 4: Calculus Kinematic Trajectory & Force Derivation
**Statement:** A particle of mass $m$ moves along a vertical axis (with the $+y$ axis oriented downward) such that its position as a function of time is given by:
$$
y(t) = ut + \frac{1}{2}gt^2
$$
where $u$ is the initial downward velocity and $g$ is the constant downward gravitational acceleration. Use differential calculus to determine the velocity, acceleration, and the net force acting on the particle.

**Step-by-Step Solution:**
1. **Instantaneous Velocity:** Differentiating position with respect to time:
   $$
   v(t) = \frac{dy}{dt} = \frac{d}{dt}\left(ut + \frac{1}{2}gt^2\right) = u + gt
   $$
2. **Instantaneous Acceleration:** Differentiating velocity with respect to time:
   $$
   a(t) = \frac{dv}{dt} = \frac{d}{dt}(u + gt) = +g
   $$
3. **Net Dynamic Force:** Applying Newton's Second Law along the downward $+y$ axis:
   $$
   F_{\text{net}} = m a = +m g
   $$
4. **Engineering Conclusion:**
   Because $+y$ points downward, the positive result $F_{\text{net}} = +mg$ represents a constant downward gravitational force of magnitude **$mg$**, producing a linear downward velocity growth rate of **$g$**.
:::

---

## 4. Branches of Mechanics & The Particle Idealization

Engineering Mechanics is the physical science that studies the state of rest or motion of bodies subjected to forces. It branches logically into:

| Primary Branch | Sub-Discipline | Core Scope & Governing Condition |
| :--- | :--- | :--- |
| **Rigid-Body Mechanics** | **Statics** | Equilibrium of non-deforming bodies at rest or uniform velocity ($\mathbf{a} = \mathbf{0}$, $\sum \mathbf{F} = \mathbf{0}$). |
| **Rigid-Body Mechanics** | **Dynamics — Kinematics** | Pure geometry of motion ($\mathbf{r}, \mathbf{v}, \mathbf{a}$) without reference to causative forces. |
| **Rigid-Body Mechanics** | **Dynamics — Kinetics** | Relates forces and moments to resulting accelerations and energy ($\mathbf{F} = m\mathbf{a}$, work–energy). |
| **Deformable-Body Mechanics** | *Mechanics of Materials* | Internal stress, strain, elasticity, and failure criteria of solid structures. |
| **Fluid Mechanics** | *Compressible & Incompressible* | Statics and dynamics of liquids and gases under pressure and viscous shear. |

### The Particle Idealization
In engineering mechanics, a **particle** is defined as an entity possessing mass $m$, but whose geometric dimensions are negligible compared to the radius of curvature of its trajectory or the dimensions of the system under study.

Treating a body as a particle carries a decisive mathematical consequence:
- Because its dimensions are zero, a particle has no geometric orientation or rotational inertia.
- All forces acting on a particle pass through the exact same spatial point: they are **concurrent forces**.
- Consequently, **moments and rotations do not exist for a particle**. The rotational equilibrium equation $\sum \mathbf{M} = \mathbf{0}$ is trivially satisfied, reducing particle statics entirely to linear translational equilibrium: $\sum \mathbf{F} = \mathbf{0}$.

Large bodies (such as a 100-ton locomotive, an Airbus A350 in flight, or a celestial body) are routinely idealized as particles whenever their overall trajectory matters far more than their internal stress or local pitch/yaw/roll rotations.

---

## 5. Forces & The Principle of Transmissibility

A **force** represents the action of one body upon another. It is fully specified by three distinct physical characteristics:
1. **Magnitude:** A scalar quantity measured in Newtons ($\text{N}$) or pounds ($\text{lb}$).
2. **Direction:** Composed of its spatial **line of action** (the infinite geometric line along which the force acts) and its **sense** (indicated by an arrowhead).
3. **Point of Application:** The specific spatial location where the force is applied to the body.

### Classification of Vectors
In mechanics, vectors are classified according to how their point of application may be shifted:

| Vector Type | Definition & Freedom | Physical Example |
| :--- | :--- | :--- |
| **Fixed (Bound) Vector** | Tied permanently to a specific point of application. Cannot be shifted without altering the physical phenomenon. | Stress and strain vectors at a point inside a deformed structural beam. |
| **Sliding Vector** | Can slide anywhere along its unique **line of action** without altering the external effect on a rigid body. | An external pushing or pulling force on a rigid chassis (**Principle of Transmissibility**). |
| **Free Vector** | Can be moved anywhere in space parallel to itself without change. | The couple moment $\mathbf{M}$, or angular velocity $\boldsymbol{\omega}$ of a rotating rigid body. |
| **Concurrent Vectors** | Multiple vectors whose lines of action all intersect at a single mutual point. | All forces acting on a particle. |

<LectureFigure
  src="/images/physics/mod1/mod1_vector_concurrent.svg"
  caption="Vector classification: (a) non-collinear vectors, (b–c) true collinear vectors sharing a single line of action in the same or opposite sense, and (d) concurrent forces intersecting at a common point O."
  slide="Mod 1 Part 1 · Slide 15"
  maxWidth="820px"
/>

### The Principle of Transmissibility
> **The condition of equilibrium or motion of a rigid body remains unchanged if a force $\mathbf{F}$ acting at a given point is replaced by a force of the same magnitude and direction, acting at a different point, provided both forces have the same line of action.**

| Loading Mode | Point of Application | External Rigid-Body Effect | Internal Stress State |
| :--- | :--- | :--- | :--- |
| **Pushing Force $\mathbf{F}$** | Rear point $A$ along line $AB$ | Identical net force $\mathbf{F}$ & moment $\mathbf{M}_O$ along line of action $AB$ | Places segment $AB$ in **compression** |
| **Pulling Force $\mathbf{F}$** | Front point $B$ along line $AB$ | Identical net force $\mathbf{F}$ & moment $\mathbf{M}_O$ along line of action $AB$ | Places segment $AB$ in **tension** |

Whether you push a stalled car from behind with $500\text{ N}$ at bumper point $A$, or attach a tow cable and pull with $500\text{ N}$ from hook point $B$ along the same horizontal line of action, the net acceleration of the rigid car is identical! 

*Crucial Caveat:* The Principle of Transmissibility applies **strictly to external rigid-body effects**. It does **not** apply to internal stress distribution. Pushing compresses the car's rear bumper, while pulling tensions the tow hook!

---

## 6. The Parallelogram Law & Triangle Rule

Vectors do not combine according to simple scalar arithmetic. If you pull a stake with $3\text{ N}$ north and $4\text{ N}$ east, the total force is not $7\text{ N}$, but $5\text{ N}$ at $36.87^\circ$ north of east (since $\tan^{-1}(3/4) = 36.87^\circ$).

Vector addition is governed by the **Parallelogram Law of Addition**, an experimental axiom first formulated by Simon Stevin (1586) and Sir Isaac Newton.

> **Parallelogram Law:** Two concurrent forces $\mathbf{P}$ and $\mathbf{Q}$ acting on a particle may be replaced by a single resultant force $\mathbf{R}$, which corresponds to the diagonal of a parallelogram having sides equal to $\mathbf{P}$ and $\mathbf{Q}$ drawn from the common point.

The **Triangle Rule** is the direct tip-to-tail equivalent: translate vector $\mathbf{Q}$ parallel to itself until its tail meets the tip of $\mathbf{P}$. The closing vector from the tail of $\mathbf{P}$ to the tip of $\mathbf{Q}$ is the resultant $\mathbf{R}$.

<LectureFigure
  src="/images/physics/mod1/mod1_resultants_infographic.svg"
  caption="Finding the Net Effect (Resultants): visual comparison of the Parallelogram Law (tail-to-tail diagonal) and the Triangle Rule (tip-to-tail chaining P followed by Q)."
  slide="Mod 1 Part 2 · Slide 3"
  maxWidth="840px"
/>

### Full Geometric Derivation via the Pythagorean Theorem

<LectureFigure
  src="/images/physics/mod1/mod1_parallelogram_proof.svg"
  caption="Geometric derivation of the Law of Cosines on parallelogram OACB showing forces P and Q, resultant diagonal R, included angle θ, inclination α, and perpendicular drop CD."
  slide="Mod 1 Part 1 · Slide 17"
  maxWidth="720px"
/>

Consider two concurrent forces $\mathbf{P}$ and $\mathbf{Q}$ originating from point $O$ with an included angle $\theta$ between their lines of action:
1. Let $\vec{OA} = \mathbf{P}$ along the horizontal reference axis (length $OA = P$).
2. Let $\vec{OB} = \mathbf{Q}$ inclined at angle $\theta$ above $OA$ (length $OB = Q$).
3. Complete parallelogram $OACB$ so that side $AC$ is parallel and equal to $\mathbf{Q}$ ($AC = Q$) and diagonal $\vec{OC} = \mathbf{R}$ is the resultant.
4. Extend baseline $OA$ horizontally and drop a perpendicular from vertex $C$ meeting the extended line at point $D$.

In right triangle $\triangle ADC$ (with exterior angle $\angle CAD = \theta$):
$$
AD = Q \cos\theta
$$
$$
CD = Q \sin\theta
$$

Now examine the large right triangle $\triangle ODC$:
- Base: $OD = OA + AD = P + Q \cos\theta$
- Height: $CD = Q \sin\theta$
- Hypotenuse: $OC = R$

Applying the Pythagorean Theorem to $\triangle ODC$:
$$
(OC)^2 = (OD)^2 + (CD)^2
$$
$$
R^2 = (P + Q \cos\theta)^2 + (Q \sin\theta)^2
$$

Expanding the algebraic terms:
$$
R^2 = P^2 + 2PQ\cos\theta + Q^2\cos^2\theta + Q^2\sin^2\theta
$$

Factoring $Q^2$ from the trigonometric terms:
$$
R^2 = P^2 + 2PQ\cos\theta + Q^2(\cos^2\theta + \sin^2\theta)
$$

Since $\cos^2\theta + \sin^2\theta = 1$, we obtain the general law of vector resultants:
$$
R = \sqrt{P^2 + Q^2 + 2PQ\cos\theta}
$$

### Direction of the Resultant ($\alpha$)
Let $\alpha$ be the angle between the resultant $\mathbf{R}$ and vector $\mathbf{P}$ ($\angle COD = \alpha$). In right triangle $\triangle ODC$:
$$
\tan\alpha = \frac{\text{Opposite}}{\text{Adjacent}} = \frac{CD}{OD} = \frac{Q \sin\theta}{P + Q \cos\theta}
$$
$$
\alpha = \tan^{-1}\left( \frac{Q \sin\theta}{P + Q \cos\theta} \right)
$$

### Law of Sines Formulation
In force triangle $\triangle OAC$ formed by $\mathbf{P}$, $\mathbf{Q}$, and $\mathbf{R}$, let $\alpha$ be the angle between $\mathbf{R}$ and $\mathbf{P}$ (opposite side $AC = Q$) and let $\beta = \theta - \alpha$ be the angle between $\mathbf{R}$ and $\mathbf{Q}$ (equal to $\angle ACO$, opposite side $OA = P$). Since the interior angle opposite $OC = R$ is $\angle OAC = 180^\circ - \theta$, the **Law of Sines** yields:
$$
\frac{P}{\sin\beta} = \frac{Q}{\sin\alpha} = \frac{R}{\sin(180^\circ - \theta)} = \frac{R}{\sin\theta}
$$

### Three Crucial Special Cases
1. **Collinear and Unidirectional ($\theta = 0^\circ$):**
   $$
   \cos 0^\circ = 1 \implies R = \sqrt{P^2 + Q^2 + 2PQ} = \sqrt{(P+Q)^2} = P + Q
   $$
   The forces add algebraically to maximum resultant.
2. **Collinear and Directly Opposing ($\theta = 180^\circ$):**
   $$
   \cos 180^\circ = -1 \implies R = \sqrt{P^2 + Q^2 - 2PQ} = \sqrt{(P-Q)^2} = |P - Q|
   $$
   The forces subtract algebraically to minimum resultant.
3. **Orthogonal Forces ($\theta = 90^\circ$):**
   $$
   \cos 90^\circ = 0 \implies R = \sqrt{P^2 + Q^2}, \quad \tan\alpha = \frac{Q}{P}
   $$
   Reduces immediately to the standard right-triangle Pythagorean relation.

### Case Study: Multi-Force Resultant & Rectangular Resolution
When multiple tugboats act simultaneously on an ocean liner, vector mechanics reduces the complex system of forces into a single equivalent resultant $\mathbf{R} = \sum \mathbf{F}$ that produces the exact same external rigid-body effect:

<LectureFigure
  src="/images/physics/mod1/mod1_tugboat_case_study.svg"
  caption="Case Study — Equivalent Tugboat Resultant: four concurrent tugboat forces P₁, P₂, P₃, and P₄ acting at bow O replaced by one equivalent resultant R = P₁ + P₂ + P₃ + P₄."
  slide="Mod 1 Part 2 · Slide 7"
  maxWidth="840px"
/>

Conversely, any single force $\mathbf{F}$ inclined at angle $\theta$ can be decomposed into two mutually perpendicular rectangular components $F_x = F\cos\theta$ and $F_y = F\sin\theta$—the analytical foundation we expand in Chapter 1.2:

<LectureFigure
  src="/images/physics/mod1/mod1_force_resolution.svg"
  caption="Preview of rectangular decomposition (expanded analytically in Chapter 1.2): resolving force F into orthogonal components Fₓ = F cos θ and Fᵧ = F sin θ."
  slide="Mod 1 Part 1 · Slide 19"
  maxWidth="800px"
/>

---

## 7. Interactive Laboratory: Parallelogram Force Lab

Experiment with the vector summation principles derived above. Adjust the slider values for force magnitudes $P$ and $Q$ and the included angle $\theta$. Toggle between the **Parallelogram Law**, the **Triangle Rule**, and **Rectangular Components** to watch the resultant vector $\mathbf{R}$ and angle $\alpha$ compute dynamically in real time.

<ParallelogramForceLab />

---

## 8. Chapter Summary & Formula Blueprint

| Physical Quantity / Law | Mathematical Expression | Key Condition / Note |
| :--- | :--- | :--- |
| **Newton's First Law** | $\sum \mathbf{F} = \mathbf{0} \implies \mathbf{v} = \text{const.}$ | Holds in Inertial Reference Frames |
| **Newton's Second Law** | $\mathbf{F} = \frac{d\mathbf{p}}{dt} = m\mathbf{a}$ | Invariant mass $m$ |
| **Newton's Third Law** | $\mathbf{F}_{AB} = -\mathbf{F}_{BA}$ | Simultaneous, acts on two distinct bodies |
| **Resultant Magnitude** | $R = \sqrt{P^2 + Q^2 + 2PQ\cos\theta}$ | Derived via $\triangle ODC$ Pythagorean proof |
| **Resultant Inclination** | $\tan\alpha = \frac{Q\sin\theta}{P + Q\cos\theta}$ | Measured relative to vector $\mathbf{P}$ |
| **Law of Sines** | $\frac{P}{\sin\beta} = \frac{Q}{\sin\alpha} = \frac{R}{\sin\theta}$ | Applied to force triangle $\triangle OAC$ ($\beta = \theta - \alpha$) |
