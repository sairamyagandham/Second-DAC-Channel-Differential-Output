# Task 23: Second DAC Channel – Differential Output

## 1. Project Overview

This task implements a second DAC channel in the BabySoC design to generate a differential analog output.

The original design uses one DAC to convert a 10-bit digital value into an analog voltage. In this implementation, a complementary 10-bit digital value is generated and supplied to a second DAC. The two analog outputs are then subtracted to obtain the differential output.

**Main objective:** To understand the implementation, simulation, and verification of a differential DAC output using the BabySoC design.

## 2. Design Architecture

The implementation consists of the following stages:

1. The RISC-V CPU provides a 10-bit digital value.
2. The complementary digital value is generated using `1023 - D`.
3. The original and complementary values are connected to two separate DAC channels.
4. The DACs generate two analog outputs, `OUT1` and `OUT2`.
5. The differential output is calculated as `OUT_DIFF = OUT1 - OUT2`.

### Block Diagram

<img width="430" height="267" alt="image" src="https://github.com/user-attachments/assets/29c9bb21-68db-4442-8eab-a86e3df618da" />

## 3. Mathematical Calculations

### Given Parameters

| Parameter | Value |
|---|---:|
| DAC resolution | 10 bits |
| Maximum digital code | 1023 |
| Reference high voltage | 3.3 V |
| Reference low voltage | 0 V |

### Digital Complement

\[
D_{INV}=1023-D
\]

### DAC Output Equations

\[
OUT1=VREFL+\frac{D}{1023}(VREFH-VREFL)
\]

\[
OUT2=VREFL+\frac{1023-D}{1023}(VREFH-VREFL)
\]

For the given reference voltages:

\[
OUT1=\frac{3.3D}{1023}
\]

\[
OUT2=\frac{3.3(1023-D)}{1023}
\]

### Differential Output

\[
OUT_{DIFF}=OUT1-OUT2
\]

\[
\boxed{OUT_{DIFF}=3.3\left(\frac{2D}{1023}-1\right)}
\]

### Expected Values

| Digital Input (D) | OUT1 (V) | OUT2 (V) | OUT_DIFF (V) |
|---:|---:|---:|---:|
| 0 | 0.000000 | 3.300000 | -3.300000 |
| 511 | 1.648387 | 1.651613 | -0.003226 |
| 512 | 1.651613 | 1.648387 | +0.003226 |
| 1023 | 3.300000 | 0.000000 | +3.300000 |

### Zero Crossing

The differential output becomes zero when:

\[
OUT1=OUT2
\]

\[
D=511.5
\]

Since the DAC accepts integer digital codes, the zero crossing occurs between codes **511 and 512**.

Handwritten Calculations and Design:

<img width="1100" height="1600" alt="image" src="https://github.com/user-attachments/assets/a2bd7ca5-9553-42ee-b621-98fbe55a7973" />

<img width="866" height="1280" alt="image" src="https://github.com/user-attachments/assets/6d215dec-9e8f-4a8b-b029-1f3d12f7fa51" />

<img width="857" height="1280" alt="image" src="https://github.com/user-attachments/assets/844a7490-ffae-4fe8-890a-62f47686af51" />


## 4. RTL Implementation

The following source files are included:

| File | Description |
|---|---|
| `src/rvmyth.tlv` | Generates the original and complementary 10-bit digital outputs |
| `src/vsdbabysoc.v` | Integrates the two DAC channels and calculates the differential output |
| `src/testbench.v` | Testbench for simulation and waveform verification |

### Important RTL Changes

The complementary digital output is generated using:

```verilog
*OUT_INV = 10'd1023 - *OUT;
```

The two DAC instances receive the original and complementary digital values.

The differential output is calculated using:

```verilog
assign OUT_DIFF = OUT1 - OUT2;
```

## 5. Simulation Procedure

The pre-synthesis simulation was performed using Icarus Verilog and GTKWave.

### Commands Used

Run the following commands from the BabySoC project directory:

**Step 1: Run pre-synthesis simulation**

```bash
make pre_synth_sim
```

**Step 2: Open the generated waveform**

```bash
gtkwave output/pre_synth_sim/pre_synth_sim.vcd
```

**Step 3: Clean previous simulation outputs before a fresh run (optional)**

```bash
rm -f output/pre_synth_sim/pre_synth_sim.vcd output/pre_synth_sim/pre_synth_sim.out
```

Then execute `make pre_synth_sim` again.

## 6. Simulation Results

### 6.1 Baseline DAC Simulation

The original DAC waveform was observed to understand the relationship between the digital input and analog output.

<img width="1920" height="923" alt="baseline_waveform" src="https://github.com/user-attachments/assets/90f38c84-6603-4542-adb1-d2753ca3f56e" />



### 6.2 Differential DAC Simulation

The modified design was simulated with two DAC channels. The waveform displays:

- `RV_TO_DAC[9:0]` – Original digital input.
- `RV_TO_DAC_INV[9:0]` – Complementary digital input.
- `OUT1` – First DAC analog output.
- `OUT2` – Second DAC analog output.
- `OUT_DIFF` – Differential analog output.
- `CLK`, `REF`, and `reset` – Control and reference signals.

<img width="1920" height="923" alt="task23_differential_dac_waveform" src="https://github.com/user-attachments/assets/292d3892-a17a-461a-9e73-1ca7bb8aeca7" />


### 6.3 Verification

The simulation waveform was inspected to verify that:

1. The two digital inputs are complementary.
2. The sum of the original and complementary digital codes is 1023.
3. The two DAC channels generate corresponding analog outputs.
4. The differential output is obtained by subtracting `OUT2` from `OUT1`.

## 7. Design Understanding

### Why use two DAC channels?

Two DAC channels generate complementary analog outputs. Subtracting these outputs provides a differential signal. This is different from performing digital subtraction before a single DAC, which produces only one analog output.

### Advantages of Differential Output

- Improved noise immunity when used with a suitable differential receiver.
- Common-mode noise rejection.
- A larger differential voltage swing compared with either individual output.

### Changes Made to the Original Design

- Added a second 10-bit DAC channel.
- Generated the complementary digital value.
- Connected the two digital values to separate DAC instances.
- Added the differential output calculation.
- Updated the testbench to observe the additional signals.

### Handwritten Answers

The handwritten answers to the three design questions are provided below.

<img width="876" height="1280" alt="image" src="https://github.com/user-attachments/assets/ad882625-2da8-43dd-8cff-371881937c88" />

## 8. Conclusion

The second DAC channel was successfully integrated into the BabySoC design. The complementary digital input was generated using `1023 - D`, and two DAC channels produced the corresponding analog outputs. The differential output was calculated as `OUT1 - OUT2` and inspected using GTKWave. This task provided practical understanding of multi-channel DAC integration and differential signal generation.

---

## Repository Structure

```text
Second-DAC-Channel-Differential-Output/
│
├── src/
│   ├── rvmyth.tlv
│   ├── vsdbabysoc.v
│   └── testbench.v
│
├── screenshots/
│   ├── baseline_waveform.webp
│   └── task23_differential_dac_waveform.webp
│
├── calculations/
│   └── Task_23_Hand_Calculations.pdf
│
└── README.md
```
