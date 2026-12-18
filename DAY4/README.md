# DAY 4 – Static Behaviour and Noise Margin Analysis of CMOS Inverter using Sky130

## 1. Overview

Day 4 focuses on evaluating the static behaviour of a CMOS inverter and understanding its robustness against noise disturbances.

The main objective is to study the Voltage Transfer Characteristic (VTC), identify important voltage thresholds, understand Noise Margin High (NMH) and Noise Margin Low (NML), and analyse how transistor sizing affects the switching threshold and noise margins.

The practical experiment was performed using NGSpice and the SKY130 PDK through DC sweep analysis.

## 2. Learning Objectives

- Understand ideal and practical CMOS inverter characteristics.
- Identify VIL, VIH, VOL and VOH.
- Understand Noise Margin High and Noise Margin Low.
- Analyse the undefined input voltage region.
- Understand noise tolerance in digital circuits.
- Study the effect of PMOS-to-NMOS sizing ratio on switching threshold.
- Perform DC sweep analysis using NGSpice and SKY130.

## 3. Theory – Static Behaviour of CMOS Inverter

### 3.1 Ideal and Practical Voltage Transfer Characteristics

An ideal CMOS inverter has a sharp transition in its Voltage Transfer Characteristic (VTC), ideally at the switching threshold.

In a practical CMOS inverter, the transition occurs over a finite input voltage range.

The four important voltage parameters are:

| Parameter | Description |
|---|---|
| VIL | Maximum input voltage recognised as logic LOW |
| VIH | Minimum input voltage recognised as logic HIGH |
| VOL | Maximum output voltage recognised as logic LOW |
| VOH | Minimum output voltage recognised as logic HIGH |

The input voltage region between VIL and VIH is known as the undefined region.

### Handwritten Notes – Page 1

This page covers the CMOS inverter characteristics, ideal and practical VTC, and the definitions of the four voltage thresholds.

<img width="906" height="1279" alt="page1" src="https://github.com/user-attachments/assets/b6e5847d-4aa2-43e1-b80d-ff6651f0b756" />


### 3.2 Noise Margin Definitions

Noise margin represents the maximum unwanted voltage disturbance that a digital signal can tolerate without changing its correct logic interpretation.

**Noise Margin High (NMH)**

\[
NM_H = V_{OH} - V_{IH}
\]

**Noise Margin Low (NML)**

\[
NM_L = V_{IL} - V_{OL}
\]

A larger noise margin indicates better tolerance against unwanted noise disturbances.

### 3.3 Unity-Gain Points

VIL and VIH are determined from the two points on the VTC curve where the voltage transfer slope is approximately -1.

\[
\frac{dV_{out}}{dV_{in}}=-1
\]

These points define the boundaries of the valid input logic regions.

### 3.4 Noise Bump Behaviour

- A noise disturbance within the low noise margin can still be interpreted as logic LOW.
- A noise disturbance within the high noise margin can still be interpreted as logic HIGH.
- An input voltage within the undefined region may not be reliably recognised as either logic LOW or logic HIGH.

### Handwritten Notes – Page 2

This page covers noise margin definitions, unity-gain points, and noise bump behaviour.

<img width="912" height="1278" alt="page2" src="https://github.com/user-attachments/assets/bf3505aa-7c8a-491f-905c-369391e78dbe" />


## 4. Effect of Transistor Sizing on Switching Threshold and Noise Margin

The PMOS-to-NMOS sizing ratio influences the switching threshold (Vm) of a CMOS inverter.

Increasing the PMOS width relative to the NMOS width strengthens the pull-up network and generally shifts the switching threshold towards a higher input voltage.

The following table contains the theoretical values recorded in the handwritten notes.

**Theoretical example: TSMC 0.25 µm technology**

| PMOS/NMOS Sizing Ratio | NMH (V) | NML (V) | Vm (V) |
|---|---:|---:|---:|
| 1× | 0.30 | 0.30 | 0.99 |
| 2× | 0.35 | 0.30 | 1.20 |
| 3× | 0.40 | 0.30 | 1.25 |
| 4× | 0.42 | 0.27 | 1.30 |
| 5× | 0.42 | 0.27 | 1.44 |

### Observations

- Equal PMOS and NMOS sizing gives balanced noise margins in this theoretical example.
- Increasing PMOS sizing shifts the switching threshold towards a higher voltage.
- Noise margins change with the transistor sizing ratio.
- Transistor sizing is important for achieving the required inverter characteristics.

### Handwritten Notes – Page 3

This page contains the theoretical sizing ratio comparison, switching threshold analysis, and noise margin values.

<img width="1600" height="1122" alt="page 3" src="https://github.com/user-attachments/assets/3e938c19-4db3-40cc-ab59-65d3f369c13e" />


## 5. Practical Experiment – CMOS Inverter DC Analysis using SKY130

### 5.1 Simulation Environment

The practical experiment was performed using NGSpice with the SKY130 PDK.

| Parameter | Configuration |
|---|---|
| Technology | SKY130 |
| Simulation Tool | NGSpice |
| Process Corner | TT |
| Supply Voltage | 1.8 V |
| PMOS Model | pfet_01v8 |
| NMOS Model | nfet_01v8 |
| PMOS Width | 1 µm |
| NMOS Width | 0.36 µm |
| Channel Length | 0.15 µm |
| Load Capacitance | 50 fF |
| Analysis | DC Sweep |
| Input Sweep | 0 V to 1.8 V |
| Sweep Step | 0.01 V |

### 5.2 Working Directory and Setup Commands

The following commands were used to navigate to the circuit design workspace and inspect the available files.

```bash
cd ~/sky130CircuitDesignWorkshop
cd design
ls
```

### 5.3 CMOS Inverter DC Netlist

The SPICE netlist contains the PMOS and NMOS transistor models, supply voltage, input source, and load capacitance.

The TT process corner of the SKY130 library was used for DC analysis.

The input voltage was swept from 0 V to 1.8 V with a step size of 0.01 V.

**Simulation Netlist Screenshot**

<img width="1920" height="923" alt="1_day4_inv_dc_netlist_Wp1_Wn036 png" src="https://github.com/user-attachments/assets/227a3807-6a40-4ea1-a906-34709563ed86" />


### 5.4 Running DC Analysis using NGSpice

The netlist was opened using NGSpice.

```bash
ngspice <dc_netlist_filename>
```

If the netlist does not contain a `.control` block, the following commands can be entered inside the NGSpice prompt:

```spice
run
plot v(out) vs v(in)
```

The simulation produces the Voltage Transfer Characteristic of the CMOS inverter.

### 5.5 Voltage Transfer Characteristic (VTC)

The VTC represents the relationship between the input voltage and output voltage of the CMOS inverter.

**Observations:**

- When the input voltage is LOW, the output voltage remains HIGH.
- As the input voltage increases, the output voltage decreases.
- The transition occurs approximately around 0.85–0.90 V.
- When the input reaches a HIGH level, the output approaches LOW.

**Simulation Result – VTC Plot**

<img width="1920" height="923" alt="02_day4_inv_vtc_plot_Wp1_Wn036 png" src="https://github.com/user-attachments/assets/c1ede1c7-02c3-4b09-bf55-885a9201a57d" />


### 5.6 VTC Cursor Measurements

Cursor measurements were captured from the VTC plot to examine two points along the transition region.

| Measurement | Input Voltage (V) | Output Voltage (V) |
|---|---:|---:|
| Point 1 | 0.831967 | 1.51818 |
| Point 2 | 1.0041 | 0.0863636 |

These values represent the recorded cursor coordinates from the simulation.

**Important:** These coordinates are not independently verified VIL and VIH values. To identify VIL and VIH, the slope at each point must be checked and confirmed to be approximately -1.

**Simulation Result – Cursor Measurements**

<img width="1920" height="923" alt="03_day4_inv_vtc_cursor_points_VIL_VIH png" src="https://github.com/user-attachments/assets/2fe9d3b9-a2f7-4604-9ee3-039412e7f2f3" />


## 6. Course Progress – DAY4

All five lectures under the Day 4 static behaviour and noise margin section were completed.

The completed topics include:

- Introduction to static behaviour.
- Noise margin fundamentals.
- Noise margin analysis.
- Noise margin characteristics.
- SKY130 noise margin practical analysis.

## 7. Key Learnings

1. Understood the difference between ideal and practical CMOS inverter VTC characteristics.
2. Learned the significance of VIL, VIH, VOL and VOH.
3. Understood the calculation of Noise Margin High and Noise Margin Low.
4. Studied the undefined input region and its importance in digital circuit design.
5. Learned how noise disturbances affect logic-level interpretation.
6. Analysed how PMOS-to-NMOS sizing influences switching threshold and noise margins.
7. Performed DC sweep analysis using NGSpice and the SKY130 PDK.
8. Captured and examined cursor measurements from the VTC plot.

## 8. Conclusion

Day 4 provided a practical understanding of the static behaviour and noise tolerance of CMOS inverters.

By combining theoretical analysis with NGSpice simulations using the SKY130 PDK, I studied voltage transfer characteristics, noise margins, and the influence of transistor sizing on inverter switching behaviour.

This experiment strengthened my understanding of CMOS inverter robustness and its importance in reliable digital circuit design.

---

**Tools and Technologies:** NGSpice | SKY130 PDK | CMOS Inverter | SPICE Simulation | DC Analysis | VTC | Noise Margin Analysis
