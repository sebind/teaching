---
title: "Module 4: Operational Amplifiers (Op-Amps)"
description: "Ideal vs. practical μA741 op-amp metrics, virtual short concept, inverting/non-inverting topologies, instrumentation amplifiers, and active low-pass, high-pass, notch, and all-pass filters for 23IR202."
---

<script setup>
const questions = [
  {
    question: "An ideal inverting op-amp stage has an input resistor Rin = 2.2 kΩ and feedback resistor Rf = 22 kΩ. What is its closed-loop voltage gain Av?",
    options: [
      "+10",
      "−10",
      "+11",
      "−0.1"
    ],
    answer: 1,
    explanation: "For an inverting amplifier, Av = −Rf / Rin = −22 kΩ / 2.2 kΩ = −10, providing a magnitude gain of 10 with 180° phase inversion."
  },
  {
    question: "What physical assumptions justify the 'Virtual Short' approximation (V+ ≈ V− and I+ = I− ≈ 0) in a linear negative-feedback op-amp circuit?",
    options: [
      "An internal copper wire physically shorts pins 2 and 3 inside the 741 IC.",
      "The op-amp output is always saturated at +VCC or −VCC.",
      "The feedback resistor Rf must equal 0 Ω for virtual short to hold.",
      "Extremely high open-loop gain (AOL → ∞) forces Vd = Vout / AOL ≈ 0, while very high input impedance (Rin → ∞) prevents current from entering the input terminals."
    ],
    answer: 3,
    explanation: "Under negative feedback in the linear region, finite Vout divided by enormous AOL (~200,000 for 741) drives V+ − V− ≈ 0 (virtual short), and megaohm input impedance keeps input bias currents negligible."
  },
  {
    question: "For a first-order active Low-Pass Filter with cutoff frequency fc = 1 / (2πRC), what is the relative gain at f = fc and the high-frequency rolloff rate for f ≫ fc?",
    options: [
      "0 dB at fc, rolling off at −6 dB/decade",
      "−6 dB at fc, rolling off at −40 dB/decade",
      "−3 dB at fc, rolling off at −20 dB/decade",
      "−20 dB at fc, rolling off at −3 dB/decade"
    ],
    answer: 2,
    explanation: "At the half-power cutoff frequency f = fc, |H(fc)| = 1/√2 ≈ 0.707, which corresponds to 20 log₁₀(0.707) = −3.01 dB. Above fc, a single-pole response rolls off at −20 dB/decade (−6 dB/octave)."
  },
  {
    question: "Which active op-amp filter maintains a flat unity magnitude response (0 dB) across all frequencies while introducing a continuously adjustable phase shift from 0° to −180°?",
    options: [
      "All-Pass Filter",
      "Twin-T Band-Stop (Notch) Filter",
      "First-Order High-Pass Filter",
      "Sallen-Key Low-Pass Filter"
    ],
    answer: 0,
    explanation: "An All-Pass Filter places symmetric left-half-plane poles and right-half-plane zeros so magnitude stays constant (|H(jω)| = 1) while phase shifts smoothly as φ(ω) = −2 tan⁻¹(ωRC)."
  }
];
</script>

# Module 4: Operational Amplifiers (Op-Amps)
### 23IR202 — Basics of Electronics

::: info Stage 2 — Interactive Companion Blueprint
This module pairs ideal and practical $\mu\text{A}741$ parameters with negative-feedback op-amp schematics, true logarithmic active-filter Bode plots, a worked two-stage biomedical amplifier/filter design, and an interactive quiz for **Module 4: Operational Amplifiers**.
:::

---

## Module Overview & Objectives

This module focuses on the operational amplifier as the foundational building block of linear analog signal processing. Students explore ideal versus practical op-amp metrics (specifically the ubiquitous $\mu\text{A}741$ IC), closed-loop feedback configurations, differential and instrumentation amplifiers, current booster output buffers, and four major active filter topologies.

### Key Learning Outcomes
- Contrast ideal op-amp parameters ($A_{\text{OL}} = \infty,\; R_{\text{in}} = \infty,\; R_{\text{out}} = 0,\; \text{BW} = \infty$) with practical $\mu\text{A}741$ specifications ($A_{\text{OL}} \approx 200,000,\; R_{\text{in}} \approx 2\text{ M}\Omega,\; R_{\text{out}} \approx 75\,\Omega,\; f_T \approx 1\text{ MHz},\; \text{SR} \approx 0.5\text{ V}/\mu\text{s}$).
- Apply the **Virtual Short Concept** ($V_+ \approx V_-$ and $I_+ = I_- \approx 0$) under negative feedback to derive closed-loop gain for inverting and non-inverting configurations.
- Design precision 3-op-amp **Instrumentation Amplifiers** with high Common-Mode Rejection Ratio (CMRR) for biomedical sensor acquisition.
- Synthesize active low-pass, high-pass, band-stop (notch), and all-pass phase-shifting filters.

<LectureFigure
  src="/images/electronics/elec_mod4_opamp_filters.svg"
  badge="⚡ Electronics Schematic"
  maxWidth="840px"
  alt="Inverting and non-inverting 741 op-amp schematics alongside logarithmic active filter Bode magnitude response curves"
  caption="Left: Fundamental 741 op-amp inverting (virtual ground, Av = −Rf/Rin) and non-inverting (virtual short, Av = 1 + Rf/R₁) topologies. Right: Normalized active filter Bode magnitude responses showing Low-Pass (−20 dB/dec), High-Pass (+20 dB/dec), and Band-Stop Notch characteristics with the −3 dB cutoff marker at fc."
/>

---

## Detailed Syllabus & Topic Breakdown

### 1. The 741 Op-Amp Architecture & Ideal Metrics

| Parameter | Ideal Op-Amp | Practical $\mu\text{A}741$ Value |
| :--- | :---: | :---: |
| Open-Loop Voltage Gain ($A_{\text{OL}}$) | $\infty$ | $106\text{ dB} \approx 200,000$ |
| Differential Input Impedance ($R_{\text{in}}$) | $\infty$ | $2\text{ M}\Omega$ |
| Output Impedance ($R_{\text{out}}$) | $0\,\Omega$ | $75\,\Omega$ |
| Unity-Gain Bandwidth ($f_T$) | $\infty$ | $1.0\text{ MHz}$ |
| Slew Rate ($\text{SR}$) | $\infty$ | $0.5\text{ V}/\mu\text{s}$ |
| Input Offset Voltage ($V_{\text{os}}$) | $0\text{ V}$ | $1 - 5\text{ mV}$ |
| Common Mode Rejection Ratio ($\text{CMRR}$) | $\infty$ | $90\text{ dB}$ |

### 2. Fundamental Negative Feedback Topologies
- **Inverting Amplifier:**
  - Virtual ground at inverting node ($V_- = V_+ = 0\text{ V}$).
  - Gain formula:
    $$A_v = -\frac{R_f}{R_{\text{in}}}$$
- **Non-Inverting Amplifier & Voltage Follower:**
  - Input applied to non-inverting terminal with negative voltage feedback ($V_- = V_+ = V_{\text{in}}$).
  - Closed-loop gain:
    $$A_v = 1 + \frac{R_f}{R_1}$$
  - Voltage follower buffer: $R_f = 0,\; R_1 = \infty \implies A_v = 1$, isolating high-impedance sensors.

### 3. Differential & Instrumentation Amplifiers
- **Basic 1-Op-Amp Differential Amplifier:**
  $$V_{\text{out}} = \frac{R_2}{R_1}(V_2 - V_1) \quad (\text{when } R_1/R_2 = R_3/R_4)$$
- **Three Op-Amp Instrumentation Amplifier:**
  - High input impedance on both inputs without loading sensor bridges.
  - Overall differential gain set by a single variable gain resistor $R_G$:
    $$A_v = \left( 1 + \frac{2 R_1}{R_G} \right) \left( \frac{R_3}{R_2} \right)$$

### 4. Output Current Boosters
- Interfacing low-power op-amp outputs with low-impedance dynamic loads (speakers, motors).
- Enclosing complementary emitter followers within the op-amp negative feedback loop to absorb base–emitter crossover non-linearities.

### 5. Active Filter Topologies (Sallen-Key & Multiple Feedback)
- **Active Low-Pass Filter (LPF):** First-order cutoff frequency $f_c = \frac{1}{2\pi R C}$, with $-20\text{ dB/decade}$ rolloff above $f_c$.
- **Active High-Pass Filter (HPF):** Passes frequencies above $f_c$, attenuating DC drift and subsonic noise at $+20\text{ dB/decade}$ below $f_c$.
- **Active Band-Stop (Notch) Filter:** Twin-T notch network eliminating $50\text{ Hz}/60\text{ Hz}$ AC power line hum.
- **All-Pass Filter:** Flat unity amplitude response across all frequencies while providing continuously adjustable phase shift $\phi(\omega) = -2\tan^{-1}(\omega R C)$ from $0^\circ$ to $-180^\circ$.

---

## Worked Design Example

**Problem — Two-Stage $\mu\text{A}741$ Preamplifier & Active 1st-Order Low-Pass Filter Design:**
A biomedical sensor produces a weak $v_{\text{in}} = 25\text{ mV}_{\text{rms}}$ signal with high-frequency noise above $200\text{ Hz}$. Design a two-stage $\mu\text{A}741$ ($f_T = 1.0\text{ MHz}$) signal conditioner:
1. **Stage 1 (Non-Inverting Preamplifier):** Achieve $A_{v1} = +11$ using $R_1 = 10\text{ k}\Omega$. Find $R_{f1}$, the Stage 1 output voltage $v_{o1}$, and its closed-loop $-3\text{ dB}$ bandwidth $\text{BW}_1$.
2. **Stage 2 (Inverting Active 1st-Order LPF):** Use $R_{\text{in}} = 10\text{ k}\Omega$ with a parallel feedback network ($R_{f2} \parallel C_f$) to achieve a DC passband gain of $A_{v2} = -4$ and a $-3\text{ dB}$ cutoff frequency $f_c = 200\text{ Hz}$. Determine $R_{f2}$, $C_f$, overall passband gain $A_{v,\text{tot}}$, and overall passband output $|v_{\text{out}}|$.

::: details Click to view Step-by-Step Solution

#### Step 1: Stage 1 Non-Inverting Amplifier ($R_{f1}$, $v_{o1}$, $\text{BW}_1$)
Using the non-inverting closed-loop gain expression:
$$
A_{v1} = 1 + \frac{R_{f1}}{R_1} = 11 \implies \frac{R_{f1}}{10\text{ k}\Omega} = 10 \implies R_{f1} = \mathbf{100\text{ k}\Omega}
$$
Stage 1 output voltage:
$$
v_{o1} = A_{v1} \, v_{\text{in}} = 11 \times 25\text{ mV}_{\text{rms}} = \mathbf{275\text{ mV}_{\text{rms}}}
$$
From the constant Gain–Bandwidth Product ($A_{v1} \cdot \text{BW}_1 = f_T$):
$$
\text{BW}_1 = \frac{f_T}{A_{v1}} = \frac{1.0\text{ MHz}}{11} = \mathbf{90.91\text{ kHz}}
$$

#### Step 2: Stage 2 Inverting Active Low-Pass Filter ($R_{f2}$ and $C_f$)
At low passband frequencies ($f \ll f_c$), capacitor $C_f$ behaves as an open circuit, setting passband gain:
$$
A_{v2} = -\frac{R_{f2}}{R_{\text{in}}} = -4 \implies R_{f2} = 4 \times 10\text{ k}\Omega = \mathbf{40\text{ k}\Omega}
$$
The closed-loop transfer function is $H_2(j\omega) = -\frac{R_{f2}/R_{\text{in}}}{1 + j\omega R_{f2} C_f}$, giving a $-3\text{ dB}$ corner frequency at $f_c = \frac{1}{2\pi R_{f2} C_f}$:
$$
C_f = \frac{1}{2\pi R_{f2} f_c} = \frac{1}{2\pi (40 \times 10^3\,\Omega)(200\text{ Hz})} = 1.989 \times 10^{-8}\text{ F} = \mathbf{19.89\text{ nF}} \approx \mathbf{20\text{ nF}}
$$
*(Using a standard $20\text{ nF}$ film capacitor gives $f_c = 198.9\text{ Hz}$, right on target.)*

#### Step 3: Cascaded Passband Performance
- **Overall passband voltage gain:**
  $$A_{v,\text{tot}} = A_{v1} \cdot A_{v2} = (+11)(-4) = \mathbf{-44} \quad (32.87\text{ dB},\; 180^\circ\text{ inverted})$$
- **Overall passband output magnitude:**
  $$|v_{\text{out}}| = |A_{v,\text{tot}}| \, v_{\text{in}} = 44 \times 25\text{ mV}_{\text{rms}} = \mathbf{1.10\text{ V}_{\text{rms}}}$$
- Frequencies above $200\text{ Hz}$ are attenuated at **$-20\text{ dB/decade}$**, suppressing high-frequency interference cleanly.

:::

---

## Interactive Self-Check Quiz

<QuizModule title="Module 4: Concept Check" :questions="questions" />
