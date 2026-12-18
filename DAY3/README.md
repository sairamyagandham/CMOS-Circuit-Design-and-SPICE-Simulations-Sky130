# Day 3 – CMOS Switching Characteristics and Voltage Transfer Characteristics

## 1. Overview

Day 3 of **CMOS Circuit Design and SPICE Simulations using Sky130** focuses on CMOS inverter design, switching characteristics, Voltage Transfer Characteristics (VTC), and transient analysis.

The sessions cover the operation of complementary NMOS and PMOS transistors, the effect of transistor sizing on inverter switching behavior, and the relationship between input and output voltages.

The practical exercises involve designing a CMOS inverter using the SKY130 PDK, performing DC analysis using Ngspice, and studying the inverter response through transient simulation.

The theoretical sessions also cover switching threshold derivation, PMOS-to-NMOS sizing ratios, operating regions, and rise and fall delay comparison.

## 2. Learning Objectives

- Understand CMOS inverter structure and operation.
- Learn SPICE netlist preparation and circuit node identification.
- Understand Voltage Transfer Characteristics (VTC).
- Study switching threshold voltage (\(V_m\)).
- Understand the five operating regions of a CMOS inverter.
- Analyze the effect of PMOS and NMOS sizing.
- Perform DC sweep analysis using Ngspice.
- Perform transient analysis of a CMOS inverter.
- Understand rise and fall delays.

## 3. CMOS Inverter Design and SPICE Setup

A CMOS inverter consists of two complementary MOSFETs:

- **PMOS:** Connected between the supply voltage and output.
- **NMOS:** Connected between the output and ground.

The gates of both transistors are connected to the input, while their drains are connected together to form the output.

### 3.1 SPICE Circuit Preparation

The following steps are required before preparing a SPICE netlist:

1. Identify the circuit components.
2. Determine component values and transistor dimensions.
3. Identify electrical connections.
4. Assign appropriate names to circuit nodes.

The main nodes are:

| Node | Description |
|---|---|
| `in` | Input voltage |
| `out` | Output voltage |
| `vdd` | Supply voltage |
| `0` | Ground reference |

### Handwritten Notes – Page 1

The first page covers the CMOS inverter schematic, PMOS and NMOS connections, component values, load capacitance, and node naming.

<img width="1319" height="1185" alt="page1" src="https://github.com/user-attachments/assets/be83e0fc-baf8-498a-8f8d-fc82eb680860" />


## 4. Transistor Sizing and SPICE Netlist

The transistor width-to-length ratio (\(W/L\)) determines the drive strength of a MOSFET.

The theoretical exercise considers a 2.5 V CMOS inverter using a TSMC 0.25 µm model.

### 4.1 Equal Sizing

\[
W_n=W_p=0.375\,\mu m
\]

\[
L_n=L_p=0.25\,\mu m
\]

Therefore:

\[
W_n/L_n=W_p/L_p=1.5
\]

### 4.2 Wider PMOS

\[
W_n=0.375\,\mu m
\]

\[
W_p=0.9375\,\mu m
\]

\[
L_n=L_p=0.25\,\mu m
\]

The PMOS-to-NMOS sizing ratio is:

\[
\frac{(W_p/L_p)}{(W_n/L_n)}=2.5
\]

Increasing PMOS width improves pull-up strength and influences the switching threshold and rise delay.

### Handwritten Notes – Page 2

The second page covers SPICE deck preparation, model inclusion, DC sweep commands, and the two transistor sizing configurations.

<img width="1498" height="1600" alt="page2" src="https://github.com/user-attachments/assets/1f24929e-53bf-4800-9ddf-bb2e04a30653" />


## 5. Voltage Transfer Characteristics (VTC)

The Voltage Transfer Characteristic represents the relationship between the input and output voltages of a CMOS inverter.

\[
V_{out}=f(V_{in})
\]

- When the input is LOW, PMOS is ON and NMOS is OFF.
- When the input is HIGH, PMOS is OFF and NMOS is ON.
- During switching, both transistors influence the output voltage.

### 5.1 Switching Threshold Voltage

The switching threshold voltage (\(V_m\)) is the point where:

\[
V_{in}=V_{out}=V_m
\]

At this point, the PMOS and NMOS drain currents balance:

\[
I_{dsp}+I_{dsn}=0
\]

The switching threshold depends on transistor sizing, mobility, and threshold voltage.

### 5.2 Five Operating Regions

| Region | PMOS | NMOS |
|---|---|---|
| 1 | Linear | Cut-off |
| 2 | Linear | Saturation |
| 3 | Saturation | Saturation |
| 4 | Saturation | Linear |
| 5 | Cut-off | Linear |

### 5.3 Effect of PMOS Sizing

The theoretical VTC comparison gives the following approximate switching thresholds:

| Configuration | Switching threshold |
|---|---:|
| Equal sizing | 0.98 V |
| Wider PMOS | 1.2 V |

Increasing PMOS width strengthens the pull-up network and generally shifts the switching threshold towards a higher input voltage.

### Handwritten Notes – Page 3

The third page covers VTC curves, switching threshold comparison, the five operating regions, and the current balance equation.

<img width="894" height="1280" alt="page3" src="https://github.com/user-attachments/assets/9281b0de-fb8c-4bbb-ba9e-22a9344c0575" />

## 6. Switching Threshold Derivation and Delay Comparison

At the switching threshold, the PMOS and NMOS currents balance.

\[
I_{dsp}+I_{dsn}=0
\]

The switching threshold can be derived using velocity-saturation drain current equations.

For the theoretical hand calculation, the channel-length modulation term is neglected.

### 6.1 Transistor Sizing and Delay

The following comparison is taken from the handwritten theoretical analysis:

| PMOS sizing ratio | Rise delay | Fall delay | \(V_m\) |
|---|---:|---:|---:|
| 1× | 148 ps | 71 ps | 0.99 V |
| 2× | 80 ps | 76 ps | 1.20 V |
| 3× | 57 ps | 80 ps | 1.25 V |
| 4× | 45 ps | 84 ps | 1.35 V |
| 5× | 37 ps | 88 ps | 1.40 V |

Increasing PMOS width improves the pull-up response and reduces rise delay, while fall delay increases.

At approximately 2× sizing, rise and fall delays are relatively balanced.

### Handwritten Notes – Page 4

The fourth page covers switching threshold derivation, transistor sizing ratio, and the comparison of rise delay, fall delay, and switching threshold.

<img width="836" height="1280" alt="page4" src="https://github.com/user-attachments/assets/d2a23eb8-0209-4ecf-bae6-126df5db7114" />


## 7. Practical Experiment 1 – CMOS Inverter DC Analysis

### Objective

To design a CMOS inverter using SKY130 transistor models and perform DC sweep analysis to obtain its Voltage Transfer Characteristic.

### 7.1 Circuit Configuration

The practical SKY130 CMOS inverter uses the following parameters:

| Parameter | Value |
|---|---|
| PMOS width | 0.84 µm |
| PMOS length | 0.15 µm |
| NMOS width | 0.36 µm |
| NMOS length | 0.15 µm |
| Supply voltage | 1.8 V |
| Load capacitance | 50 fF |
| Process corner | TT |
| DC sweep range | 0 V to 1.8 V |
| Sweep step | 0.01 V |

The practical PMOS-to-NMOS width ratio is:

\[
\frac{W_p}{W_n}=\frac{0.84}{0.36}\approx2.33
\]

### 7.2 DC SPICE Netlist

The practical netlist uses the SKY130 technology model library and its typical-typical process corner.

The DC sweep command is:

```spice
.dc Vin 0 1.8 0.01
```

This sweeps the input voltage from 0 V to 1.8 V in increments of 0.01 V.

### Screenshot 1 – DC Netlist

<img width="1920" height="923" alt="01_cmos_inverter_dc_netlist png" src="https://github.com/user-attachments/assets/7328d243-d6f5-4c97-9ef7-37d12102f8f4" />

*Figure 1: SKY130 CMOS inverter DC netlist showing transistor dimensions, supply voltage, load capacitance, process corner, and DC sweep configuration.*

### 7.3 Running the DC Simulation

Navigate to the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

Check the available files:

```bash
ls
```

Run the DC netlist:

```bash
ngspice <dc_netlist_filename>
```

Inside Ngspice, execute the simulation if required:

```spice
run
```

Plot the Voltage Transfer Characteristic:

```spice
plot v(out) vs v(in)
```

### 7.4 DC Simulation Result – VTC

The DC simulation produces the input-output voltage relationship of the CMOS inverter.

**Observations:**

- At low input voltage, the output remains near 1.8 V.
- As input voltage increases, the output voltage decreases.
- At high input voltage, the output approaches 0 V.
- The switching threshold is approximately 0.87 V from the observed plot.

\[
V_m\approx0.87\,V
\]

This is close to half the supply voltage:

\[
V_{DD}/2=1.8/2=0.9\,V
\]

### Screenshot 2 – DC VTC Plot

<img width="1920" height="923" alt="02_cmos_inverter_vtc_plot png" src="https://github.com/user-attachments/assets/448fcbf8-b660-4b7a-a775-c4c18cd1ad77" />

*Figure 2: Ngspice DC simulation showing the CMOS inverter Voltage Transfer Characteristic.*

## 8. Practical Experiment 2 – CMOS Inverter Transient Analysis

### Objective

To perform transient simulation of the CMOS inverter and observe the input and output waveforms during switching.

Transient analysis helps evaluate the time-dependent response of the circuit, including output charging and discharging behavior.

### 8.1 Input Pulse Configuration

For transient analysis, the DC input source is replaced with a pulse source.

The input pulse used in the practical netlist is:

```spice
PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)
```

The pulse parameters are:

| Parameter | Value |
|---|---|
| Initial voltage | 0 V |
| Pulse voltage | 1.8 V |
| Delay time | 0 |
| Rise time | 0.1 ns |
| Fall time | 0.1 ns |
| Pulse width | 2 ns |
| Period | 4 ns |

The transient simulation command is:

```spice
.tran 1n 10n
```

This performs transient analysis over a total simulation duration of 10 ns.

### 8.2 Transient SPICE Netlist

The transient netlist uses the same SKY130 CMOS inverter configuration, with the DC input source replaced by a pulse source.

### Screenshot 3 – Transient Netlist

<img width="1920" height="923" alt="03_cmos_inverter_tran_netlist png" src="https://github.com/user-attachments/assets/26296e43-f65a-4851-8982-b634d804e7ca" />


*Figure 3: CMOS inverter transient netlist showing the pulse input source and transient analysis command.*

### 8.3 Running the Transient Simulation

Navigate to the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

Run the transient netlist:

```bash
ngspice <transient_netlist_filename>
```

Execute the simulation if required:

```spice
run
```

Plot the input and output waveforms:

```spice
plot v(in) v(out)
```

### 8.4 Transient Simulation Results

The transient waveform demonstrates the inverter switching behavior.

**Observations:**

- When the input changes from LOW to HIGH, the output transitions from HIGH to LOW.
- When the input changes from HIGH to LOW, the output transitions from LOW to HIGH.
- The output waveform is the logical inverse of the input waveform.
- The load capacitance influences the charging and discharging response.
- PMOS and NMOS sizing influences rise and fall characteristics.

### Screenshot 4 – Transient Waveform

<img width="1920" height="923" alt="04_cmos_inverter_tran_plot png" src="https://github.com/user-attachments/assets/5b239268-e2fa-4a8d-9fcc-0cbcd9e16bac" />


*Figure 4: Ngspice transient waveform showing the input pulse and inverted output response across the 50 fF load.*

## 9. Key Learnings

- Understood CMOS inverter structure and complementary transistor operation.
- Learned SPICE netlist preparation and node identification.
- Studied Voltage Transfer Characteristics.
- Analyzed switching threshold voltage.
- Studied the five operating regions of a CMOS inverter.
- Explored the influence of PMOS sizing on switching behavior.
- Understood the relationship between transistor sizing and rise/fall delays.
- Performed DC analysis using Ngspice.
- Performed transient analysis using a pulse input.
- Compared theoretical CMOS inverter behavior with practical SKY130 simulation results.

## 10. Conclusion

Day 3 connected CMOS inverter theory with practical transistor-level circuit simulation.

The theoretical analysis demonstrated how PMOS-to-NMOS sizing affects the switching threshold and rise/fall delays.

The practical SKY130 DC simulation provided the Voltage Transfer Characteristic of the inverter, while transient analysis demonstrated its time-domain switching response.

These exercises strengthened the understanding of CMOS inverter operation, transistor sizing, and circuit simulation using Ngspice.

---

**Course:** CMOS Circuit Design and SPICE Simulations using Sky130

**Day:** 03 – CMOS Switching Characteristics and Voltage Transfer Characteristics

**Technology:** SkyWater SKY130 PDK

**Simulator:** Ngspice
