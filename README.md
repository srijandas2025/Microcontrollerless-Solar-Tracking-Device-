# Microcontrollerless Automatic Solar Tracker (TDA2822 + LDR)

A low-cost, single-axis automatic solar tracking system built using pure analog electronics—no Arduino, no microcontroller, and no coding required. It uses a **TDA2822** dual low-voltage power amplifier IC, two **10kΩ resistors**, and two **LDRs** powered by a single **3.7V Li-ion battery** to automatically rotate a solar panel toward the brightest light source.

![Prototype Photo](./picture%20of%20the%20device.png)

---

## Circuit Diagram

![Circuit Diagram](./Automatic_Solar_Tracker_TDA2822_Circuit_Diagram.png)

---

## How the Circuit Works & Controls the Motor

The circuit works on the principle of a **Wheatstone bridge** paired with the **TDA2822** acting as a dual differential comparator and bidirectional H-bridge motor driver:

### 1. Creating the Reference & Sensor Voltages
* **Fixed Reference Voltage ($V_{ref}$):** Two equal **10kΩ resistors** form a voltage divider across the 3.7V supply, producing a constant midpoint voltage of $\frac{V_{CC}}{2} \approx 1.85\text{V}$. This reference is fed to **Pin 7 (`IN+/1`)** and **Pin 5 (`IN-/2`)**.
* **Light Sensor Voltage ($V_{sense}$):** **LDR2** (connected to `VCC`) and **LDR1** (connected to `GND`) form a second voltage divider. The midpoint voltage between them changes depending on which LDR receives more light. This signal is fed to **Pin 8 (`IN-/1`)** and **Pin 6 (`IN+/2`)**.

### 2. Bidirectional Motor Control
Because the two internal amplifiers of the TDA2822 are cross-wired to $V_{ref}$ and $V_{sense}$, they automatically drive the motor in either direction without needing a separate motor driver IC:

| Light Condition | Resistance Change | Sensor Voltage ($V_{sense}$) | `OUT/1` (Pin 1) | `OUT/2` (Pin 3) | Motor Action |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Equal light on both LDRs** | $R_{\text{LDR1}} \approx R_{\text{LDR2}}$ | $V_{sense} \approx V_{ref}$ | Balanced | Balanced | **Stops** (Panel faces light) |
| **More light on LDR2** | $R_{\text{LDR2}}$ decreases | $V_{sense} > V_{ref}$ | **LOW** | **HIGH** | **Rotates Direction A** |
| **More light on LDR1** | $R_{\text{LDR1}}$ decreases | $V_{sense} < V_{ref}$ | **HIGH** | **LOW** | **Rotates Direction B** |

As the motor turns the solar panel, the two LDRs mounted on opposite edges move until both receive equal light again. Once balanced, the potential difference between `OUT/1` and `OUT/2` drops to zero, and the motor stops automatically.

---

## Pinout & Connections (TDA2822)

| Pin | Name | Connection |
| :---: | :--- | :--- |
| **1** | `OUT/1` | DC Motor Terminal 1 |
| **2** | `VCC` | +3.7V Battery Positive |
| **3** | `OUT/2` | DC Motor Terminal 2 |
| **4** | `GND` | Battery Negative (Ground) |
| **5** | `IN-/2` | Midpoint of the two 10kΩ resistors ($V_{ref}$) |
| **6** | `IN+/2` | Midpoint of LDR1 & LDR2 ($V_{sense}$) |
| **7** | `IN+/1` | Midpoint of the two 10kΩ resistors ($V_{ref}$) |
| **8** | `IN-/1` | Midpoint of LDR1 & LDR2 ($V_{sense}$) |

---

## Components Required

* **1×** TDA2822 / TDA2822M (8-pin DIP IC)
* **2×** LDR (Light Dependent Resistors, matched pair)
* **2×** 10kΩ Resistors
* **1×** Low-RPM DC Geared Motor (3V–6V)
* **1×** 3.7V Li-ion Battery
* **1×** Mini Solar Panel
* **1×** ON/OFF Rocker Switch *(optional)*
* Connecting wires & base mount

---

## Demo Video

> *(Upload your video to the repo or drag-and-drop it directly into the GitHub README editor to embed it here)*

---

## Setup Tip

If the solar panel turns **away** from the light source instead of towards it, simply **swap the two motor wires** connected to Pin 1 (`OUT/1`) and Pin 3 (`OUT/2`).

## License

This project is open-source under the [MIT License](LICENSE).
```[cite: 1, 2]

*(Tip: When you upload `picture of the device.png` to GitHub, renaming it to `prototype.png` without spaces makes the image link cleaner—just update the filename in the README to match.)*
