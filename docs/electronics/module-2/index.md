---
title: "Module 2: Bipolar Junction Transistors (BJT)"
description: "NPN/PNP transistor physics, CB/CE/CC configurations, collector output characteristics, DC load line, voltage-divider Q-point stabilization, and transistor switching for 23IR202."
---

<script setup>
const questions = [
  {
    question: "An NPN transistor operates in the Active region with a DC current gain β = 99. What is its common-base current gain α = IC / IE?",
    options: [
      "0.90",
      "0.95",
      "0.99",
      "1.01"
    ],
    answer: 2,
    explanation: "Using α = β / (β + 1), we obtain α = 99 / (99 + 1) = 99 / 100 = 0.99. Because IE = IB + IC, α is always slightly less than 1."
  },
  {
    question: "Which BJT amplifier configuration offers high input impedance, low output impedance, and approximately unity voltage gain (Av ≈ 1) without phase inversion?",
    options: [
      "Common Collector (Emitter Follower)",
      "Common Emitter (CE)",
      "Common Base (CB)",
      "Fixed-Bias Saturated Inverter"
    ],
    answer: 0,
    explanation: "The Common Collector (Emitter Follower) provides Av ≈ 1 with zero phase shift, high input impedance, and low output impedance—making it ideal as an impedance-matching buffer stage."
  },
  {
    question: "In a Voltage-Divider Biased CE stage, why does satisfying the stiffness condition RTH ≪ (β + 1)RE stabilize the Q-point against transistor β variations?",
    options: [
      "It forces the BJT permanently into saturation so IC depends only on VCC and RC.",
      "It cancels the base-emitter voltage VBE so VBE drops to zero.",
      "It makes collector current depend solely on base leakage current ICBO.",
      "The (β + 1)RE term dominates the denominator of IB, causing β to cancel out so IC ≈ (VTH − VBE) / RE."
    ],
    answer: 3,
    explanation: "In IC = β(VTH − VBE) / [RTH + (β + 1)RE], when RTH ≪ (β + 1)RE, the β factor cancels cleanly (β/(β+1) ≈ 1), leaving IC ≈ (VTH − VBE)/RE independent of β drift."
  },
  {
    question: "When an NPN BJT operates as a closed (ON) digital switch, which region does it occupy and what are the states of its two junctions?",
    options: [
      "Cutoff region; both Base–Emitter and Base–Collector junctions are reverse-biased.",
      "Saturation region; both Base–Emitter and Base–Collector junctions are forward-biased (VCE ≈ 0.2 V).",
      "Active region; Base–Emitter is forward-biased and Base–Collector is reverse-biased.",
      "Breakdown region; collector-emitter avalanche limits the switch voltage."
    ],
    answer: 1,
    explanation: "A closed BJT switch is driven hard into Saturation (IB > IC(sat)/βmin), forward-biasing both junctions and clamping VCE to VCE(sat) ≈ 0.2 V."
  }
];
</script>

# Module 2: Bipolar Junction Transistors (BJT)
### 23IR202 — Basics of Electronics

::: info Stage 2 — Interactive Companion Blueprint
This module provides BJT current-transport theory, a complete voltage-divider CE amplifier schematic paired with collector characteristics and DC load-line geometry, a worked Q-point design example, and an interactive quiz for **Module 2: Bipolar Junction Transistors**.
:::

---

## Module Overview & Objectives

This module explores the physics, terminal characteristics, and circuit bias topologies of the Bipolar Junction Transistor (BJT). Students master the three standard operating configurations (Common Base, Common Emitter, Common Collector), DC load-line analysis, Q-point stabilization, and digital switching operation.

### Key Learning Outcomes
- Analyze carrier transport in $npn$ and $pnp$ structures across Active, Saturation, and Cutoff regions.
- Relate terminal currents via Kirchhoff's Current Law: $I_E = I_B + I_C$, defining $\alpha_{\text{dc}} = I_C / I_E$ and $\beta_{\text{dc}} = I_C / I_B = h_{\text{FE}}$.
- Construct DC load lines on collector characteristics curves to extract the quiescent operating point $Q(V_{\text{CEQ}}, I_{\text{CQ}})$.
- Design stable **Voltage Divider Bias** networks resilient against $\beta$ variations and temperature drift.
- Model the BJT as an electronic digital switch (hard saturation $V_{CE(\text{sat})} \approx 0.2\text{ V}$, cutoff $I_C \approx 0$).
- Read and evaluate manufacturer datasheets (e.g. 2N2222, BC547, TIP31C) for ratings ($V_{\text{CEO}}$, $I_{C(\text{max})}$, $P_{\text{tot}}$, $f_T$).

<LectureFigure
  src="/images/electronics/elec_mod2_bjt_loadline.svg"
  badge="⚡ Electronics Schematic"
  maxWidth="840px"
  alt="Voltage-divider biased NPN common-emitter amplifier schematic and collector output characteristic curves with DC load line and Q-point"
  caption="Left: Voltage-divider biased NPN Common-Emitter (CE) amplifier illustrating terminal currents IB, IC, IE and bias resistors R₁, R₂, RC, RE. Right: Collector output characteristics (IC vs. VCE) with shaded Saturation and Cutoff regions, straight crimson DC load line from IC(sat) = VCC/(RC+RE) to VCE(cutoff) = VCC, and midpoint quiescent operating point Q(VCEQ, ICQ)."
/>

---

## Detailed Syllabus & Topic Breakdown

### 1. BJT Structure & Physical Conduction Mechanics
- Geometry: heavily doped emitter, narrow lightly doped base, and moderately doped collector.
- Transistor current relation:
  $$I_E = I_B + I_C$$
- Current amplification factors:
  $$\alpha = \frac{I_C}{I_E}, \quad \beta = \frac{I_C}{I_B} = \frac{\alpha}{1 - \alpha}, \quad I_C = \beta I_B + (1 + \beta) I_{\text{CBO}}$$

### 2. Transistor Configurations
- **Common Base (CB):** High voltage gain, unity current gain ($\alpha < 1$), low input impedance, high output impedance.
- **Common Emitter (CE):** Moderate-to-high voltage and current gain, $180^\circ$ phase inversion; standard amplifier configuration.
- **Common Collector (CC / Emitter Follower):** High current gain, unity voltage gain ($A_v \approx 1$), high input impedance, low output impedance; used for impedance matching.

### 3. Characteristic Curves & Operating Regions
- **Base Characteristic (Input):** $I_B$ vs. $V_{BE}$ exhibiting standard diode knee at $\approx 0.7\text{ V}$ (Silicon).
- **Collector Characteristic (Output):** $I_C$ vs. $V_{CE}$ parameterized by $I_B$:
  - *Cutoff Region:* $V_{BE} \le 0\text{ V},\; I_C \approx 0$; both junctions reverse-biased.
  - *Active Region:* Base–Emitter forward-biased ($V_{BE} \approx 0.7\text{ V}$), Base–Collector reverse-biased ($V_{CB} > 0$).
  - *Saturation Region:* Both junctions forward-biased, $V_{CE} \le V_{CE(\text{sat})} \approx 0.2\text{ V}$.
  - *Early Effect:* Finite output slope in the Active region characterized by Early voltage $V_A$.

### 4. DC Load Line Analysis & Q-Point
- Applying KVL around the collector–emitter loop (with $I_E \approx I_C$):
  $$V_{CE} = V_{CC} - I_C(R_C + R_E)$$
- Endpoints:
  - Saturation current ($V_{CE} = 0$): $I_{C(\text{sat})} = \frac{V_{CC}}{R_C + R_E}$
  - Cutoff voltage ($I_C = 0$): $V_{CE(\text{cutoff})} = V_{CC}$
- Optimal midpoint biasing maximizes symmetrical AC dynamic voltage swing without saturation or cutoff clipping.

### 5. Biasing Topologies & Stability Factors
- **Fixed Bias (Base Bias):** Highly sensitive to temperature and $\beta$ manufacturing spread.
- **Emitter Bias (Current Feedback):** Incorporates emitter resistor $R_E$ for negative thermal feedback.
- **Voltage Divider Bias (Universal Bias):**
  - Thévenin equivalent at the base node:
    $$V_{\text{TH}} = V_{CC} \frac{R_2}{R_1 + R_2}, \quad R_{\text{TH}} = R_1 \parallel R_2 = \frac{R_1 R_2}{R_1 + R_2}$$
  - Exact base-loop current:
    $$I_B = \frac{V_{\text{TH}} - V_{BE}}{R_{\text{TH}} + (\beta + 1)R_E}$$
  - $\beta$-independent stiffness criterion: $R_{\text{TH}} \ll (\beta + 1) R_E$, establishing:
    $$I_C \approx I_E \approx \frac{V_{\text{TH}} - V_{BE}}{R_E}$$

### 6. Transistor as a Digital Switch
- Inverter circuit operation: Logic low input $\implies$ Cutoff ($V_{\text{out}} = V_{CC}$). Logic high input $\implies$ Saturated ($V_{\text{out}} = V_{CE(\text{sat})} \approx 0.2\text{ V}$).
- Base overdrive factor: $I_B > I_{B(\text{min})} = I_{C(\text{sat})} / \beta_{\text{min}}$.

### 7. Datasheet Parameter Evaluation
- Maximum collector continuous current $I_C$.
- Breakdown voltages: $V_{\text{CEO}}$, $V_{\text{CBO}}$, $V_{\text{EBO}}$.
- Gain-bandwidth product $f_T$ and transition frequency.

---

## Worked Design Example

**Problem — Voltage-Divider Bias Q-Point & DC Load Line Analysis:**
A Silicon NPN transistor ($\beta = 100$, $V_{BE} = 0.7\text{ V}$) is connected in a voltage-divider biased CE stage with $V_{CC} = 12\text{ V}$, $R_1 = 33\text{ k}\Omega$, $R_2 = 10\text{ k}\Omega$, $R_C = 1.8\text{ k}\Omega$, and $R_E = 1.0\text{ k}\Omega$.
1. Compute the base Thévenin equivalent ($V_{\text{TH}}$, $R_{\text{TH}}$) and verify the $\beta$-stability criterion $R_{\text{TH}} \le 0.1(\beta + 1)R_E$.
2. Calculate the exact quiescent currents ($I_B$, $I_{\text{CQ}}$, $I_E$) and quiescent collector-emitter voltage $V_{\text{CEQ}}$.
3. Determine the DC load-line endpoints ($I_{C(\text{sat})}$ and $V_{CE(\text{cutoff})}$) and confirm that the transistor is biased cleanly near the midpoint of the Active region.

::: details Click to view Step-by-Step Solution

#### Step 1: Base Thévenin Equivalent & Stiffness Check
$$
V_{\text{TH}} = V_{CC} \frac{R_2}{R_1 + R_2} = 12\text{ V} \times \frac{10\text{ k}\Omega}{33\text{ k}\Omega + 10\text{ k}\Omega} = \frac{120}{43}\text{ V} = \mathbf{2.791\text{ V}}
$$
$$
R_{\text{TH}} = R_1 \parallel R_2 = \frac{33 \times 10}{33 + 10}\text{ k}\Omega = \mathbf{7.674\text{ k}\Omega}
$$
Compare against reflected emitter resistance:
$$
(\beta + 1) R_E = (101)(1.0\text{ k}\Omega) = 101.0\text{ k}\Omega
$$
Since $R_{\text{TH}} = 7.674\text{ k}\Omega < 0.1(101.0\text{ k}\Omega) = 10.1\text{ k}\Omega$, the voltage divider is **stiff** and highly stable against $\beta$ spread.

#### Step 2: Exact Quiescent Operating Point $Q(V_{\text{CEQ}}, I_{\text{CQ}})$
Applying KVL around the base–emitter Thévenin loop:
$$
I_B = \frac{V_{\text{TH}} - V_{BE}}{R_{\text{TH}} + (\beta + 1)R_E} = \frac{2.791\text{ V} - 0.7\text{ V}}{7.674\text{ k}\Omega + 101.0\text{ k}\Omega} = \frac{2.091\text{ V}}{108.674\text{ k}\Omega} = \mathbf{19.24\,\mu\text{A}}
$$
Therefore:
$$
I_{\text{CQ}} = \beta I_B = 100 \times 19.24\,\mu\text{A} = \mathbf{1.924\text{ mA}}
$$
$$
I_E = (\beta + 1) I_B = 101 \times 19.24\,\mu\text{A} = \mathbf{1.943\text{ mA}}
$$
Applying KVL around the collector–emitter loop:
$$
V_{\text{CEQ}} = V_{CC} - I_{\text{CQ}} R_C - I_E R_E = 12\text{ V} - (1.924\text{ mA})(1.8\text{ k}\Omega) - (1.943\text{ mA})(1.0\text{ k}\Omega)
$$
$$
V_{\text{CEQ}} = 12 - 3.463 - 1.943 = \mathbf{6.59\text{ V}}
$$
Thus the exact Q-point is **$Q(6.59\text{ V},\; 1.92\text{ mA})$**.

#### Step 3: DC Load Line Endpoints & Midpoint Verification
- **Cutoff Intercept ($I_C = 0$):**
  $$V_{CE(\text{cutoff})} = V_{CC} = \mathbf{12.0\text{ V}}$$
- **Saturation Intercept ($V_{CE} \approx 0$):**
  $$I_{C(\text{sat})} = \frac{V_{CC}}{R_C + R_E} = \frac{12\text{ V}}{1.8\text{ k}\Omega + 1.0\text{ k}\Omega} = \frac{12}{2.8}\text{ mA} = \mathbf{4.29\text{ mA}}$$
- **Active-Region Check:** Because $V_{\text{CEQ}} = 6.59\text{ V} \approx 0.55\,V_{CC}$ ($> V_{CE(\text{sat})} \approx 0.2\text{ V}$) and $I_{\text{CQ}} = 1.92\text{ mA} \approx 0.45\,I_{C(\text{sat})}$, the Q-point sits cleanly near the center of the Active region for wide, symmetrical AC swing.

:::

---

## Interactive Self-Check Quiz

<QuizModule title="Module 2: Concept Check" :questions="questions" />
