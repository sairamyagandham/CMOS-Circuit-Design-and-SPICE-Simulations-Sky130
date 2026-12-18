# Day 2 – Velocity Saturation and CMOS Voltage Transfer Characteristics

## 1. Overview

Day 2 of **CMOS Circuit Design and SPICE Simulations using Sky130** focuses on understanding the velocity saturation effect in MOSFETs and analyzing CMOS Voltage Transfer Characteristics (VTC).

The sessions explore the behavior of long-channel and short-channel MOSFET devices, the relationship between carrier velocity and electric field, and the impact of velocity saturation on drain current.

The practical exercises involve SPICE simulations using SKY130 NMOS device models to study drain current characteristics and understand how transistor behavior changes with applied voltages.

The session also introduces CMOS inverter operation through NMOS and PMOS characteristics and their corresponding load curves.

## 2. Learning Objectives

- Understand carrier velocity and electric field relationships.
- Study the velocity saturation effect in MOSFETs.
- Differentiate between long-channel and short-channel devices.
- Understand the impact of velocity saturation on drain current.
- Explore the relationship between saturation voltage and carrier velocity.
- Perform SPICE simulations of NMOS drain current characteristics.
- Analyze Id–Vds and Id–Vgs curves.
- Understand CMOS inverter operation.
- Study NMOS and PMOS load characteristics.
- Understand the derivation of CMOS Voltage Transfer Characteristics.

## 3. Velocity Saturation Effect

### 3.1 Carrier Velocity and Electric Field

The drift velocity of carriers in a MOSFET depends on the applied electric field.

At lower electric field strengths, carrier velocity increases approximately linearly with the electric field.

At higher electric field strengths, carrier scattering increases and the carrier velocity approaches a maximum value known as saturation velocity.

The relationship can be represented as:

\[
v_n=\frac{\mu_n E}{1+E/E_c}
\]

Where:

- \(v_n\) – Electron drift velocity.
- \(\mu_n\) – Electron mobility.
- \(E\) – Electric field.
- \(E_c\) – Critical electric field.

At high electric field:

\[
v_n \approx v_{sat}
\]

The saturation velocity is:

\[
v_{sat}=\mu_n E_c
\]

### Velocity Saturation Characteristics

The velocity-versus-electric-field characteristics help explain why carrier velocity does not continue increasing linearly at high electric fields.

<img width="880" height="1280" alt="page1" src="https://github.com/user-attachments/assets/a4ee0ca9-2094-435d-a227-2ac101525028" />


*Handwritten reference: Velocity saturation curves and comparison of long-channel and short-channel device characteristics.*

## 4. Long-Channel and Short-Channel MOSFETs

The behavior of a MOSFET changes depending on its channel length.

### 4.1 Long-Channel MOSFET

In a long-channel device, carrier velocity generally follows the low-field mobility relationship over a wider range of operating conditions.

The conventional square-law MOSFET model is commonly used to describe its drain current.

### 4.2 Short-Channel MOSFET

In a short-channel device, the electric field becomes stronger because of the reduced channel length.

Carrier velocity reaches saturation at a lower drain voltage than predicted by the conventional long-channel model.

This causes the transistor to enter velocity-saturation behavior earlier.

### Comparison

| Parameter | Long-channel MOSFET | Short-channel MOSFET |
|---|---|---|
| Channel length | Larger | Smaller |
| Electric field | Relatively lower | Relatively higher |
| Carrier velocity | Mobility-controlled over a wider range | Velocity saturation occurs earlier |
| Drain current model | Conventional square-law approximation | Velocity-saturation model required |
| Saturation behavior | Mainly pinch-off | Can be influenced by velocity saturation |

<img width="914" height="1280" alt="page2" src="https://github.com/user-attachments/assets/e4dd0f4b-bbf1-4624-8559-98392c1a7333" />


*Handwritten reference: Velocity saturation model, critical electric field, and long-channel versus short-channel operating behavior.*

## 5. Drain Current Analysis with Velocity Saturation

The drain current of a MOSFET depends on the gate overdrive voltage, channel dimensions, carrier mobility, and operating conditions.

For a long-channel NMOS operating in saturation, the ideal drain current is:

\[
I_d=\frac{1}{2}\mu_n C_{ox}\frac{W}{L}
(V_{gs}-V_t)^2
\]

For short-channel devices, velocity saturation changes the relationship between gate overdrive and drain current.

The conventional square-law model becomes less accurate when the carrier velocity approaches saturation.

### Saturation Voltage

The saturation voltage is influenced by the electric field required for carrier velocity saturation.

The critical electric field is related to saturation velocity and carrier mobility:

\[
E_c=\frac{v_{sat}}{\mu_n}
\]

### Simulation-Based Comparison

The practical session examined two devices with the following dimensions recorded in the handwritten notes:

| Device | Width (W) | Length (L) | W/L |
|---|---:|---:|---:|
| Device 1 | 1.8 µm | 1.2 µm | 1.5 |
| Device 2 | 0.375 µm | 0.25 µm | 1.5 |

The notes record peak drain-current values of approximately 410 µA and 210 µA, respectively, under the corresponding simulation conditions.

These values are session observations and should be interpreted with their respective bias conditions.

<img width="854" height="1279" alt="page3" src="https://github.com/user-attachments/assets/c2b41c64-cf80-4748-bf98-175a7534798f" />


*Handwritten reference: Drain current equations, saturation voltage, and comparison of device characteristics.*

## 6. Practical Experiment 1 – NMOS Id vs Vds Simulation

### Objective

To simulate the drain current versus drain-to-source voltage characteristics of an NMOS transistor using the SKY130 device model and observe the effect of applied gate voltage.

### Simulation Parameters

The device dimensions and voltage sweep values should be taken from the actual SPICE testbench.

The simulation studies the variation of drain current as drain voltage changes under different gate bias conditions.

### SPICE Simulation Command

Open the terminal and navigate to the folder containing the simulation netlist.

```bash
cd DAY2/SPICE_Simulations
```

Run the DC simulation:

```bash
ngspice day2_nfet_idvds.spice
```

If the netlist contains a `.control` block with simulation and plotting commands, Ngspice will execute those commands when the file is loaded.

For an interactive netlist without an automatic control block, use the following commands inside Ngspice:

```spice
run
```

Then plot the appropriate drain-current vector against the drain-voltage sweep vector defined in your netlist.

### Netlist

<img width="1920" height="923" alt="day2_nfet_idvds_netlist png" src="https://github.com/user-attachments/assets/b7b474a1-6dee-4e88-855e-86068bba1760" />


*SPICE netlist used for NMOS drain current versus drain-to-source voltage analysis.*

### Simulation Waveform

<img width="1920" height="923" alt="day2_nfet_idvds_waveform png" src="https://github.com/user-attachments/assets/1c579e6d-b117-441c-974d-2e21b8f22e47" />

*Ngspice simulation output showing the drain-current characteristics against drain voltage.*

### Observations

- Drain current increases with increasing gate voltage.
- Different gate bias conditions produce different drain-current curves.
- The drain-current characteristics differ between long-channel and short-channel devices.
- Velocity saturation affects the saturation behavior of short-channel MOSFETs.

## 7. Practical Experiment 2 – NMOS Id vs Vgs Simulation

### Objective

To analyze the variation of NMOS drain current with gate-to-source voltage using SPICE simulation.

The simulation helps understand how gate voltage controls channel formation and drain current.

### SPICE Simulation Command

From the simulation directory, execute:

```bash
ngspice day2_nfet_idvgs.spice
```

If the netlist does not contain an automatic `.control` block, execute:

```spice
run
```

Generate the plot using the actual current and voltage vectors defined in the testbench.

### Netlist

<img width="1920" height="923" alt="day2_nfet_idvgs_netlist png" src="https://github.com/user-attachments/assets/e2ef8213-ee6e-4e59-b5a6-616b19fc0a97" />


*SPICE netlist used for NMOS drain current versus gate-to-source voltage analysis.*

### Simulation Waveform

<img width="1920" height="923" alt="day2_nfet_idvgs_waveform png" src="https://github.com/user-attachments/assets/c6f4e10c-84c2-46eb-bca5-ba21534dc8e9" />


*Ngspice simulation output showing the relationship between gate voltage and drain current.*

### Observations

- Drain current is controlled by gate-to-source voltage.
- Below threshold voltage, the transistor operates in the subthreshold region.
- As gate voltage increases, channel formation and drain current increase.
- Short-channel device characteristics are influenced by velocity saturation.

## 8. CMOS Voltage Transfer Characteristics (VTC)

A CMOS inverter consists of one PMOS transistor and one NMOS transistor connected in a complementary configuration.

The gates of both transistors are connected to the input, while their drains are connected together to form the output.

The PMOS source is connected to \(V_{DD}\), and the NMOS source is connected to ground.

### 8.1 CMOS Inverter Operation

The inverter operates according to the input voltage.

**Case 1: Input LOW**

When the input voltage is LOW:

- PMOS transistor turns ON.
- NMOS transistor turns OFF.
- Output voltage approaches \(V_{DD}\).

**Case 2: Input HIGH**

When the input voltage is HIGH:

- PMOS transistor turns OFF.
- NMOS transistor turns ON.
- Output voltage approaches ground.

<img width="1600" height="1134" alt="page7" src="https://github.com/user-attachments/assets/19ccbca0-2b0d-4f99-9d59-81a1167a8170" />

*Handwritten reference: CMOS inverter circuit, PMOS and NMOS switching behavior, and output response.*

### 8.2 NMOS and PMOS Characteristics

The current-voltage characteristics of NMOS and PMOS transistors are used to understand the operating points of the CMOS inverter.

The NMOS and PMOS load curves are considered together to determine their intersection points.

These operating points help explain the relationship between input voltage and output voltage.

### 8.3 Voltage Transfer Characteristic

The Voltage Transfer Characteristic (VTC) represents the relationship between the input voltage and output voltage of a CMOS inverter.

\[
V_{out}=f(V_{in})
\]

The VTC curve shows the inversion behavior of the CMOS circuit.

As input voltage increases from LOW to HIGH, output voltage changes from HIGH to LOW.

![CMOS voltage transfer characteristic](Notes/day2_notes_vtc.png)

*Handwritten reference: NMOS and PMOS load curves, their intersection points, and CMOS inverter voltage transfer characteristics.*

## 9. Key Learnings

- Understood the relationship between carrier velocity and electric field.
- Studied velocity saturation in short-channel MOSFETs.
- Differentiated long-channel and short-channel transistor behavior.
- Analyzed the impact of velocity saturation on drain current.
- Performed NMOS Id–Vds simulation using Ngspice.
- Performed NMOS Id–Vgs simulation using Ngspice.
- Studied the complementary operation of NMOS and PMOS transistors.
- Understood CMOS inverter switching behavior.
- Explored the derivation and interpretation of Voltage Transfer Characteristics.

## 10. Conclusion

Day 2 connected MOSFET device physics with practical SPICE simulation and CMOS inverter analysis.

The study of velocity saturation demonstrated how short-channel devices differ from conventional long-channel MOSFETs.

The NMOS Id–Vds and Id–Vgs simulations provided practical insight into transistor current characteristics under different bias conditions.

The CMOS inverter study introduced the complementary operation of NMOS and PMOS devices and established the foundation for understanding Voltage Transfer Characteristics.

These concepts are important for further CMOS circuit design and transistor-level analysis.

---

**Course:** CMOS Circuit Design and SPICE Simulations using Sky130

**Day:** 02 – Velocity Saturation and CMOS Voltage Transfer Characteristics

**Technology:** SkyWater SKY130 PDK

**Simulator:** Ngspice
