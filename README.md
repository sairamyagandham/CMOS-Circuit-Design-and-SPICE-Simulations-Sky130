# CMOS Circuit Design and SPICE Simulations using Sky130

![Domain](https://img.shields.io/badge/Domain-VLSI%20Design-blue)
![Technology](https://img.shields.io/badge/Technology-SKY130-orange)
![Simulation](https://img.shields.io/badge/Tool-NGspice-green)
![Duration](https://img.shields.io/badge/Learning%20Journey-5%20Days-success)

## 1. Project Overview

This repository documents my hands-on learning journey in **CMOS Circuit Design and SPICE Simulations using the SkyWater SKY130 PDK**.

The project focuses on understanding MOS transistor fundamentals, CMOS inverter design, switching characteristics, static behaviour, noise margins, power supply scaling and device variations through theoretical study and practical SPICE simulations.

Over five days, I explored NMOS transistor operation, velocity saturation, CMOS Voltage Transfer Characteristics (VTC), transistor sizing, transient analysis and the effects of fabrication and device variations.

The practical experiments were performed using **NGspice and the Sky130 PDK**, combining theoretical concepts with transistor-level circuit simulations.

## 2. Project Objectives

- Understand the fundamentals of CMOS technology and MOS transistor operation.
- Study NMOS operating regions and drain current characteristics.
- Understand velocity saturation and short-channel effects.
- Design and analyse CMOS inverter circuits.
- Study Voltage Transfer Characteristics (VTC) and switching behaviour.
- Analyse the effect of PMOS and NMOS transistor sizing.
- Understand static behaviour and noise margins of CMOS inverters.
- Explore power supply scaling and its impact on switching energy.
- Study fabrication process variations and device variations.
- Perform transistor-level SPICE simulations using the Sky130 PDK.

## 3. Five-Day Learning Roadmap

### DAY 1 – Basics of NMOS and Introduction to SPICE

**Topics Covered**

- Introduction to CMOS technology.
- NMOS transistor structure and working principle.
- Four terminals of MOSFET: Gate, Drain, Source and Body.
- Strong inversion and threshold voltage.
- Body effect and threshold voltage variation.
- NMOS operating regions:
  - Cut-off region.
  - Linear or resistive region.
  - Saturation region.
- Drift current and pinch-off.
- Channel-length modulation.
- Introduction to SPICE and SPICE netlist structure.
- Sky130 NMOS device model exploration.

**Practical Work**

- Explored the Sky130 NMOS transistor model `sky130_fd_pr__nfet_01v8`.
- Prepared an NMOS SPICE testbench.
- Performed DC sweep analysis using NGspice.
- Analysed drain current versus drain-to-source voltage (Id–Vds) characteristics.

**Learning Outcome**

Developed an understanding of NMOS transistor operation, its electrical characteristics and the basics of transistor-level circuit simulation.

**Detailed Documentation:** [DAY 1 – Basics of NMOS and SPICE](DAY1/README.md)

---

### DAY 2 – Velocity Saturation and CMOS Voltage Transfer Characteristics

**Topics Covered**

- Carrier velocity and electric field relationship.
- Velocity saturation effect in MOSFETs.
- Critical electric field and saturation velocity.
- Long-channel and short-channel MOSFET comparison.
- Drain current behaviour under velocity saturation.
- Effect of channel length on transistor performance.
- NMOS and PMOS characteristics.
- NMOS and PMOS load curves.
- Introduction to CMOS inverter operation.
- Derivation of CMOS Voltage Transfer Characteristics.

**Practical Work**

- Performed SPICE simulations of NMOS drain current characteristics.
- Analysed Id–Vds and Id–Vgs curves.
- Studied differences between long-channel and short-channel transistor behaviour.
- Explored CMOS inverter operation using transistor characteristics.

**Learning Outcome**

Understood how velocity saturation affects MOSFET behaviour and how NMOS and PMOS characteristics contribute to CMOS inverter operation.

**Detailed Documentation:** [DAY 2 – Velocity Saturation and CMOS VTC](DAY2/README.md)

---

### DAY 3 – CMOS Switching Characteristics and Voltage Transfer Characteristics

**Topics Covered**

- CMOS inverter structure and operation.
- PMOS and NMOS transistor connections.
- SPICE circuit preparation and node identification.
- Transistor sizing and W/L ratio.
- CMOS Voltage Transfer Characteristics.
- Switching threshold voltage (Vm).
- Five operating regions of a CMOS inverter.
- Effect of PMOS-to-NMOS sizing ratio.
- CMOS inverter DC analysis.
- Transient response analysis.
- Rise time, fall time and propagation delay.

**Practical Work**

- Designed a CMOS inverter using SPICE netlists.
- Studied different PMOS sizing configurations.
- Performed DC sweep analysis using NGspice.
- Generated and analysed inverter VTC curves.
- Performed transient simulation to study switching behaviour.
- Compared rise and fall delays.

**Learning Outcome**

Gained practical understanding of CMOS inverter design, transistor sizing, switching threshold and transient response.

**Detailed Documentation:** [DAY 3 – CMOS Switching Characteristics](DAY3/README.md)

---

### DAY 4 – Static Behaviour and Noise Margin Analysis of CMOS Inverter

**Topics Covered**

- Static behaviour of CMOS inverters.
- Ideal and practical Voltage Transfer Characteristics.
- Output HIGH voltage (VOH).
- Output LOW voltage (VOL).
- Input LOW voltage (VIL).
- Input HIGH voltage (VIH).
- Undefined input voltage region.
- Noise Margin High (NMH).
- Noise Margin Low (NML).
- Unity-gain points.
- Noise bump behaviour.
- Effect of PMOS-to-NMOS sizing ratio on switching threshold and noise margins.

**Important Equations**

Noise Margin High:

\[
NM_H=V_{OH}-V_{IH}
\]

Noise Margin Low:

\[
NM_L=V_{IL}-V_{OL}
\]

Unity-gain condition:

\[
\frac{dV_{out}}{dV_{in}}=-1
\]

**Practical Work**

- Performed CMOS inverter DC sweep analysis using NGspice and Sky130.
- Studied practical inverter VTC characteristics.
- Identified VIL, VIH, VOH and VOL.
- Analysed noise margins.
- Studied the influence of transistor sizing on inverter switching behaviour.

**Learning Outcome**

Understood the static characteristics of CMOS inverters, noise tolerance and the importance of noise margins in reliable digital circuit design.

**Detailed Documentation:** [DAY 4 – Static Behaviour and Noise Margin Analysis](DAY4/README.md)

---

### DAY 5 – CMOS Power Supply and Device Variation Robustness Evaluation

**Topics Covered**

- CMOS power supply scaling.
- Switching energy and power consumption.
- Sources of variations in the etching process.
- Sources of variations due to oxide thickness.
- CMOS transistor fabrication variations.
- Single CMOS inverter and inverter chain.
- Strong PMOS and weak NMOS conditions.
- Weak PMOS and strong NMOS conditions.
- CMOS device variation analysis.
- Inverter robustness evaluation.

**Important Equations**

Switching Energy:

\[
E=\frac{1}{2}CV_{DD}^{2}
\]

Gate Oxide Capacitance:

\[
C_{ox}=\frac{\varepsilon_{ox}}{t_{ox}}
\]

**Practical Work**

- Studied CMOS inverter behaviour under different supply voltage conditions.
- Analysed the effect of supply voltage variation on DC characteristics.
- Explored the effects of transistor dimension variations.
- Studied the impact of oxide thickness variations.
- Performed device variation simulations using NGspice.
- Compared CMOS inverter characteristics under different transistor strength conditions.

**Learning Outcome**

Developed an understanding of power supply scaling, fabrication variations and their influence on CMOS inverter performance and robustness.

**Detailed Documentation:** [DAY 5 – Power Supply and Device Variation Analysis](DAY5/README.md)

---

## 4. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| NGspice | SPICE circuit simulation |
| SkyWater SKY130 PDK | CMOS transistor models and technology |
| Linux / Ubuntu | Simulation environment |
| SPICE Netlists | Circuit description and simulation |
| CMOS / MOSFET | Transistor-level circuit design |
| DC Analysis | Transistor and inverter characteristics |
| Transient Analysis | Switching response analysis |

## 5. Practical Simulation Workflow

The following workflow represents the general simulation process followed throughout this project.

1. Understand the circuit and its theoretical operation.
2. Identify the required transistor models from the Sky130 PDK.
3. Prepare the SPICE netlist.
4. Define transistor dimensions, supply voltages and circuit parameters.
5. Load the SPICE netlist using NGspice.
6. Perform the required DC or transient analysis.
7. Generate simulation plots.
8. Analyse the simulation results and compare them with theoretical concepts.
9. Document the observations and simulation results.

### Basic NGspice Commands

Start NGspice:

```bash
ngspice
```

Load a SPICE netlist:

```text
source filename.spice
```

Perform DC analysis:

```text
dc Vinput 0 1.8 0.01
```

Perform transient analysis:

```text
tran 1p 20n
```

*Note: These are general command examples. Actual netlist filenames, sweep variables, step sizes and transient parameters depend on the individual experiments.*

## 6. Repository Structure

```text
CMOS-Circuit-Design-and-SPICE-Simulations-Sky130/
│
├── README.md
│
├── DAY1/
│   ├── README.md
│   └── [Simulation files and documentation]
│
├── DAY2/
│   ├── README.md
│   └── [Simulation files and documentation]
│
├── DAY3/
│   ├── README.md
│   └── [Simulation files and documentation]
│
├── DAY4/
│   ├── README.md
│   └── [Simulation files and documentation]
│
└── DAY5/
    ├── README.md
    └── [Simulation files and documentation]
```

Each DAY folder contains its respective detailed documentation, practical simulation work, commands, handwritten notes and relevant screenshots.

## 7. Key Learning Outcomes

Throughout this five-day learning journey, I developed knowledge and practical experience in:

- Understanding NMOS transistor fundamentals and operating regions.
- Analysing MOSFET drain current characteristics.
- Understanding velocity saturation and short-channel effects.
- Designing and analysing CMOS inverter circuits.
- Studying switching threshold and voltage transfer characteristics.
- Understanding transistor sizing and its influence on circuit behaviour.
- Analysing static characteristics and noise margins.
- Evaluating CMOS power supply scaling.
- Understanding fabrication process and device variations.
- Performing transistor-level simulations using NGspice and the Sky130 PDK.
- Connecting theoretical semiconductor concepts with practical simulation results.

## 8. Conclusion

This five-day learning journey provided a foundation in CMOS circuit design and transistor-level SPICE simulations using the SkyWater SKY130 PDK.

Starting from NMOS transistor fundamentals, the project progressed through velocity saturation, CMOS inverter design, switching characteristics, static behaviour, noise margin analysis and power supply and device variation evaluation.

By combining theoretical concepts with SPICE netlists and simulation results, I gained practical exposure to CMOS circuit analysis and developed a better understanding of transistor-level VLSI design.

This repository serves as a record of my learning progress and practical experiments in CMOS circuit design.

---

## Project Information

| Category | Details |
|---|---|
| Project | CMOS Circuit Design and SPICE Simulations using Sky130 |
| Domain | VLSI Design |
| Focus Areas | CMOS, MOSFET, SPICE Simulation |
| Technology | SkyWater SKY130 PDK |
| Simulation Tool | NGspice |
| Duration | 5 Days |
