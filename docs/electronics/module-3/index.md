---
title: "Module 3: Amplifiers & Oscillators"
description: "Class A, B, AB, C, and D power amplifier efficiency, diode-biased Class AB push-pull stages, Barkhausen oscillation criteria, Wien-bridge RC, and Colpitts/Hartley LC oscillators for 23IR202."
---

<script setup>
const questions = [
  {
    question: "Why are two forward-biased series diodes (D₁, D₂) connected between the bases of the complementary NPN and PNP transistors in a Class AB push-pull output stage?",
    options: [
      "To increase the theoretical maximum efficiency above 95%.",
      "To invert the output waveform by 180° relative to the input.",
      "To convert the linear audio stage into a Class D PWM switching stage.",
      "To establish a ~1.4 V quiescent offset between the bases, pre-biasing both transistors slightly ON and eliminating ±0.7 V crossover deadband distortion."
    ],
    answer: 3,
    explanation: "In pure Class B operation, neither transistor conducts while |vin| < 0.7 V, creating a deadband at every zero crossing. Two matched series diodes create a ~1.4 V (2·VBE) drop between bases, maintaining slight quiescent conduction (Class AB) for smooth crossover."
  },
  {
    question: "Which pair of loop-gain conditions constitutes the Barkhausen Criterion for sustained, steady-state sinusoidal oscillation?",
    options: [
      "|Aβ| = 0 and ∠Aβ = 180°",
      "|Aβ| = 1 and ∠Aβ = 0° (or an integer multiple of 360°)",
      "|Aβ| < 1 and ∠Aβ = 90°",
      "|Aβ| = 3 and ∠Aβ = 180°"
    ],
    answer: 1,
    explanation: "Sustained sinusoidal oscillation requires positive feedback with unity loop gain magnitude (|Aβ| = 1) and zero net phase shift around the loop (∠Aβ = 0° or 360°)."
  },
  {
    question: "At its resonant frequency f₀ = 1 / (2πRC), the Wien-bridge lead–lag network has feedback attenuation β = 1/3 and 0° phase shift. What minimum non-inverting amplifier gain Av (and resistor ratio) is needed to sustain oscillation?",
    options: [
      "Av ≥ 3, requiring Rf ≥ 2R₁",
      "Av ≥ 1/3, requiring Rf ≤ R₁/3",
      "Av ≥ 29, requiring Rf ≥ 28R₁",
      "Av = 1, using a unity-gain voltage follower"
    ],
    answer: 0,
    explanation: "By Barkhausen's criterion |Aβ| ≥ 1 with β = 1/3, the non-inverting op-amp requires Av = 1 + Rf/R₁ ≥ 3, which yields Rf ≥ 2R₁ (note: |Av| ≥ 29 applies to a 3-stage RC phase-shift oscillator, not Wien-bridge)."
  },
  {
    question: "A Colpitts LC oscillator uses an inductor L = 10 μH and two series tank capacitors C₁ = C₂ = 200 pF. What is its approximate resonant oscillation frequency f₀?",
    options: [
      "1.59 MHz",
      "2.52 MHz",
      "5.03 MHz",
      "10.07 MHz"
    ],
    answer: 2,
    explanation: "The series tank capacitance is Ceq = (C₁·C₂)/(C₁ + C₂) = (200×200)/400 = 100 pF. Therefore f₀ = 1 / [2π√(10 μH × 100 pF)] = 1 / [2π√(10⁻¹⁵)] = 1 / (2π × 3.162×10⁻⁸) ≈ 5.03 MHz."
  }
];
</script>

# Module 3: Amplifiers & Oscillators
### 23IR202 — Basics of Electronics

::: info Stage 2 — Interactive Companion Blueprint
This module integrates power amplifier classes, diode-biased Class AB push-pull distortion mitigation, Barkhausen feedback theory, a worked Wien-bridge oscillator design walkthrough, and an interactive quiz for **Module 3: Amplifiers & Oscillators**.
:::

---

## Module Overview & Objectives

This module addresses power amplification stages and sinusoidal feedback oscillators. Students evaluate amplifier conduction angles, theoretical efficiency bounds, push-pull complementary symmetry output stages, and frequency-selective feedback oscillators governed by the Barkhausen criterion.

### Key Learning Outcomes
- Classify power amplifier operations (Class A, B, AB, C, and D) based on Q-point position, conduction angle $\theta_{\text{cond}}$, and theoretical maximum conversion efficiency $\eta$.
- Design complementary symmetry **Push-Pull Class B / AB** power amplifiers with diode bias networks to eliminate crossover distortion.
- Formulate the **Barkhausen Criteria** for sustained sinusoidal oscillations ($|A\beta| = 1$ and $\angle A\beta = 0^\circ$ or $360^\circ$).
- Calculate resonant oscillation frequencies for audio RC oscillators (Wien-bridge, phase-shift RC) and high-frequency LC oscillators (Colpitts, Hartley).

<LectureFigure
  src="/images/electronics/elec_mod3_amp_oscillator.svg"
  badge="⚡ Electronics Schematic"
  maxWidth="840px"
  alt="Class AB complementary push-pull amplifier schematic with crossover comparison waveforms and Wien-bridge sine oscillator circuit"
  caption="Left: Diode-biased Class AB complementary push-pull emitter follower (Q₁ NPN, Q₂ PNP, bias diodes D₁ and D₂) contrasting Class B crossover deadband against clean linear Class AB sine output. Right: Op-amp Wien-bridge oscillator with RC lead–lag positive feedback (β = ⅓ at f₀ = 1/(2πRC)) and non-inverting gain stage satisfying the Barkhausen criteria."
/>

---

## Detailed Syllabus & Topic Breakdown

### 1. Power Amplifier Classifications & Conduction Angles

| Amplifier Class | Conduction Angle | Q-Point Location | Theoretical Max Efficiency ($\eta_{\text{max}}$) | Primary Application |
| :---: | :---: | :---: | :---: | :--- |
| **Class A** | $360^\circ$ (Full cycle) | Center of AC Load Line | $25\%$ (Direct), $50\%$ (Transformer) | High-fidelity preamps |
| **Class B** | $180^\circ$ (Half cycle) | At Cutoff ($I_C = 0$) | $78.5\%$ ($\frac{\pi}{4}$) | Audio power output stages |
| **Class AB** | $180^\circ < \theta < 360^\circ$ | Slightly above Cutoff | $50\% - 78.5\%$ | Crossover-free linear audio |
| **Class C** | $\theta < 180^\circ$ | Deep below Cutoff | $> 80\%$ (Up to $90\%$) | Tuned RF transmitters |
| **Class D** | PWM Switching | Fully ON / Fully OFF | $> 90\% - 95\%$ | Modern high-efficiency audio |

### 2. Push-Pull Emitter Follower & Crossover Distortion
- Complementary pair topology utilizing matching $npn$ and $pnp$ power transistors.
- Deadband distortion caused by base–emitter junction turn-on voltage threshold ($V_{BE} \approx 0.7\text{ V}$).
- Class AB diode biasing: two forward-biased series diodes ($D_1, D_2$) establish a $1.4\text{ V}$ quiescent offset between bases.

### 3. Theory of Sinusoidal Oscillation & The Barkhausen Criteria
- Positive feedback closed-loop transfer function:
  $$A_f(s) = \frac{A(s)}{1 - A(s)\beta(s)}$$
- Sustained oscillation conditions:
  1. **Magnitude Condition:** Loop gain $|A\beta| = 1$ (in practice slightly $> 1$ for reliable startup, then regulated to unity by automatic amplitude stabilization).
  2. **Phase Condition:** Total loop phase shift $\angle A\beta = 0^\circ$ or an integer multiple of $360^\circ$.

### 4. Audio-Frequency RC Oscillators
- **Wien-Bridge Oscillator:**
  - Lead–lag reactive bridge network providing transfer ratio $\beta = \frac{1}{3}$ at zero phase shift.
  - Resonant oscillation frequency:
    $$f_0 = \frac{1}{2\pi R C}$$
  - Amplifier gain requirement: $A_v \ge 3$ ($1 + \frac{R_f}{R_1} \ge 3 \implies R_f \ge 2 R_1$).
- **RC Phase-Shift Oscillator:**
  - Three cascaded $R\text{–}C$ high-pass stages, each providing $60^\circ$ phase shift for total $180^\circ$, combined with a $180^\circ$ inverting amplifier.
  - Oscillation frequency:
    $$f_0 = \frac{1}{2\pi R C \sqrt{6}}$$
  - Minimum amplifier gain: $|A_v| \ge 29$.

### 5. Radio-Frequency LC Oscillators
- **Colpitts Oscillator:**
  - Tapped capacitive voltage divider feedback ($C_1, C_2$) in parallel with inductor $L$.
  - Equivalent tank capacitance: $C_{\text{eq}} = \frac{C_1 C_2}{C_1 + C_2}$.
  - Oscillation frequency:
    $$f_0 = \frac{1}{2\pi \sqrt{L C_{\text{eq}}}}$$
- **Hartley Oscillator:**
  - Tapped inductive feedback ($L_1, L_2$) with mutual coupling $M$ and tuning capacitor $C$.
  - Equivalent tank inductance: $L_{\text{eq}} = L_1 + L_2 + 2M$.
  - Oscillation frequency:
    $$f_0 = \frac{1}{2\pi \sqrt{L_{\text{eq}} C}}$$

---

## Worked Design Example

**Problem — Wien-Bridge Audio Oscillator Component Sizing ($f_0 = 1.0\text{ kHz}$):**
Design an op-amp Wien-bridge sine-wave oscillator to generate an audio reference tone at $f_0 = 1.0\text{ kHz}$ using matched polypropylene capacitors $C = 10\text{ nF}$ and a negative-feedback ground resistor $R_1 = 10\text{ k}\Omega$.
1. Compute the required matched resistance $R$ for the series and parallel arms of the Wien lead–lag network.
2. Verify the feedback factor $\beta$ and phase shift at $f_0 = 1.0\text{ kHz}$.
3. Determine the theoretical threshold value of $R_f$ and the practical value of $R_f$ required for a $5\%$ loop-gain startup margin ($A_v = 3.15$).

::: details Click to view Step-by-Step Solution

#### Step 1: Frequency-Setting Resistance ($R$)
Solving the Wien-bridge resonance equation $f_0 = \frac{1}{2\pi R C}$ for $R$:
$$
R = \frac{1}{2\pi f_0 C} = \frac{1}{2\pi (1.0 \times 10^3\text{ Hz})(10 \times 10^{-9}\text{ F})} = \frac{1}{6.2832 \times 10^{-5}}\,\Omega = 15,915.5\,\Omega \approx \mathbf{15.92\text{ k}\Omega}
$$
In a practical lab build, choose standard $1\%$ E96 resistors **$R = 16.0\text{ k}\Omega$** (producing $f_0 = 994.7\text{ Hz}$) or **$15.8\text{ k}\Omega$** ($f_0 = 1007\text{ Hz}$).

#### Step 2: Lead–Lag Feedback Ratio at Resonance
With series arm $Z_1 = R + \frac{1}{j\omega C}$ and parallel arm $Z_2 = R \parallel \frac{1}{j\omega C} = \frac{R}{1 + j\omega R C}$:
$$
\beta(j\omega) = \frac{Z_2}{Z_1 + Z_2} = \frac{1}{3 + j\left(\omega R C - \frac{1}{\omega R C}\right)}
$$
At $\omega_0 = \frac{1}{RC}$, the imaginary term vanishes completely:
$$
\beta(j\omega_0) = \mathbf{\frac{1}{3} \approx 0.333}, \qquad \angle\beta(j\omega_0) = \mathbf{0^\circ}
$$

#### Step 3: Negative-Feedback Gain Sizing ($R_f$)
To meet the Barkhausen threshold $|A_v \beta| = 1$:
$$
A_{v,\text{min}} = 1 + \frac{R_{f,\text{min}}}{R_1} = 3 \implies R_{f,\text{min}} = 2 R_1 = 2(10\text{ k}\Omega) = \mathbf{20.0\text{ k}\Omega}
$$
To guarantee self-starting oscillation from circuit thermal noise with a $5\%$ startup margin ($A_v = 3.15 \implies |A\beta| = 1.05 > 1$):
$$
R_f = (A_v - 1) R_1 = (3.15 - 1)(10\text{ k}\Omega) = \mathbf{21.5\text{ k}\Omega}
$$
*(Engineering practice: implement $R_f$ using a $20\text{ k}\Omega$ fixed resistor in series with a $5\text{ k}\Omega$ potentiometer or anti-parallel soft-clipping diodes so loop gain automatically settles to $|A\beta| = 1$ with low total harmonic distortion.)*

:::

---

## Interactive Self-Check Quiz

<QuizModule title="Module 3: Concept Check" :questions="questions" />
