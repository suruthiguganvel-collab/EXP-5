# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Suruthi G S| **Reg. No.:** |26019481|
|---|---|---|---|
| **Date:** |25/11/2026| **Batch / Section:** |260DJ082 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1396" height="794" alt="WhatsApp Image 2026-12-06 at 3 13 10 PM" src="https://github.com/user-attachments/assets/58e47523-8753-45c5-b3bf-de842e0e4f33" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1392" height="794" alt="WhatsApp Image 2026-12-06 at 3 14 08 PM" src="https://github.com/user-attachments/assets/42f729df-881f-4031-8695-b17c199e2e3c" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1100" height="495" alt="Screenshot 2026-12-06 143858" src="https://github.com/user-attachments/assets/d2af6751-0dd5-45bc-a16e-66dba0a71a4c" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1121" height="477" alt="Screenshot 2026-12-06 144120" src="https://github.com/user-attachments/assets/c808fb6e-783c-4ea7-9060-4ce4de1bcbb2" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 2.2kΩ,constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |12V|6.24V|
| 2 |13V|6.25V|
| 3 |14V|6.25V| 
| 4 |15V|6.26V| 
| 5 |16V|6.27V| 
| 6 |17V|6.27V|


### B. Load regulation (Vin = 18V, constan)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100Ω|6.22V| 
| 3 |200Ω|6.25V| 
| 2 |300Ω|6.26V|
| 4 |400Ω|6.27V|
| 5 |500Ω|6.27V|
| 6 |600Ω|6.28V|

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1312" height="916" alt="WhatsApp Image 2026-12-06 at 3 26 41 PM" src="https://github.com/user-attachments/assets/5009ec30-64a6-40a1-8889-0e1726b957fa" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1416" height="904" alt="WhatsApp Image 2026-12-06 at 3 27 03 PM" src="https://github.com/user-attachments/assets/647665f1-2da2-4243-b5f9-034b3a4d2bf8" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
