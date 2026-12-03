---
title: "Module 5: Voltage Regulators & Timing Circuits"
description: "Three-terminal fixed (78xx/79xx) and adjustable (LM317) linear regulators, pass-transistor current boosting, 555 timer monostable and astable timing circuits, and PLL/function generator ICs for 23IR202."
---

<script setup>
const questions = [
  {
    question: "An LM317 adjustable linear regulator (Vref = 1.25 V) is configured with R₁ = 240 Ω and R₂ = 720 Ω. Neglecting the tiny Iadj·R₂ term, what is its regulated output voltage Vout?",
    options: [
      "2.50 V",
      "3.75 V",
      "5.00 V",
      "6.25 V"
    ],
    answer: 2,
    explanation: "Using Vout = Vref(1 + R₂/R₁) = 1.25(1 + 720/240) = 1.25(1 + 3) = 5.00 V."
  },
  {
    question: "Why is the duty cycle D of a standard 555 Timer astable multivibrator (without steering diodes) always strictly greater than 50%?",
    options: [
      "Because the internal comparator thresholds are set at ¼VCC and ¾VCC.",
      "Because the capacitor discharges faster when RA is larger than RB.",
      "Because pin 3 cannot pull all the way down to 0 V.",
      "Because the capacitor charges through (RA + RB) during thigh but discharges only through RB during tlow, so thigh = 0.693(RA + RB)C is always longer than tlow = 0.693·RB·C."
    ],
    answer: 3,
    explanation: "Duty cycle D = (RA + RB) / (RA + 2RB). For any positive resistance RA > 0, the numerator exceeds half the denominator, ensuring D > 50% (approaching 50% only as RA ≪ RB or by bypassing RB with a steering diode)."
  },
  {
    question: "A 555 Timer is wired in Monostable (one-shot) mode with RA = 100 kΩ and C = 10 μF. What output pulse duration T is generated when a falling trigger edge arrives at Pin 2?",
    options: [
      "1.10 s",
      "0.693 s",
      "1.44 s",
      "0.11 s"
    ],
    answer: 0,
    explanation: "In 555 monostable mode, the output stays HIGH while the capacitor charges from 0 V to ⅔VCC: T = 1.1·RA·C = 1.1 × (100×10³ Ω) × (10×10⁻⁶ F) = 1.10 s."
  },
  {
    question: "Which three core functional blocks form a closed-loop Phase-Locked Loop (PLL)?",
    options: [
      "Bridge Rectifier, Zener Shunt Diode, and Linear Pass Transistor",
      "Phase Detector, Low-Pass Loop Filter, and Voltage-Controlled Oscillator (VCO)",
      "Schmitt Trigger, Twin-T Notch Filter, and Instrumentation Amplifier",
      "Wien-Bridge Network, RS Flip-Flop, and Discharge Transistor"
    ],
    answer: 1,
    explanation: "A PLL compares input and feedback phases in a Phase Detector, smooths the error pulse through a Low-Pass Loop Filter, and drives a VCO whose frequency locks onto the incoming reference signal."
  }
];
</script>

# Module 5: Voltage Regulators & Timing Circuits
### 23IR202 — Basics of Electronics

::: info Stage 2 — Interactive Companion Blueprint
This module combines linear IC voltage regulation theory, LM317 and 555 Timer astable schematics with synchronized RC/output waveforms, a worked dual-design numerical example, and an interactive quiz for **Module 5: Voltage Regulators & Timing Circuits**.
:::

---

## Module Overview & Objectives

This module explores DC power supply regulation and mixed-signal timing architectures. Students examine fixed and adjustable three-terminal linear IC regulators, external pass-transistor current boosting, the internal architecture and timing modes of the industry-standard 555 Timer IC, Phase-Locked Loops (PLL), and monolithic function generator integrated circuits.

### Key Learning Outcomes
- Analyze series and shunt linear regulator topologies, quantifying Line Regulation, Load Regulation, and Ripple Rejection ratio ($\text{PSRR}$).
- Configure fixed positive ($78\text{xx}$), fixed negative ($79\text{xx}$), and adjustable ($\text{LM317}$) three-terminal voltage regulators.
- Expand regulator current capabilities beyond datasheet limits ($1.5\text{ A}$) using PNP bypass power transistors.
- Derive timing interval equations for the **555 Timer** in both Monostable (one-shot pulse) and Astable (free-running square wave) configurations.
- Understand the operating principles of Phase-Locked Loops (PLL: Phase detector, Loop filter, VCO) and monolithic function generators (e.g. XR-2206 / ICL8038).

<LectureFigure
  src="/images/electronics/elec_mod5_regulator_555.svg"
  badge="⚡ Electronics Schematic"
  maxWidth="840px"
  alt="LM317 adjustable linear regulator schematic and 555 timer astable multivibrator circuit with aligned capacitor and output waveforms"
  caption="Left: LM317 three-terminal adjustable linear voltage regulator maintaining Vref = 1.25 V across R₁ to establish Vout = 1.25(1 + R₂/R₁). Right: 555 Timer astable multivibrator showing timing resistors RA, RB, capacitor C, and time-aligned exponential VC(t) oscillations between ⅓VCC and ⅔VCC synchronized with square output pulses Vout(t)."
/>

---

## Detailed Syllabus & Topic Breakdown

### 1. Power Supply Characteristics & Regulation Metrics
- **Line Regulation:** Percentage change in output voltage per volt change in unregulated input voltage:
  $$\text{Line Reg} = \frac{\Delta V_o}{\Delta V_{\text{in}}} \times 100\%$$
- **Load Regulation:** Deviation between no-load and full-load output levels:
  $$\text{Load Reg} = \frac{V_{\text{NL}} - V_{\text{FL}}}{V_{\text{FL}}} \times 100\%$$
- Thermal dissipation and heatsink requirements: $P_D = (V_{\text{in}} - V_{\text{out}}) I_L + V_{\text{in}} I_{\text{adj}}$.

### 2. Three-Terminal Linear Regulators
- **Fixed Regulators ($78\text{xx} / 79\text{xx}$):** Positive ($7805, 7812$) and complementary negative ($7905, 7912$) output regulation with internal current limiting and thermal shutdown.
- **Adjustable Regulator (LM317):** Maintains a precise $1.25\text{ V}$ reference between the output and adjustment pins:
  $$V_{\text{out}} = V_{\text{ref}} \left( 1 + \frac{R_2}{R_1} \right) + I_{\text{adj}} R_2$$
  where $V_{\text{ref}} = 1.25\text{ V}$ and $I_{\text{adj}} \approx 50\,\mu\text{A}$.

### 3. Current Boosting Networks
- External PNP pass transistor (e.g. TIP2955) connected across input and output.
- Sense resistor $R_s$ drops voltage proportional to input current: when $I_L R_s \ge V_{EB} \approx 0.7\text{ V}$, the power transistor turns on to conduct excess load current up to tens of amperes.

### 4. The 555 Timer IC
- Internal block diagram: 3-resistor divider network ($\frac{1}{3}V_{CC}$ and $\frac{2}{3}V_{CC}$ reference points), two precision voltage comparators, RS flip-flop, discharge transistor, and output driver stage.
- **Monostable Multivibrator (One-Shot Mode):**
  - Triggered by a falling edge below $\frac{1}{3}V_{CC}$.
  - Pulse duration:
    $$T = 1.1 \, R_A C$$
- **Astable Multivibrator (Free-Running Oscillator):**
  - External charging path ($R_A + R_B$) and discharge path ($R_B$).
  - Timing expressions:
    $$t_{\text{high}} = 0.693 \, (R_A + R_B) C, \quad t_{\text{low}} = 0.693 \, R_B C$$
    $$T = t_{\text{high}} + t_{\text{low}} = 0.693 \, (R_A + 2 R_B) C$$
    $$f = \frac{1.44}{(R_A + 2 R_B) C}, \quad \text{Duty Cycle } D = \frac{R_A + R_B}{R_A + 2 R_B} \times 100\%$$

### 5. Phase-Locked Loops (PLL) & Function Generator ICs
- **PLL Core Stages:** Phase Frequency Detector (PFD), Low-Pass Loop Filter (LPF), and Voltage-Controlled Oscillator (VCO).
- Operating modes: Free-running, Capture range, and Lock (Tracking) range.
- Signal generation ICs: Synthesis of sine, triangle, and square waveforms via constant-current capacitor charging and non-linear transistor sine-shaping ladders.

---

## Worked Design Example

**Problem — LM317 $5.0\text{ V}$ Supply & 555 Astable Clock Design:**
A lab controller board requires a regulated $5.0\text{ V}$ rail (drawing $I_L = 0.5\text{ A}$ from a $12\text{ V}$ DC adapter) and a free-running 555 clock oscillator running near $1\text{ kHz}$ with a $60\%$ duty cycle.
1. **LM317 Regulator:** Using $R_1 = 240\,\Omega$, $V_{\text{ref}} = 1.25\text{ V}$, and $I_{\text{adj}} = 50\,\mu\text{A}$, compute the adjustment resistor $R_2$ (both ideal and $I_{\text{adj}}$-corrected) and calculate the linear thermal dissipation $P_D$.
2. **555 Astable Timer:** Using $C = 100\text{ nF}$ ($0.1\,\mu\text{F}$) and $R_B = 6.0\text{ k}\Omega$, determine $R_A$ for an exact $60.0\%$ duty cycle, then compute $t_{\text{high}}$, $t_{\text{low}}$, period $T$, and oscillation frequency $f$.

::: details Click to view Step-by-Step Solution

#### Part 1: LM317 Adjustable Regulator ($R_2$ & Thermal Dissipation)
Neglecting $I_{\text{adj}}$ as a first approximation:
$$
V_{\text{out}} = V_{\text{ref}} \left(1 + \frac{R_2}{R_1}\right) \implies 5.0\text{ V} = 1.25\text{ V} \left(1 + \frac{R_2}{240\,\Omega}\right)
$$
$$
\frac{R_2}{240\,\Omega} = \frac{5.0}{1.25} - 1 = 3.0 \implies R_{2,\text{ideal}} = \mathbf{720\,\Omega}
$$
Including the $I_{\text{adj}} R_2$ adjustment-pin current ($50\,\mu\text{A}$):
$$
V_{\text{out}} - V_{\text{ref}} = \left(\frac{V_{\text{ref}}}{R_1} + I_{\text{adj}}\right) R_2 \implies 3.75 = (5.208\text{ mA} + 0.050\text{ mA}) R_2 \implies R_{2,\text{exact}} = \frac{3.75}{5.258 \times 10^{-3}} = \mathbf{713.2\,\Omega}
$$
*(A standard $1\%$ $715\,\Omega$ resistor yields $5.01\text{ V}$; even a standard $720\,\Omega$ resistor gives $5.036\text{ V}$, within $0.7\%$ of target.)*

Check dropout headroom: $V_{\text{in}} - V_{\text{out}} = 12 - 5 = 7\text{ V} \ge 3\text{ V}$ (Regulates cleanly).

Thermal power dissipation at $I_L = 0.5\text{ A}$:
$$
P_D \approx (V_{\text{in}} - V_{\text{out}}) I_L = (12\text{ V} - 5.0\text{ V})(0.5\text{ A}) = \mathbf{3.50\text{ W}}
$$
Because $3.50\text{ W}$ exceeds a bare TO-220 package's free-air rating ($\sim 1.5\text{ W}$), a **clip-on aluminum heatsink** is mandatory.

#### Part 2: 555 Timer Astable Clock ($R_A$, $t_{\text{high}}$, $t_{\text{low}}$, $f$)
Setting duty cycle $D = 60\% = 0.60$:
$$
0.60 = \frac{R_A + R_B}{R_A + 2 R_B} \implies 0.60 R_A + 1.20 R_B = R_A + R_B \implies 0.40 R_A = 0.20 R_B \implies R_A = 0.5\, R_B
$$
With $R_B = 6.0\text{ k}\Omega$:
$$
R_A = 0.5 (6.0\text{ k}\Omega) = \mathbf{3.0\text{ k}\Omega}
$$
Now compute exact timing intervals with $C = 100\text{ nF} = 0.1\,\mu\text{F}$ (using $\ln 2 \approx 0.6931$):
$$
t_{\text{high}} = 0.6931\,(R_A + R_B)\,C = 0.6931\,(9.0 \times 10^3)(100 \times 10^{-9}) = \mathbf{0.624\text{ ms}}
$$
$$
t_{\text{low}} = 0.6931\,R_B\,C = 0.6931\,(6.0 \times 10^3)(100 \times 10^{-9}) = \mathbf{0.416\text{ ms}}
$$
$$
T = t_{\text{high}} + t_{\text{low}} = 0.624 + 0.416 = \mathbf{1.040\text{ ms}}
$$
Oscillation frequency:
$$
f = \frac{1}{T} = \frac{1}{1.040 \times 10^{-3}\text{ s}} = \mathbf{961.8\text{ Hz}} \quad \left(\text{or } f \approx \frac{1.44}{(R_A + 2 R_B) C} = \mathbf{960\text{ Hz}}\right)
$$
Verification of duty cycle: $D = \frac{0.624}{1.040} \times 100\% = \mathbf{60.0\%}$.

:::

---

## Interactive Self-Check Quiz

<QuizModule title="Module 5: Concept Check" :questions="questions" />
