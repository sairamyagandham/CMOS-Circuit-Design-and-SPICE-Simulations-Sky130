# Day 1 – Basics of NMOS and Introduction to SPICE

## 1. Overview

Day 1 of **CMOS Circuit Design and SPICE Simulations using Sky130** focuses on understanding NMOS transistor fundamentals, operating regions, drain current characteristics, and the basics of SPICE simulation.

The session combines theoretical concepts with practical exploration of the SkyWater SKY130 Process Design Kit (PDK) and Ngspice simulator.

The practical work includes examining the `nfet_01v8` transistor model, preparing a SPICE testbench, and performing DC analysis to study the relationship between drain current (\(I_d\)) and drain-to-source voltage (\(V_{ds}\)).

## 2. Learning Objectives

- Understand NMOS transistor structure and working principles.
- Study strong inversion and threshold voltage.
- Understand the body effect.
- Analyze NMOS operating regions.
- Understand drift current, pinch-off, and channel-length modulation.
- Explore SKY130 transistor model files.
- Learn SPICE netlist structure and syntax.
- Perform DC sweep analysis using Ngspice.
- Interpret transistor drain current characteristics.

## 3. CMOS and NMOS Fundamentals

A CMOS circuit consists of PMOS and NMOS transistors connected in a particular configuration to perform the required logical functionality.

An NMOS transistor is a four-terminal semiconductor device consisting of Gate (G), Drain (D), Source (S), and Body (B).

The device contains a P-type substrate, heavily doped N+ source and drain regions, and a gate separated from the substrate by an insulating oxide layer.

### Strong Inversion

When a positive gate-to-source voltage (\(V_{gs}\)) is applied, electrons are attracted towards the semiconductor surface beneath the gate.

With increasing gate voltage, the surface changes from P-type behavior towards N-type behavior. This phenomenon is known as strong inversion.

### Threshold Voltage

The gate-to-source voltage at which strong inversion occurs is called threshold voltage (\(V_t\)).

<img width="916" height="1278" alt="page2" src="https://github.com/user-attachments/assets/9dcedf18-f8ab-4ae3-aee9-8483d9b7f27d" />

*Reference notes: NMOS structure, device terminals, and strong inversion.*

## 4. Threshold Voltage and Body Effect

The body effect describes the influence of source-to-body voltage (\(V_{sb}\)) on the threshold voltage of an NMOS transistor.

The threshold voltage equation is:

\[
V_t=V_{t0}+\gamma
\left[
\sqrt{2\phi_f+V_{sb}}-\sqrt{2\phi_f}
\right]
\]

Where:

- \(V_{t0}\) – Threshold voltage at zero body bias.
- \(\gamma\) – Body effect coefficient.
- \(\phi_f\) – Fermi potential.
- \(V_{sb}\) – Source-to-body voltage.

As reverse body bias increases, the threshold voltage generally increases.

<img width="904" height="1278" alt="page4" src="https://github.com/user-attachments/assets/8aa89bb1-1806-4a26-b340-0ae2e42d3cc4" />

*Reference notes: Body effect coefficient, Fermi potential, and threshold voltage.*

## 5. NMOS Regions of Operation

An NMOS transistor operates in three major regions:

### 5.1 Cut-off Region

\[
V_{gs}<V_t
\]

The transistor is ideally OFF because the inversion channel is not formed.

### 5.2 Linear or Resistive Region

\[
V_{gs}>V_t
\]

\[
0\leq V_{ds}<V_{gs}-V_t
\]

The drain current is:

\[
I_d=k_n\left[(V_{gs}-V_t)V_{ds}
-\frac{V_{ds}^2}{2}\right]
\]

### 5.3 Saturation Region

\[
V_{ds}\geq V_{gs}-V_t
\]

The ideal saturation drain current is:

\[
I_d=\frac{k_n}{2}(V_{gs}-V_t)^2
\]

Where:

\[
k_n=\mu_n C_{ox}\frac{W}{L}
\]

### Pinch-off and Channel-Length Modulation

When the drain voltage increases, the depletion region near the drain expands and the effective channel length decreases.

This phenomenon is called channel-length modulation.

<img width="922" height="1280" alt="page7" src="https://github.com/user-attachments/assets/9690f1d1-e7c3-4a51-a77c-839c98856181" />


*Reference notes: Drain current equations, saturation conditions, and channel-length modulation.*

## 6. Introduction to SPICE

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is used to simulate and analyze the electrical behavior of electronic circuits before physical fabrication.

### Why SPICE?

- Circuit simulation.
- Voltage and current analysis.
- Timing analysis.
- Power analysis.
- Transistor-level verification.
- Design optimization.

### SPICE Netlist

A SPICE netlist is a text-based description of an electrical circuit.

A MOSFET instance follows the general format:

```spice
Mname Drain Gate Source Bulk Model_Name W=value L=value
```

The model name and terminal ordering must match the selected technology model.

<img width="908" height="1281" alt="page9" src="https://github.com/user-attachments/assets/db699aba-e98b-4b37-89af-105865ce04f3" />

*Reference notes: SPICE setup, MOSFET netlist structure, and technology files.*

## 7. SKY130 PDK Model Exploration

The SkyWater SKY130 PDK provides technology-specific transistor models for circuit simulation.

During the practical session, the following model files and parameters were explored:

- `all.spice` – Global model configuration and `dlc_rotweak` parameters.
- `sky130_fd_pr__nfet_01v8` – NMOS device model.
- Geometry binning parameters.
- BSIM4 model parameters.
- Capacitance and parasitic parameters.
- Process corner definitions.

### Global Model Configuration

<img width="1920" height="923" alt="01_sky130_models_all_spice png" src="https://github.com/user-attachments/assets/9650fa74-7cff-4284-9e64-310d3652545b" />


*Exploration of global parameters in the SKY130 model files.*

## 8. Practical Experiment – NMOS DC Analysis

### Objective

To perform DC analysis of the SKY130 `nfet_01v8` transistor and study the variation of drain current (\(I_d\)) with drain-to-source voltage (\(V_{ds}\)) for different gate voltage values.

### Device Configuration

| Parameter | Value |
|---|---|
| Transistor model | `sky130_fd_pr__nfet_01v8` |
| Width (W) | 5 |
| Length (L) | 2 |
| Analysis | DC Sweep |
| Drain voltage range | 0 V – 1.8 V |
| Drain voltage step | 0.1 V |
| Gate voltage range | 0 V – 1.8 V |
| Gate voltage step | 0.2 V |

### SPICE Testbench

The practical exercise used a testbench named `day1_nfet.spice`.

The transistor was instantiated using the SKY130 `nfet_01v8` model with the specified width and length.

The DC sweep command:

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

This performs a nested DC sweep, varying the drain supply voltage and stepping the gate input voltage.

<img width="1920" height="923" alt="02_nfet_01v8_dc_testbench png" src="https://github.com/user-attachments/assets/7305875c-4aed-4e9d-a2b3-2a9e6ca55132" />


*SPICE netlist showing the NFET instance and DC sweep configuration.*

### Running the Simulation

The testbench was executed using Ngspice.

The terminal output was examined to identify active simulation vectors and generate the drain-current versus drain-voltage plot.

<img width="1920" height="923" alt="03_ngspice_terminal_and_id_vds_plot png" src="https://github.com/user-attachments/assets/428c9edd-811f-4212-b519-586b8fe37939" />


### Simulation Results – Id vs Vds

The DC simulation produces a family of drain-current curves for different gate voltage values.

**Observations:**

- Drain current varies with the applied gate voltage.
- Increasing gate voltage increases the inversion charge.
- The transistor exhibits resistive-region behavior at lower drain voltages.
- As drain voltage increases, the transistor approaches saturation.
- Different gate voltage values produce different drain-current characteristics.

<img width="1920" height="923" alt="04_nfet_01v8_id_vs_vds_curves png" src="https://github.com/user-attachments/assets/b5feb8b5-ef86-46ec-975e-a601618b0fd7" />


*Simulated family of Id–Vds curves across stepped gate voltages.*

### Zoomed-in Curve Analysis

A zoomed-in view was used to examine the low-current region of the simulated characteristics.

The selected plot window covers a drain voltage range of approximately 1.41 V to 1.55 V, with drain current up to approximately 24 µA.

<img width="1920" height="923" alt="08_nfet_01v8_zoomed_saturation_curves png" src="https://github.com/user-attachments/assets/874b4e41-1316-4d59-9554-9c5daee3dbee" />


*Detailed examination of the low-current region of the simulated curves.*

## 9. Key Learnings

- Understood the physical structure and working principle of NMOS transistors.
- Studied strong inversion, threshold voltage, and body effect.
- Analyzed cut-off, linear, and saturation operating regions.
- Understood pinch-off and channel-length modulation.
- Explored SKY130 transistor models and BSIM4 parameters.
- Learned the structure of SPICE netlists.
- Performed DC sweep simulation using Ngspice.
- Analyzed drain current versus drain-to-source voltage characteristics.

## 10. Conclusion

Day 1 established the foundation for understanding NMOS transistor operation and transistor-level circuit simulation.

The combination of theoretical analysis, SKY130 model exploration, and practical Ngspice simulation provided an understanding of how transistor characteristics can be studied using SPICE.

The DC analysis of the `nfet_01v8` device demonstrated the relationship between drain current, drain voltage, and gate voltage.

These concepts provide the foundation for the upcoming CMOS circuit design and simulation sessions.

---

**Course:** CMOS Circuit Design and SPICE Simulations using Sky130

**Day:** 01 – Basics of NMOS

**Technology:** SkyWater SKY130 PDK

**Simulator:** Ngspice
