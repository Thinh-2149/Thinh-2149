# Ngô Quốc Thịnh

**Digital IC Design · RTL Verification · Semiconductor Fundamentals**

I’m a Grade 12 student at Trần Phú High School in Ho Chi Minh City, Vietnam. I design small digital circuits in SystemVerilog, write self-checking testbenches, and use waveforms to debug them. My current goal is to bring a sensor telemetry design from RTL simulation to an FPGA board.

[LinkedIn](https://www.linkedin.com/in/th%E1%BB%8Bnh-ng%C3%B4-qu%E1%BB%91c-017974445/) · [Facebook](https://www.facebook.com/thinh.ngo.quoc.2149/)

## Featured projects

### SPI Sensor Telemetry Hub

A programmable timer samples an SPI device. An eight-byte FIFO buffers the data for a UART transmitter. The testbench checks byte ordering, queue overflow, and clearing the overflow flag. **Current evidence:** RTL simulation and synthesis workflow. **Next milestone:** FPGA bring-up.

```mermaid
flowchart TD
    T["Programmable sample timer"] --> S["SPI Mode 0 capture"]
    S --> Q["8-byte FIFO"]
    Q --> U["UART 8N1"]
    Q -->|"Queue full on arrival"| O["Sticky overflow flag"]
```

[Source](https://github.com/Thinh-2149/spi-sensor-telemetry-hub/blob/main/rtl.sv) · [Testbench](https://github.com/Thinh-2149/spi-sensor-telemetry-hub/blob/main/test.sv) · [Project and results](https://github.com/Thinh-2149/spi-sensor-telemetry-hub)

### Three-Stage 4-Bit CPU

A small CPU with fetch, decode/execute, and writeback stages. Forwarding lets a dependent instruction use the latest accumulator value. A taken branch discards the fetched wrong-path instruction.

| Testbench scenario | Expected behavior |
| --- | --- |
| Dependent arithmetic | The next instruction reads the forwarded accumulator. |
| Taken branch | A wrong-path instruction never retires. |
| Countdown loop | The conditional branch exercises both outcomes. |

[Source](https://github.com/Thinh-2149/three-stage-4-bit-cpu/blob/main/rtl.sv) · [Testbench](https://github.com/Thinh-2149/three-stage-4-bit-cpu/blob/main/test.sv) · [Project and results](https://github.com/Thinh-2149/three-stage-4-bit-cpu)

### Triggered Logic Analyzer

A circular buffer captures four digital channels around a selected edge. It outputs a 16-sample window in chronological order. Tests exercise buffer wraparound and a trigger on the wrong channel.

| Capture window | Before the edge | Trigger edge | After the edge |
| --- | ---: | ---: | ---: |
| Output indexes | 0–7 | 8 | 9–15 |
| Samples | 8 | 1 | 7 |

[Source](https://github.com/Thinh-2149/triggered-logic-analyzer/blob/main/rtl.sv) · [Verification workflow](https://github.com/Thinh-2149/triggered-logic-analyzer/actions/workflows/verify.yml) · [Project and results](https://github.com/Thinh-2149/triggered-logic-analyzer)

## Lab collections

| Area | Start here |
| --- | --- |
| Digital design | [4-Bit ALU](https://github.com/Thinh-2149/4-bit-alu) for carry and signed overflow, [Dual-Clock FIFO](https://github.com/Thinh-2149/dual-clock-fifo) for Gray-coded pointers and clock-domain crossing, and [Scan Chain Register Bank](https://github.com/Thinh-2149/scan-chain-registers) for serial scan. |
| Semiconductor fundamentals | [CMOS Inverter](https://github.com/Thinh-2149/cmos-inverter) for an ngspice transfer curve, [SAR ADC Controller](https://github.com/Thinh-2149/sar-adc-controller) for digital conversion control, and [4-Bit ALU Physical Design](https://github.com/Thinh-2149/alu-physical-design) for an illustrated placement and routing exercise. |

[Browse the full repository list](https://github.com/Thinh-2149?tab=repositories)
