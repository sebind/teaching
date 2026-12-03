---
title: 23IM102 — Physics (Engineering Mechanics)
description: Course overview, 5-module syllabus, master formula sheet, S-M-A-R&T protocol, and interactive labs directory for 23IM102 Physics at PSG IAS.
---

# 23IM102: Physics (Engineering Mechanics)
### Course Overview, Syllabus & Academic Roadmap

<div class="instructor-profile-card">
  <div class="instructor-avatar">SD</div>
  <div class="instructor-details">
    <h3>Dr. Sebin Devasia</h3>
    <p>Course Instructor · Department of Physics, PSG Institute of Advanced Studies</p>
    <a href="mailto:seb@psgias.ac.in" class="instructor-email">✉ seb@psgias.ac.in</a>
  </div>
</div>

Welcome to **23IM102 – Physics**, the foundational engineering mechanics curriculum at **PSG Institute of Advanced Studies**. This course bridges classical Newtonian physics with practical mechanical and aerospace engineering applications, emphasizing rigorous vector mathematics, free-body diagram isolation, energy conservation methods, impulse-momentum dynamics, and computational simulation.

---

## Course Modules

<script setup>
import { withBase } from 'vitepress'
</script>

<div class="portal-grid">
  <!-- Module 1 -->
  <a :href="withBase('/physics/module-1/newtonian-and-vectors')" class="portal-card">
    <div class="portal-card-header">
      <span class="portal-card-badge physics">Module 1</span>
      <span class="portal-code-pill">4 Chapters · 2 Labs</span>
    </div>
    <h3 class="portal-card-title">Statics of Particles</h3>
    <p class="portal-card-desc">
      Newtonian foundations, vector operations, parallelogram law, 2D force resolution, concurrent equilibrium, free-body diagram protocol, and 3D forces in space with direction cosines.
    </p>
    <div class="portal-card-footer">
      <span>Chapters 1.1 – 1.4 &amp; Quiz</span>
      <span>Open Module →</span>
    </div>
  </a>

  <!-- Module 2 -->
  <a :href="withBase('/physics/module-2/rectilinear-and-graphical')" class="portal-card">
    <div class="portal-card-header">
      <span class="portal-card-badge physics">Module 2</span>
      <span class="portal-code-pill">4 Chapters · 3 Labs</span>
    </div>
    <h3 class="portal-card-title">Kinematics of Particles</h3>
    <p class="portal-card-desc">
      Calculus of rectilinear motion, motion curves integration, multi-particle dependent pulley constraints, projectile motion with hodograph analysis, polar coordinates, and pure rolling cycloid kinematics.
    </p>
    <div class="portal-card-footer">
      <span>Chapters 2.1 – 2.4 &amp; Quiz</span>
      <span>Open Module →</span>
    </div>
  </a>

  <!-- Module 3 -->
  <a :href="withBase('/physics/module-3/newtons-law-and-dalembert')" class="portal-card">
    <div class="portal-card-header">
      <span class="portal-card-badge physics">Module 3</span>
      <span class="portal-code-pill">4 Chapters · 1 Lab</span>
    </div>
    <h3 class="portal-card-title">Kinetics: Newton's 2nd Law &amp; Friction</h3>
    <p class="portal-card-desc">
      Newton's second law, D'Alembert's dynamic equilibrium principle, Coulomb dry friction, slipping vs tipping, wedges, square-thread power screws, Capstan belt friction, journal bearings, disk friction, and rolling resistance.
    </p>
    <div class="portal-card-footer">
      <span>Chapters 3.1 – 3.4 &amp; Quiz</span>
      <span>Open Module →</span>
    </div>
  </a>

  <!-- Module 4 -->
  <a :href="withBase('/physics/module-4/work-and-kinetic-energy')" class="portal-card">
    <div class="portal-card-header">
      <span class="portal-card-badge physics">Module 4</span>
      <span class="portal-code-pill">3 Chapters · 1 Lab</span>
    </div>
    <h3 class="portal-card-title">Kinetics: Energy Methods</h3>
    <p class="portal-card-desc">
      Work of variable forces, scalar kinetic energy, principle of work and energy, gravitational and elastic potential energy, mechanical energy conservation, instantaneous power, and mechanical efficiency.
    </p>
    <div class="portal-card-footer">
      <span>Chapters 4.1 – 4.3 &amp; Quiz</span>
      <span>Open Module →</span>
    </div>
  </a>

  <!-- Module 5 -->
  <a :href="withBase('/physics/module-5/impulse-and-momentum')" class="portal-card">
    <div class="portal-card-header">
      <span class="portal-card-badge physics">Module 5</span>
      <span class="portal-code-pill">3 Chapters · 3 Labs</span>
    </div>
    <h3 class="portal-card-title">Kinetics: Momentum Methods</h3>
    <p class="portal-card-desc">
      Impulse-momentum theorem, conservation of linear momentum, direct, oblique, and constrained central impacts, coefficient of restitution <em>e</em>, multi-principle pendulum impacts, and SMART kinetics synthesis.
    </p>
    <div class="portal-card-footer">
      <span>Chapters 5.1 – 5.3 &amp; Quiz</span>
      <span>Open Module →</span>
    </div>
  </a>
</div>

---

## Master Formula Quick-Reference Sheet

Use this condensed exam revision table to compare governing equations across all five modules of **23IM102**:

::: details Click to expand Complete 5-Module Formula Sheet

| Module | Core Principle | Governing Equations | Key Conditions & Bounds |
| :---: | :--- | :--- | :--- |
| **1** | **Parallelogram Law &amp; 2D/3D Equilibrium** | $R = \sqrt{P^2 + Q^2 + 2PQ\cos\theta}$, $\;\sum \mathbf{F} = \mathbf{0}$<br>$\mathbf{F} = F(\cos\theta_x\mathbf{i} + \cos\theta_y\mathbf{j} + \cos\theta_z\mathbf{k})$ | $\cos^2\theta_x + \cos^2\theta_y + \cos^2\theta_z = 1$<br>Cables sustain tension only ($T \ge 0$). |
| **2** | **Particle Kinematics (Rectilinear, Path &amp; Polar)** | $v = \frac{dx}{dt},\; a = \frac{dv}{dt} = v\frac{dv}{dx}$<br>$\mathbf{a} = \dot{v}\mathbf{e}_t + \frac{v^2}{\rho}\mathbf{e}_n = (\ddot{r} - r\dot{\theta}^2)\mathbf{e}_r + (r\ddot{\theta} + 2\dot{r}\dot{\theta})\mathbf{e}_\theta$ | Pure rolling: $v_C = 0,\; v_O = R\omega,\; v_{\text{top}} = 2R\omega$. |
| **3** | **Newton's 2nd Law &amp; Engineering Friction** | $\sum \mathbf{F} = m\mathbf{a}$, $\;F_s \le \mu_s N$, $\;F_k = \mu_k N$<br>Belt: $\frac{T_2}{T_1} = e^{\mu_s\beta}$, $\;$Screw: $Q = W\tan(\theta \pm \phi_s)$<br>Rolling resistance: $P \approx W\frac{b}{r}$ | Angle of repose: $\theta_{\text{slip}} = \phi_s = \tan^{-1}(\mu_s)$.<br>Self-locking screw: $\phi_s > \theta$. |
| **4** | **Work–Energy, Conservation &amp; Power** | $T_1 + U_{1\to 2} = T_2$, $\;T = \frac{1}{2}mv^2$<br>$T_1 + V_1 + U_{1\to 2}^{\text{nc}} = T_2 + V_2$<br>$V_g = mgy,\; V_e = \frac{1}{2}kx^2,\; P = \mathbf{F}\cdot\mathbf{v},\; \eta = \frac{P_{\text{out}}}{P_{\text{in}}}$ | Conservative path independence: $\oint \mathbf{F}\cdot d\mathbf{r} = 0$.<br>$1\text{ hp} \approx 746\text{ W}$. |
| **5** | **Impulse–Momentum &amp; Central Impact** | $m\mathbf{v}_1 + \int_{t_1}^{t_2}\mathbf{F}\,dt = m\mathbf{v}_2$<br>$m_A(v_A)_n + m_B(v_B)_n = m_A(v'_A)_n + m_B(v'_B)_n$<br>$e = \frac{(v'_B)_n - (v'_A)_n}{(v_A)_n - (v_B)_n}$ | $0 \le e \le 1$ ($e = 1$ elastic, $e = 0$ plastic).<br>Smooth oblique impact: $(v'_A)_t = (v_A)_t,\; (v'_B)_t = (v_B)_t$. |

:::

---

## Official Course Syllabus

| Module | Title | Prescribed Syllabus Content |
| :---: | :--- | :--- |
| **1** | **Statics of Particles** | Introduction to Newtonian mechanics, Vector mechanics, Forces on a particle, Parallelogram law, Resolution of a force, Rectangular components of a force, Resultant of several concurrent forces, Equilibrium of a particle, Free-body diagrams, Forces in space, Equilibrium of a particle in space. |
| **2** | **Kinematics of Particles** | Introduction to dynamics, Rectilinear motion of particles, Analytical and graphical solutions to problems, Motion of several particles, Curvilinear motion of particles, Projectile motion, Rotary motion, Rolling motion. |
| **3** | **Kinetics of Particles: Newton's 2nd Law &amp; Friction** | Rectilinear and rotary motion, Newton's second law, D'Alembert's principle, Dependent motion of several particles.<br>Friction: Rectilinear dry friction, Wedges, Belt-connected screws (Power screws &amp; Belt friction), Journal bearings, Axle friction, Thrust bearings, Disk friction, Wheel friction, Rolling resistance. |
| **4** | **Kinetics of Particles: Energy Methods** | Work-energy and power, Work of a force, Conservative and non-conservative forces, Kinetic energy, Principle of work and energy, Potential energy, Conservation of energy, Power and efficiency, Solving problems using the concepts of friction wherever applicable. |
| **5** | **Kinetics of Particles: Momentum Methods** | Concept of conservation of momentum, Coefficient of restitution, Impulse-momentum principle, Impact: Direct central impact, Oblique central impact, Problems involving impulse and momentum. |

---

## The S-M-A-R&amp;T Problem-Solving Protocol

To cultivate professional engineering problem-solving habits, all numerical examples throughout this course adhere to the **S-M-A-R&amp;T** blueprint:

| Stage | Phase | Core Engineering Action |
| :---: | :--- | :--- |
| **S** | **Strategy** | Identify knowns, target unknowns, coordinate axes, and governing physical laws. |
| **M** | **Modeling** | Execute the Boundary Tracing Protocol and draw a clean Free-Body / Impulse–Momentum Diagram. |
| **A** | **Analysis** | Formulate scalar governing equations ($\sum \mathbf{F} = \mathbf{0}$, $\sum \mathbf{F} = m\mathbf{a}$, $T_1 + U_{1\to 2} = T_2$, $m\mathbf{v}_1 + \mathbf{Imp}_{1\to 2} = m\mathbf{v}_2$). |
| **R** | **Reflect** | Verify dimensional homogeneity, vector senses, and physical bounds ($T \ge 0$, $0 \le e \le 1$). |
| **T** | **Think** | Connect idealized models to aerospace structures, robotics, and real-world machine constraints. |

### Protocol Steps Breakdown
1. **Strategy (S):** Read the problem actively. State what is given in standard SI units and clearly declare the target unknowns.
2. **Modeling (M):** Draw a clear **Free-Body Diagram (FBD)**. Isolate the body with an imaginary boundary line. Replace every support, cable, contact surface, or spring crossing the boundary with its respective reaction force vector.
3. **Analysis (A):** Select optimal coordinate axes ($x\text{–}y$, normal-tangential $n\text{–}t$, or polar $r\text{–}\theta$). Write down governing scalar equations and solve systematically.
4. **Reflect (R):** Sanity check answers against physical intuition. Do ropes have positive tension? Does velocity decrease when braking? Are units dimensionally verified?
5. **Think Further (T):** Contrast idealized models with real machine constraints (thermal dissipation, Coulomb stick-slip, sensor feedback).

---

## Prescribed Textbooks &amp; References

### Core Textbooks
1. **Ferdinand P. Beer, E. Russell Johnston, David F. Mazurek, Philip J. Cornwell, Sanjeev Sanghi, Brian P. Self**, *Vector Mechanics for Engineers: Statics and Dynamics*, McGraw-Hill Education (India) Pvt. Ltd., New Delhi, 2017, 1st Edition.
2. **Nelson, A.**, *Engineering Mechanics – Statics and Dynamics*, Tata McGraw-Hill Education (India) Private Ltd., New Delhi, 2017, 1st Edition.

### Reference Works
1. **Rajasekaran S., Sankarasubramanian G.**, *Engineering Mechanics – Statics and Dynamics*, Vikas Publishing House Pvt. Ltd., New Delhi, 2015.
2. **R.C. Hibbeler**, *Engineering Mechanics: Statics and Dynamics*, Pearson Education, 2022, 15th Edition.
3. **James L. Meriam, L. Glenn Kraige, J.N. Bolton**, *Engineering Mechanics: Statics*, Wiley India Private Limited, 2018.

---

## Interactive Computational Labs Directory

Access the simulation experiments directly within the relevant module chapters:
- [Module 1.1: Parallelogram Force Vector Lab](/physics/module-1/newtonian-and-vectors)
- [Module 1.3: Three.js 3D Space Force Vector Viewer](/physics/module-1/forces-in-space)
- [Module 2.1: Motion Curves ($x\text{–}v\text{–}a$) Real-Time Plotter](/physics/module-2/rectilinear-and-graphical)
- [Module 2.2: Elevator Shaft &amp; Thrown Ball Intercept Lab](/physics/module-2/multi-particle-and-curvilinear)
- [Module 2.3: Projectile Trajectory &amp; Rolling Cycloid Simulator](/physics/module-2/projectile-and-rotary)
- [Module 3.2: Coulomb Friction Incline &amp; Capstan Belt Bollard Lab](/physics/module-3/dry-wedge-screw-belt-friction)
- [Module 4.2: Spring-Collar Energy Exchange &amp; Motor Power Sim](/physics/module-4/conservation-power-efficiency)
- [Module 5.1: Two-Boat Momentum Tug &amp; Impulsive Baseball Strike Lab](/physics/module-5/impulse-and-momentum)
- [Module 5.2a: Direct, Oblique, Constrained Wedge &amp; Bounce Impact Lab](/physics/module-5/impact-and-restitution)
- [Module 5.2b: Two-Pendulum Impact &amp; Energy Synthesis Lab](/physics/module-5/impact-and-restitution)
