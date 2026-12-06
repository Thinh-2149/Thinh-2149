# Ngô Quốc Thịnh

**Semiconductors & IC Design · CMOS Circuits · Digital RTL & FPGA**

I’m a Grade 12 student at Trần Phú High School in Ho Chi Minh City, Vietnam. I’m studying how transistor behavior shapes CMOS circuits and how digital designs are verified and implemented. My projects use SPICE for circuit characterization and SystemVerilog for digital design.

## CMOS inverter characterization

![DC transfer curve from 150 ngspice samples. The output stays near 1.8 V at low input voltage and crosses Vin = Vout near 0.90 V.](assets/cmos-inverter-vtc.svg)

This DC sweep uses a complementary Level-1 MOSFET model at **1.8 V and 27 °C**. The plotted data puts the switching point near **0.90 V**. I’m extending this work to compare rise and fall delays under different output loads.

[Netlist](https://github.com/Thinh-2149/semiconductor-labs/blob/main/labs/cmos-inverter/reference.cir) · [Recorded CSV](https://github.com/Thinh-2149/semiconductor-labs/blob/main/labs/cmos-inverter/spice-samples.csv) · [Reproduce the experiment](https://github.com/Thinh-2149/semiconductor-labs/tree/main/labs/cmos-inverter#spice-experiment)

## From RTL to implementation

### 4-Bit ALU Physical Design

The project connects a registered ALU to an interactive floorplan and routing illustration. The RTL experiment checks all **2,048 opcode and operand combinations**. The next milestone is to run the design through an ASIC implementation flow and publish its placement and timing reports.

[Project and experiment](https://github.com/Thinh-2149/semiconductor-labs/tree/main/labs/alu-physical-design) · [RTL reference](https://github.com/Thinh-2149/semiconductor-labs/blob/main/labs/alu-physical-design/reference.sv)

### SPI Sensor Telemetry Hub

A programmable timer samples a device over SPI. An eight-byte FIFO buffers samples for UART output. The testbench checks ordered delivery, FIFO overflow, and recovery. The next milestone is to bring up the design on an FPGA board, starting with a known UART pattern.

[Project](https://github.com/Thinh-2149/spi-sensor-telemetry-hub) · [SystemVerilog](https://github.com/Thinh-2149/spi-sensor-telemetry-hub/blob/main/rtl.sv) · [Testbench](https://github.com/Thinh-2149/spi-sensor-telemetry-hub/blob/main/test.sv)

## Explore the labs

[Semiconductor lab portal](https://thinh-2149.github.io/semiconductor-labs/) · [Circuit models and results](https://github.com/Thinh-2149/semiconductor-labs)

[Digital Design Labs](https://github.com/Thinh-2149/digital-design-labs) · [Arithmetic and DSP demos](https://thinh-2149.github.io/digital-design-labs/)

| Area | Selected work |
| --- | --- |
| **Devices and mixed-signal** | [Diode I–V Sweep](https://github.com/Thinh-2149/semiconductor-labs/tree/main/labs/diode-iv-sweep) and [MOSFET Curve Tracer](https://github.com/Thinh-2149/semiconductor-labs/tree/main/labs/mosfet-curve-tracer) for device behavior, and [SAR ADC Linearity](https://github.com/Thinh-2149/semiconductor-labs/tree/main/labs/sar-adc-linearity) for an idealized converter model and RTL reference experiment. |
| **Digital logic and verification** | [Three-Stage 4-Bit CPU](https://github.com/Thinh-2149/three-stage-4-bit-cpu) for forwarding and branch flush, and [Dual-Clock FIFO](https://github.com/Thinh-2149/dual-clock-fifo) for Gray-coded pointers and clock-domain crossing, and [Triggered Logic Analyzer](https://github.com/Thinh-2149/triggered-logic-analyzer) for pre-trigger capture and buffer wraparound. |

[All repositories](https://github.com/Thinh-2149?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/th%E1%BB%8Bnh-ng%C3%B4-qu%E1%BB%91c-017974445/) · [Facebook](https://www.facebook.com/thinh.ngo.quoc.2149/)
