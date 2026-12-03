---
title: 3.3 Axle Friction, Thrust Bearings, Disks & Rolling Resistance
description: Theoretical mechanics of journal bearings, circle of friction, thrust collar and disk friction, clutch torque capacity, and rolling resistance mechanisms.
---

# 3.3 Axle Friction, Thrust Bearings, Disks & Rolling Resistance

::: tip Pedagogical Objective
Rotating shafts, axles, clutches, and wheels represent the lifeblood of mechanical power transmission. In this chapter, we investigate the rotational counterparts of Coulomb friction:
1. **Journal Bearings & Axle Friction:** How a rotating shaft "climbs" the bearing wall, establishing the **Circle of Friction** whose radius is invariant to external loading.
2. **Thrust Bearings & Disk Clutches:** Formulating the torque capacity of annular collars and flat friction disks via continuous surface integration.
3. **Rolling Resistance:** Resolving the "Free-Wheel Paradox" through ground contact patch deformation, material hysteresis, and the dimensional coefficient of rolling resistance $b$.
:::

---

## 1. Journal Bearings vs. Thrust Bearings

Bearings support rotating machine shafts while constraining their motion:

| Design Attribute | Journal Bearings *(Radial Support)* | Thrust Bearings *(Axial Support)* |
| :--- | :--- | :--- |
| **Supported Load Direction** | **Radial (transverse)** load $\mathbf{W}$ acting perpendicular to the shaft axis | **Axial (longitudinal)** load $\mathbf{P}$ acting parallel to the shaft centerline |
| **Contact Geometry** | Cylindrical shaft/journal surface of radius $r$ inside a sleeve | Flat annular collars, end pivots, or clutch disks ($R_1 \le r \le R_2$) |
| **Frictional Resistance Law** | Couple governed by the **Circle of Friction**: $M_f = R\,r\sin\phi_k \approx W r \mu_k$ | Resisting torque found by integrating shear across concentric rings ($dA = 2\pi r\,dr$) |

---

## 2. Axle Friction & The Circle of Friction

Consider an axle (or shaft) of radius $r$ carrying a transverse load $\mathbf{W}$ and fitted loosely inside a fixed cylindrical journal bearing.

<LectureFigure
  src="/images/physics/mod3/mod3_journal_bearing.svg"
  caption="Journal bearing and axle friction under clockwise driving couple M: (a) shaft climbs the right-hand wall to contact point B with bearing reaction R tangent to the Circle of Friction (radius r sin φₖ ≈ r μₖ); (b) equivalent force–couple at center O."
  slide="Mod 3 · Slide 31"
  maxWidth="840px"
/>

### 2.1 The Phenomenon of Axle "Climb"
1. **At Rest:** When no driving torque is applied, the axle sits symmetrically at the lowest point of the bearing ($B_0$). The normal reaction from the bearing acts vertically upward along the line of centers.
2. **Impending & Steady Clockwise (CW) Rotation:** When a **clockwise** driving couple $M$ is applied, the shaft attempts to roll up the **right-hand wall** of the bearing until slipping begins at equilibrium contact point $B$.
3. **Equilibrium at Contact Point $B$:**
   At point $B$, the bearing exerts two mutually perpendicular contact forces on the shaft:
   - A normal reaction force $\mathbf{N}$ pointing radially inward (up-and-left) toward the shaft center $O$.
   - A tangential friction force $\mathbf{F}$ of magnitude $F = \mu_s N$ (at impending slip, or $F = \mu_k N$ during steady rotation) directed **up-and-right** tangent to the bearing wall, opposing the downward-left slipping of the rotating shaft rim so that $\mathbf{N} + \mathbf{F} = \mathbf{R}$ is vertically upward.
4. **The Contact Resultant $\mathbf{R}$:**
   The vector sum $\mathbf{R} = \mathbf{N} + \mathbf{F}$ is strictly vertical (balancing downward load $\mathbf{W}$) and makes an angle $\phi_s$ (or $\phi_k$ during steady rotation) with the normal radius vector $OB$:
   $$\tan\phi_s = \frac{F_m}{N} = \mu_s, \qquad \tan\phi_k = \frac{F_k}{N} = \mu_k$$

---

### 2.2 Derivation of the Circle of Friction

Drop a perpendicular from the center of the shaft $O$ to the line of action of resultant force $\mathbf{R}$. Let this perpendicular distance be $r_f$:

From the right-angled triangle formed by the center $O$, contact point $B$, and the line of action of $\mathbf{R}$:

$$r_f = r \sin\phi_s$$

For kinetic sliding (steady rotation):

$$r_f = r \sin\phi_k$$

For ordinary engineering metals where friction coefficients are small ($\mu \le 0.20$), $\sin\phi \approx \tan\phi = \mu$. Thus:

$$r_f \approx r \mu_s \quad (\text{or } r_f \approx r \mu_k)$$

::: info Critical Theorem: Invariance of the Circle of Friction
The circle of radius $r_f = r\sin\phi$ drawn concentric with the shaft center $O$ is known as the **Circle of Friction**.
- **The line of action of the bearing reaction $\mathbf{R}$ must always be tangent to the Circle of Friction.**
- **Independence of Load:** The radius $r_f$ depends **strictly** on the shaft radius $r$ and the coefficient of friction $\mu$. It is **completely independent** of the external load $W$ or driving torque $M$!
:::

#### Resisting Frictional Couple
Taking moments about the center $O$ of the shaft:

$$M_f = R \cdot r_f = R\,r\sin\phi_k \approx R\,r\,\mu_k$$

Where $R = W$ under pure transverse load.

---

### Step-by-Step Solution: Official Problem — Pulley on Shaft with Axle Friction
*(From PSG IAS Lecture Slide 37)*

A pulley of nominal diameter $4\text{ in.}$ (radius $R_p = 2\text{ in.}$) is mounted on a fixed shaft of diameter $2\text{ in.}$ (shaft radius $r = 1\text{ in.}$). The coefficient of static friction between the pulley bore and the shaft is $\mu_s = 0.20$. A load of $W = 500\text{ lb}$ hangs vertically from a rope on one side of the pulley.
Determine:
1. The vertical force $P_{\text{raise}}$ applied to the rope on the other side required to **raise** the load.
2. The vertical force $P_{\text{hold}}$ required to **hold** the load (preventing it from dropping).

<LectureFigure
  src="/images/physics/mod3/mod3_pulley_axle_problem.svg"
  caption="4-in. diameter pulley rotating on a 2-in. fixed shaft (μₛ = 0.20, friction circle radius 0.20 in.) supporting W = 500 lb: (a) raising the load shifts contact right to B (arms 2.20 in. and 1.80 in.); (b) holding the load shifts contact left to C (arms 1.80 in. and 2.20 in.)."
  slide="Mod 3 · Slide 37"
  maxWidth="840px"
/>

::: details Click to view Step-by-Step Solution

#### Step 1: Calculate the Radius of the Circle of Friction
- Shaft radius: $r = 1.0\text{ in.}$
- Static friction coefficient: $\mu_s = 0.20$
- Radius of friction circle:
  $$r_f \approx r \mu_s = (1.0\text{ in.})(0.20) = 0.20\text{ in.}$$
  *(Exact check: $\phi_s = \tan^{-1}(0.20) = 11.31^\circ \implies r_f = 1.0 \times \sin(11.31^\circ) = 0.1961\text{ in.} \approx 0.20\text{ in.}$)*

#### Step 2: Part (a) — Force $P_{\text{raise}}$ Required to Raise the Load
- To raise the load $W = 500\text{ lb}$ (hanging on the left), force $P$ pulls downward on the right.
- Impending rotation of the pulley is **clockwise**.
- The pulley bore climbs slightly to contact point $B$ on the upper-right of the fixed shaft so that the upward shaft reaction $\mathbf{R}$ opposes clockwise rotation. Its line of action passes **to the right** of center $O$, tangent to the circle of friction ($r_f = 0.20\text{ in.}$).
- Relative to the line of action of resultant reaction $\mathbf{R}$:
  - The moment arm of load $W$ increases to:
    $$d_W = R_p + r_f = 2.0 + 0.20 = 2.20\text{ in.}$$
  - The moment arm of pulling force $P$ decreases to:
    $$d_P = R_p - r_f = 2.0 - 0.20 = 1.80\text{ in.}$$

Taking moments about the line of action of resultant reaction $\mathbf{R}$ (eliminating unknown $R$):
$$\sum M_R = 0 \implies P_{\text{raise}} \cdot d_P = W \cdot d_W$$
$$P_{\text{raise}} \cdot (1.80) = (500) \cdot (2.20)$$
$$P_{\text{raise}} \cdot (1.80) = 1100$$
$$P_{\text{raise}} = \frac{1100}{1.80} = 611.11\text{ lb} \approx 611\text{ lb}$$

---

#### Step 3: Part (b) — Force $P_{\text{hold}}$ Required to Hold the Load
- When the load is on the verge of dropping on the left, impending rotation is **counter-clockwise**.
- Friction now acts in the opposite direction (contact shifts to point $C$), aiding the holding effort $P$!
- The line of action of reaction $\mathbf{R}$ shifts to the **left** of center $O$, tangent to the left side of the circle of friction.
- Moment arms relative to resultant $\mathbf{R}$:
  - The moment arm of load $W$ decreases to:
    $$d_W = R_p - r_f = 2.0 - 0.20 = 1.80\text{ in.}$$
  - The moment arm of holding force $P$ increases to:
    $$d_P = R_p + r_f = 2.0 + 0.20 = 2.20\text{ in.}$$

Taking moments about the line of action of $\mathbf{R}$:
$$\sum M_R = 0 \implies P_{\text{hold}} \cdot d_P = W \cdot d_W$$
$$P_{\text{hold}} \cdot (2.20) = (500) \cdot (1.80)$$
$$P_{\text{hold}} \cdot (2.20) = 900$$
$$P_{\text{hold}} = \frac{900}{2.20} = 409.09\text{ lb} \approx 409\text{ lb}$$

#### Comparison:
- Ideal frictionless pulley: $P = W = 500\text{ lb}$.
- Raising with axle friction: $P_{\text{raise}} = 611\text{ lb}$ ($+22\%$ penalty).
- Holding with axle friction: $P_{\text{hold}} = 409\text{ lb}$ (friction supports $91\text{ lb}$ of the load).
:::

---

## 3. Thrust Bearings & Disk Friction

Thrust bearings support an axial compressive load $P$ acting along the centerline of a rotating shaft.

::: info Annular Collar Contact Geometry
A rotating shaft transmits an axial compressive thrust $P$ along its centerline onto a flat annular collar bearing of **inner radius $R_1$** and **outer radius $R_2$**. Because sliding speed $v = \omega r$ and moment arm $r$ vary radially across the contact ring $A = \pi(R_2^2 - R_1^2)$, the total frictional torque must be evaluated by integrating concentric differential rings of radius $r$ and width $dr$.
:::

### 3.1 Derivation for Hollow Collar Bearing (Uniform Pressure Theory)
Consider a hollow annular bearing of inner radius $R_1$ and outer radius $R_2$ supporting total axial force $P$.
Assuming new, carefully fitted surfaces, the normal contact pressure $p$ is uniform across the entire contact area:

$$A = \pi(R_2^2 - R_1^2)$$

$$p = \frac{P}{A} = \frac{P}{\pi(R_2^2 - R_1^2)}$$

Now consider a differential ring element of radius $r$ and radial width $dr$:
- Differential area: $dA = 2\pi r\,dr$
- Differential normal compressive force:
  $$dN = p\,dA = \left[\frac{P}{\pi(R_2^2 - R_1^2)}\right](2\pi r\,dr) = \frac{2P}{R_2^2 - R_1^2}\,r\,dr$$
- Differential friction force tangent to ring:
  $$dF_k = \mu_k\,dN$$
- Differential resisting torque about shaft axis:
  $$dM = r\,dF_k = r(\mu_k\,dN) = \frac{2\mu_k P}{R_2^2 - R_1^2}\,r^2\,dr$$

Integrating from inner radius $R_1$ to outer radius $R_2$:

$$M = \int_{R_1}^{R_2} \frac{2\mu_k P}{R_2^2 - R_1^2}\,r^2\,dr = \frac{2\mu_k P}{R_2^2 - R_1^2} \left[\frac{r^3}{3}\right]_{R_1}^{R_2}$$

$$M = \frac{2}{3} \mu_k P \frac{R_2^3 - R_1^3}{R_2^2 - R_1^2}$$

---

### 3.2 Special Case: Solid Circular Pivot Bearing ($R_1 = 0$)
For a solid round shaft end of radius $R$ rotating against a flat step:
Substitute $R_1 = 0$ and $R_2 = R$:

$$M = \frac{2}{3} \mu_k P \frac{R^3}{R^2} = \frac{2}{3} \mu_k P R$$

The effective friction radius of a solid disk under uniform pressure is located at $\frac{2}{3}R$ from the center.

---

### 3.3 Multi-Plate Disk Clutches
In an automotive multi-plate clutch, torque is transmitted across $n$ pairs of contacting friction surfaces pressed together by an axial spring force $P$:

$$T_{\text{clutch}} = n \cdot M = \frac{2}{3} n\,\mu_k P \frac{R_2^3 - R_1^3}{R_2^2 - R_1^2}$$

Where $n$ is the total number of friction contact interfaces ($n = n_1 + n_2 - 1$ where $n_1, n_2$ are the numbers of driving and driven plates).

---

## 4. Wheel Friction & Rolling Resistance

### 4.1 The "Free-Wheel Paradox"
In elementary physics, a rigid circular cylinder or wheel of radius $r$ rolling without slipping on a perfectly rigid flat plane at constant velocity requires **zero towing force**:

$$\sum F_x = 0 \implies P = 0$$

Why, then, does every real vehicle coast to a halt unless engine power or pedaling is continuously supplied?

<LectureFigure
  src="/images/physics/mod3/mod3_rolling_resistance.svg"
  caption="Wheel rolling resistance caused by ground surface deformation: resultant reaction R acts at forward contact point B (offset b, angle α to vertical), requiring horizontal tractive pull P ≈ W b / r."
  slide="Mod 3 · Slide 35"
  maxWidth="620px"
/>

### 4.2 The Physical Mechanism: Ground Deformation & Hysteresis
Real materials are never perfectly rigid:
1. **Contact Patch Deformation:** Under vertical weight $W$, both the tire and the road surface deform, creating a flat contact patch.
2. **Asymmetric Pressure Profile:** As the wheel rolls forward, material at the front of the contact patch is being continuously compressed, while material at the rear is relaxing (expanding).
3. **Viscoelastic Hysteresis:** Due to internal damping and hysteresis, the expansion energy released at the rear is always less than the compression work absorbed at the front.
4. **Forward Shift of Normal Reaction:** Consequently, the center of pressure shifts forward in the direction of motion by a small distance $b$, called the **coefficient of rolling resistance**.

---

### 4.3 Mathematical Derivation of Rolling Resistance

Consider a wheel of radius $r$ carrying weight $W$, towed forward at constant speed by a horizontal tractive force $P$:
- The resultant ground reaction $\mathbf{R}$ acts at point $B$, located a horizontal distance $b$ ahead of the wheel centerline. Let $\alpha$ be the angle between radius $OB$ and the vertical ($\sin\alpha = b/r$), so the vertical moment arm of $P$ about $B$ is $r\cos\alpha$.
- Taking moments about point $B$ (the instantaneous point of ground support):

$$\sum M_B = 0 \implies P \cdot (r \cos\alpha) - W \cdot b = 0$$

For small deformations ($\alpha \ll 1 \implies \cos\alpha \approx 1$):

$$P \cdot r = W \cdot b \iff P = W \frac{b}{r}$$

::: warning Critical Distinction: Units of Coefficient $b$
Unlike the dimensionless Coulomb friction coefficients $\mu_s$ and $\mu_k$, the **coefficient of rolling resistance $b$ is a length** (measured in meters $\text{m}$ as the base SI unit, or commonly quoted in millimeters $\text{mm}$)!
- Typical values for $b$:
  - Steel railroad car wheel on steel rail: $b \approx 0.5\text{ mm} = 0.0005\text{ m}$
  - Car tire on smooth asphalt / concrete: $b \approx 1.2\text{ to }1.5\text{ mm}$
  - Car tire on gravel or soft soil: $b \approx 20\text{ to }50\text{ mm}$
  - Bicycle tire on smooth track: $b \approx 0.8\text{ mm}$
:::

---

## 5. Comparative Master Table

<LectureFigure
  src="/images/physics/mod3/mod3_rotation_summary.svg"
  caption="Managing Rotation — Comparative overview of rotational friction mechanisms: Journal Bearings (M ≈ W r μₖ), Thrust Bearings & Disk Clutches, and Rolling Resistance (P = W b / r)."
  slide="Mod 3 · Slide 36"
  maxWidth="860px"
/>

| Mechanism | Physical Origin | Governing Formula | Key Parameters |
| :--- | :--- | :--- | :--- |
| **Journal Bearing** *(Axle Friction)* | Rotating axle climbs bearing wall; tangential shear at rim | $M_f = W r \sin\phi_k \approx W r \mu_k$ | Circle of Friction radius $r_f = r\sin\phi_k \approx r\mu_k$ |
| **Thrust Bearing & Disk Clutch** | Continuous circumferential shear across annular ring | $M = \dfrac{2}{3}\mu_k P \dfrac{R_2^3 - R_1^3}{R_2^2 - R_1^2}$ | Inner/outer radii $R_1, R_2$; uniform contact pressure $p$ |
| **Rolling Resistance** *(Wheel Friction)* | Contact patch deformation & viscoelastic hysteresis | $P = W\dfrac{b}{r}, \quad M_{\text{resist}} = W b$ | Coefficient of rolling resistance $b$ *(length)*; wheel radius $r$ |

---

## 6. Worked Numerical Problem

### Worked Problem 3.4: Rolling Resistance of an Automobile
An electric car of total mass $m = 1600\text{ kg}$ has wheels of diameter $D = 640\text{ mm}$ (radius $r = 0.32\text{ m}$). The tires roll on a smooth concrete highway with a coefficient of rolling resistance $b = 1.2\text{ mm} = 0.0012\text{ m}$.
1. Calculate the steady horizontal tractive force $P$ required to overcome rolling resistance.
2. Determine the mechanical power required to maintain a cruising speed of $v = 100\text{ km/h}$ against rolling resistance alone.

::: details Click to view Step-by-Step Solution

#### Part 1: Horizontal Tractive Force $P$
- Weight of the automobile:
  $$W = m g = 1600 \times 9.81 = 15,696\text{ N}$$
- Wheel radius:
  $$r = \frac{D}{2} = \frac{0.640}{2} = 0.320\text{ m}$$
- Coefficient of rolling resistance:
  $$b = 1.2\text{ mm} = 0.0012\text{ m}$$
- Applying the rolling resistance moment equation:
  $$P = W \frac{b}{r} = 15,696 \times \left(\frac{0.0012}{0.320}\right) = 15,696 \times 0.00375 = 58.86\text{ N}$$

Only $58.86\text{ N}$ of force is needed to roll a $1.6$-ton vehicle on smooth concrete!

#### Part 2: Mechanical Power at $100\text{ km/h}$
- Convert velocity to SI units:
  $$v = 100\text{ km/h} = \frac{100}{3.6}\text{ m/s} \approx 27.78\text{ m/s}$$
- Mechanical power $P_{\text{power}}$ required (distinct from tractive force $P$):
  $$P_{\text{power}} = P \cdot v = (58.86\text{ N})\left(\frac{100}{3.6}\text{ m/s}\right) = 1635.0\text{ W} \approx 1.64\text{ kW}$$
- In horsepower:
  $$P_{\text{power}} = \frac{1635.0}{746} = 2.19\text{ hp}$$

At high highway speeds, aerodynamic air drag dominates total power consumption, but at low city speeds, rolling resistance constitutes the primary tractive load.
:::

---

## 7. Summary & Mastery Checklist

Confirm your mastery of Section 3.3 concepts:
- [x] Explain axle climb and prove that the circle of friction radius $r_f = r\sin\phi_k$ is independent of load $W$.
- [x] Calculate the raise and hold pulling forces for a pulley on a shaft with friction.
- [x] Derive the torque capacity of a hollow collar thrust bearing: $M = \frac{2}{3}\mu_k P \frac{R_2^3 - R_1^3}{R_2^2 - R_1^2}$.
- [x] State why rolling resistance occurs and explain why coefficient $b$ has dimensions of length.
- [x] Calculate tractive towing force and power dissipated in rolling systems.
