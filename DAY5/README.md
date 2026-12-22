# DAY 5 – CMOS Power Supply and Device Variation Robustness Evaluation

## Overview

Day 5 focuses on analysing the effects of power supply scaling, fabrication process variations and device variations on CMOS inverter characteristics using NGspice and the Sky130 PDK.

The experiments help understand how variations in supply voltage, transistor dimensions and device strength influence the voltage transfer characteristics and switching behaviour of CMOS inverters.

Both theoretical concepts and practical SPICE simulations are covered to study the robustness of CMOS circuits under different operating conditions.

## Objectives

- Understand CMOS power supply scaling and its impact on switching energy.
- Study the sources of variations during the semiconductor fabrication process.
- Understand the effects of oxide thickness variations.
- Analyse strong PMOS and strong NMOS conditions.
- Perform SPICE simulations to evaluate CMOS inverter device variations.
- Observe changes in voltage transfer characteristics under different conditions.

---

# 1. CMOS Power Supply Scaling

Power supply scaling refers to reducing the supply voltage (VDD) of a CMOS circuit to reduce power consumption and switching energy.

The switching energy of a CMOS circuit is given by:

\[
E=\frac{1}{2}CV_{DD}^{2}
\]

Where:

- E – Switching energy
- C – Load capacitance
- VDD – Supply voltage

Since energy is proportional to the square of the supply voltage, reducing VDD significantly reduces switching energy.

### Effects of Power Supply Scaling

- Reduction in switching energy.
- Reduction in dynamic power consumption.
- Changes in voltage transfer characteristics.
- Changes in inverter switching behaviour.
- Trade-off between power consumption and circuit performance.

### Practical Simulation

The effect of supply voltage variation was studied using NGspice and the Sky130 PDK.

**Terminal command:**

```bash
ngspice
```

Load the corresponding SPICE netlist:

```text
source <supply_variation_netlist.spice>
```

The simulation netlist was used to evaluate the inverter response under different supply voltage conditions.

### Simulation Netlist

<img width="1920" height="923" alt="01_inverter_supply_variation_netlist png" src="https://github.com/user-attachments/assets/67f5f1e2-3993-48a0-931f-f712b10c496f" />


### DC Characteristics

<img width="1920" height="923" alt="02_inverter_supply_variation_dc_plot png" src="https://github.com/user-attachments/assets/919538e0-d159-451c-922c-1dac42c8bd49" />


The DC plot illustrates the changes in the inverter voltage transfer characteristics with different supply voltage conditions.

### Handwritten Notes – Power Supply Scaling

The following notes contain the circuit diagrams, power supply scaling concepts, voltage transfer characteristics and energy-related observations.

![<img width="1600" height="1192" alt="page1" src="https://github.com/user-attachments/assets/78f06f0b-dbab-4b54-90ed-3b9bef09aed2" />


---

# 2. Sources of Variations in the Etching Process

Process variations are differences in the physical characteristics of semiconductor devices caused by variations during fabrication.

Etching is an important semiconductor manufacturing process used to remove unwanted material and define device structures.

Variations during etching can affect the physical dimensions of MOS transistors.

### Single CMOS Inverter

A CMOS inverter consists of:

- PMOS transistor connected to VDD.
- NMOS transistor connected to VSS.
- Common gate connection as input.
- Common drain connection as output.

### Inverter Chain

An inverter chain consists of multiple CMOS inverters connected in series.

Variations in transistor dimensions can influence the electrical characteristics of individual inverters and the overall inverter chain.

### Effects of Etching Variations

- Changes in transistor dimensions.
- Variations in effective channel length.
- Changes in drain current.
- Variations in switching characteristics.
- Changes in voltage transfer characteristics.

The drain current in the saturation region can be approximately expressed as:

\[
I_D=\frac{1}{2}\mu C_{ox}\frac{W}{L}(V_{GS}-V_T)^2
\]

Where:

- μ – Carrier mobility
- Cox – Gate oxide capacitance per unit area
- W – Channel width
- L – Channel length
- VGS – Gate-to-source voltage
- VT – Threshold voltage

### Handwritten Notes – Etching Process Variations

The following handwritten notes illustrate a single inverter, inverter chain, transistor structure and the effects of fabrication variations.

<img width="832" height="1280" alt="page2" src="https://github.com/user-attachments/assets/32638c69-7932-49d1-bdca-f82c8828b627" />


---

# 3. Sources of Variations Due to Oxide Thickness

Oxide thickness variations are another important source of process variations in MOS transistors.

The gate oxide thickness directly influences the gate oxide capacitance and transistor electrical characteristics.

The gate oxide capacitance per unit area is:

\[
C_{ox}=\frac{\varepsilon_{ox}}{t_{ox}}
\]

Where:

- εox – Permittivity of the gate oxide.
- tox – Gate oxide thickness.

### Ideal and Actual Oxidation Process

In an ideal oxidation process, uniform oxide thickness is assumed across the semiconductor wafer.

In an actual fabrication process, oxide thickness may vary due to manufacturing variations.

### Effects of Oxide Thickness Variations

- Changes in gate oxide capacitance.
- Variations in transistor drain current.
- Changes in transistor electrical characteristics.
- Variations in inverter switching behaviour.
- Differences in inverter chain performance.

### Handwritten Notes – Oxide Thickness Variations

The following notes illustrate the transistor cross-sectional structure, ideal and actual oxidation processes, and their influence on MOS transistor characteristics.

<img width="858" height="1279" alt="page3" src="https://github.com/user-attachments/assets/ac365a61-3c64-4c82-859d-d2e6f1a0a57f" />


---

# 4. CMOS Device Variations

Device variations occur due to differences in the physical dimensions and electrical characteristics of PMOS and NMOS transistors.

The relative strength of PMOS and NMOS transistors affects the switching threshold and voltage transfer characteristics of a CMOS inverter.

Two different device conditions were studied.

## 4.1 Strong PMOS – Weak NMOS

In this condition, the PMOS transistor has greater drive strength compared to the NMOS transistor.

- Stronger pull-up behaviour.
- Weaker pull-down behaviour.
- Shift in inverter switching characteristics.
- Changes in the voltage transfer curve.

## 4.2 Weak PMOS – Strong NMOS

In this condition, the NMOS transistor has greater drive strength compared to the PMOS transistor.

- Stronger pull-down behaviour.
- Weaker pull-up behaviour.
- Switching characteristics shift in the opposite direction.
- Changes in the voltage transfer curve.

## 4.3 Practical SPICE Simulation

Device variation was evaluated by changing the relative transistor sizing of the PMOS and NMOS devices.

### Terminal Command

```bash
ngspice
```

Load the device variation netlist:

```text
source <device_variation_netlist.spice>
```

The simulation was used to study how different transistor strengths influence the DC characteristics of the CMOS inverter.

### Simulation Netlist

<img width="1920" height="923" alt="03_inverter_device_variation_wp7_wn042_netlist png" src="https://github.com/user-attachments/assets/9bdc15da-6063-409e-9504-e4c923c95b02" />

### DC Characteristics

<img width="1920" height="923" alt="04_inverter_device_variation_wp7_wn042_dc_plot png" src="https://github.com/user-attachments/assets/0f8db877-042c-4310-9037-e9f022a42690" />


The DC characteristics show the impact of transistor sizing variations on the inverter voltage transfer characteristics.

### Handwritten Notes – Device Variations

The following notes illustrate strong PMOS and weak NMOS conditions, weak PMOS and strong NMOS conditions, and the corresponding changes in inverter characteristics.

<img width="1280" height="979" alt="page4" src="https://github.com/user-attachments/assets/7f061bcb-0f3f-4af6-b075-5274ce7dd93b" />


---

# 5. Key Observations

From the theoretical study and SPICE simulations:

1. Power supply scaling influences the switching energy and voltage transfer characteristics of CMOS inverters.
2. Reducing supply voltage helps reduce switching energy.
3. Etching process variations can affect transistor dimensions and electrical characteristics.
4. Oxide thickness variations influence gate capacitance and transistor behaviour.
5. Strong PMOS and strong NMOS conditions produce different inverter switching characteristics.
6. Device variations can shift the voltage transfer characteristic.
7. CMOS inverter robustness must be evaluated under different operating conditions and fabrication variations.

---

# 6. Key Learnings

Through Day 5, I gained an understanding of:

- CMOS power supply scaling and switching energy.
- The relationship between supply voltage and energy consumption.
- Sources of variations during semiconductor fabrication.
- The influence of oxide thickness on MOS transistor characteristics.
- The effect of PMOS and NMOS strength variations.
- Analysing inverter DC characteristics using NGspice.
- The importance of device variation analysis in robust CMOS circuit design.

---

# 7. Tools and Technologies Used

- NGspice
- Sky130 PDK
- SPICE Netlists
- CMOS Inverter
- DC Analysis
- Linux Terminal

---

# Conclusion

Day 5 provided practical and theoretical understanding of CMOS power supply scaling, fabrication process variations and device variation analysis.

Using NGspice and the Sky130 PDK, I explored how changes in supply voltage and transistor strength influence CMOS inverter characteristics.

These experiments helped strengthen my understanding of CMOS inverter behaviour and the importance of designing robust circuits under different process and operating conditions.
