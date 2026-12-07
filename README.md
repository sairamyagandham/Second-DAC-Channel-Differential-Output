# Task 23: Second DAC Channel – Differential Output

## 1. Project Overview

This task implements a second DAC channel in the VSDBabySoC design to generate a differential analog output.

The original design uses one DAC to convert a 10-bit digital value into an analog voltage. In this implementation, a complementary 10-bit digital value is generated and supplied to a second DAC. The two analog outputs are then subtracted to obtain the differential output.

**Main objective:** To understand the implementation, simulation, and verification of a differential DAC output using the VSDBabySoC design.

## 2. Design Architecture

The implementation consists of the following stages:

1. The RISC-V CPU provides a 10-bit digital value.
2. The complementary digital value is generated using `1023 - D`.
3. The original and complementary values are connected to two separate DAC channels.
4. The DACs generate two analog outputs, `OUT1` and `OUT2`.
5. The differential output is calculated as `OUT_DIFF = OUT1 - OUT2`.

### Block Diagram

<img width="752" height="867" alt="Blockdiagram" src="https://github.com/user-attachments/assets/17ad597d-f357-434a-8f75-97d9521d13b3" />

### Given Parameters

| Parameter | Value |
|---|---:|
| DAC resolution | 10 bits |
| Maximum digital code | 1023 |
| Reference high voltage | 3.3 V |
| Reference low voltage | 0 V |

### Digital Complement

The complementary digital input is:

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

Substituting:

\[
OUT_{DIFF}=
\frac{3.3D}{1023}
-
\frac{3.3(1023-D)}{1023}
\]

Therefore,

\[
\boxed{OUT_{DIFF}=3.3\left(\frac{2D}{1023}-1\right)}
\]

### Expected Values

The following table includes the theoretical full-scale limits and the digital values relevant to the observed simulation.

| Digital Input (D) | Complement (1023-D) | OUT1 (V) | OUT2 (V) | OUT_DIFF (V) |
|---:|---:|---:|---:|---:|
| 0 | 1023 | 0.000000 | 3.300000 | -3.300000 |
| 496 | 527 | 1.599413 | 1.700587 | -0.100000 |
| 511 | 512 | 1.647801 | 1.652199 | -0.003226 |
| 512 | 511 | 1.652199 | 1.647801 | +0.003226 |
| 528 | 495 | 1.702639 | 1.597361 | +0.106452 |
| 946 | 77 | 3.051613 | 0.248387 | +2.803226 |
| 1023 | 0 | 3.300000 | 0.000000 | +3.300000 |

**Simulation input range:** The processor register `r17` reaches a maximum value of 946 in the observed simulation. Therefore, the maximum expected differential output in the observed range is approximately +2.803226 V, rather than the theoretical +3.3 V.

The theoretical full-scale differential output range is -3.3 V to +3.3 V.

### Zero Crossing

The differential output becomes zero when:

\[
OUT1=OUT2
\]

\[
3.3\left(\frac{2D}{1023}-1\right)=0
\]

\[
2D=1023
\]

\[
D=511.5
\]

Since the DAC accepts integer digital codes, an exact zero output is not obtained at an integer digital input.

In the simulation, the digital input changes directly from 496 to 528. Therefore, the differential output changes from approximately -0.100000 V to +0.106452 V, crossing zero between these values.

### Handwritten Calculations and Design

The handwritten calculations and design derivation are shown below.

<img width="849" height="1280" alt="calculations page 1" src="https://github.com/user-attachments/assets/199dc3fe-64ba-4216-b6c5-c8873538fa91" />


<img width="864" height="1280" alt="calculations page 2" src="https://github.com/user-attachments/assets/7dc29ff0-e089-4cb8-8295-44815b715465" />


<img width="866" height="1280" alt="calculations page 3" src="https://github.com/user-attachments/assets/24840fa8-6a47-48b2-8ca2-534f52292800" />


<img width="787" height="412" alt="calculations page 4" src="https://github.com/user-attachments/assets/a3334cfa-ee78-40ae-8328-5b9482c785b2" />



## 4. RTL Implementation

The following source files were modified:

| File | Description |
|---|---|
| `src/module/rvmyth.tlv` | Generates the original and complementary 10-bit digital outputs |
| `src/module/vsdbabysoc.v` | Integrates the two DAC channels and calculates the differential output |
| `src/module/testbench.v` | Updates the testbench for simulation and waveform verification |

### Important RTL Changes

The complementary digital output is generated using:

```verilog
*OUT_INV = 10'd1023 - *OUT;
```

The original and complementary digital outputs are connected to two DAC instances.

The differential output is calculated using:

```verilog
assign OUT_DIFF = OUT1 - OUT2;
```

The DAC reference voltage declarations `VREFH` and `VREFL` were changed to `real` in the top-level design to represent the analog reference voltages correctly in simulation.

## 5. Simulation Procedure

The pre-synthesis simulation was performed using Icarus Verilog and GTKWave.

### Commands Used

Run the following commands from the VSDBabySoC project directory.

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

The original design was simulated to observe the baseline DAC output before introducing the second DAC channel.

![Baseline DAC Waveform](screenshots/baseline_waveform.png)

### 6.2 Differential DAC Simulation

The modified design was simulated with two DAC channels. The waveform displays:

- `RV_TO_DAC[9:0]` – Original digital input.
- `RV_TO_DAC_INV[9:0]` – Complementary digital input.
- `OUT1` – First DAC analog output.
- `OUT2` – Second DAC analog output.
- `OUT_DIFF` – Differential analog output.
- `CLK`, `REF`, and `reset` – Control and reference signals.

![Differential DAC Waveform](screenshots/task23_differential_dac_waveform.png)

### 6.3 Zero-Crossing Measurement

The zero-crossing transition was examined in GTKWave using two markers.

The digital input changes from:

\[
496\rightarrow528
\]

The corresponding differential output changes from:

\[
-0.100000V\rightarrow+0.106452V
\]

This confirms that the differential output crosses zero between the two digital input values.

<img width="1920" height="923" alt="zero_crossing_measurement" src="https://github.com/user-attachments/assets/558ef031-eeed-4051-9e42-05bdace0dbff" />

**Measured zero-crossing transition time:** [Enter the absolute transition timestamp from GTKWave] ns.

## 7. Prediction Versus Simulation

The predicted values are compared with the observed simulation results.

| Parameter | Predicted Value | Simulation Observation |
|---|---:|---:|
| Minimum differential output | -3.300000 V | Approximately -3.300000 V |
| Maximum differential output | +2.803226 V | Approximately +2.803226 V |
| Digital input before crossing | 496 | 496 |
| Digital input after crossing | 528 | 528 |
| OUT_DIFF at D = 496 | -0.100000 V | -0.100000 V |
| OUT_DIFF at D = 528 | +0.106452 V | +0.106451 V |
| Zero-crossing transition time | Obtained from waveform | [Enter measured timestamp] ns |

The simulation results agree with the predicted differential output values. The output changes polarity when the digital input transitions from 496 to 528.

The observed maximum digital input is 946, which corresponds to an expected maximum differential output of approximately +2.803226 V.

## 8. Design Understanding and Answers

### Q1. Is subtraction better digitally in the core or after the DACs?

Subtraction can be performed either digitally inside the processor core or in the analog domain after the DACs. In this design, subtraction is performed after the DACs because a differential analog output is required.

- The first DAC generates `OUT1` from the original digital input.
- The second DAC generates `OUT2` from the complementary digital input.
- The differential output is obtained by subtracting the two analog outputs.

\[
OUT_{DIFF}=OUT1-OUT2
\]

**Advantages of analog subtraction:**

1. It helps cancel common-mode noise.
2. It provides approximately twice the voltage swing compared with a single-ended output.
3. It directly generates the required differential analog output.

If subtraction were performed digitally, calculating \(2D-1023\) would require a signed 11-bit result and a bipolar DAC to represent the complete positive and negative output range.

### Q2. What does differential output provide in a real chip?

- Reduces common-mode noise.
- Improves noise immunity.
- Provides better signal integrity.
- Supports reliable high-speed communication.

### Q3. What changed in the TL-Verilog and Verilog design?

- Added a new 10-bit complementary output.
- Generated the complementary value using `1023-D`.
- Connected both digital outputs to two DAC instances.
- Subtracted the analog outputs to obtain `OUT_DIFF`.
- Changed the DAC reference voltage declarations to `real`.

### Handwritten Answers

The handwritten answers to the assigned design questions are shown below.

<img width="875" height="1280" alt="step 4 answers" src="https://github.com/user-attachments/assets/7b3fc2ff-3850-41d5-8521-ef985a6b1813" />


## 9. Think Further

<img width="895" height="1280" alt="Think further answers" src="https://github.com/user-attachments/assets/a7a065ce-85dc-40ae-9b4b-65dd30487bd0" />

## 10. Conclusion

The second DAC channel was successfully integrated into the VSDBabySoC design. The complementary digital input was generated using `1023-D`, and two DAC channels produced the corresponding analog outputs.

The differential output was calculated as `OUT1 - OUT2` and verified using GTKWave. The simulation showed a polarity transition from approximately -0.100000 V at digital input 496 to +0.106452 V at digital input 528.

The observed maximum digital input was 946, corresponding to an expected maximum differential output of approximately +2.803226 V. The simulation results demonstrate the expected differential DAC behavior and verify the implementation of the second DAC channel.

## 11. Repository Structure

```text
Second-DAC-Channel-Differential-Output/
│
├── src/
|       ├── rvmyth.tlv
│       ├── vsdbabysoc.v
│       └── testbench.v
│
├── screenshots/
│   ├── baseline_waveform.png
│   ├── task23_differential_dac_waveform.png
│   └── zero_crossing_measurement.png
│
├── calculations/
│   └── Task_23_Hand_Calculations.pdf
│
└── README.md
```
