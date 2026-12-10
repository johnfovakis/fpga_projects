# Generic n-Bit Register (`regnbit`) - FPGA Lab 1

A parameterized synchronous n-bit register written in VHDL for the Terasic DE10-Lite (Intel MAX 10), created for the *Digital Systems Design on FPGAs* course.

## Overview

The `regnbit` entity defaults to `n = 8` bits and supports the following operations on the rising edge of `clk` (when `rst = '1'`):

- **Asynchronous Reset (`rst = '0'`)**: Clears the register output to zero (active-low for the DE10-Lite push buttons).
- **Parallel Load (`ld = '1'`)**: Loads `din` into the register (has priority over `inc`).
- **Increment (`inc = '1'`, `ld = '0'`)**: Increments the stored value by `1`.
- **Hold (`ld = '0'`, `inc = '0'`)**: Keeps the current value.

## Entity & Ports

**Generic:** `n : integer := 8` (register width in bits)

| Port | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `din` | `in` | `n` (`7 downto 0`) | Parallel data input |
| `clk` | `in` | `1` | Clock input (rising-edge triggered) |
| `rst` | `in` | `1` | Asynchronous active-low reset |
| `ld` | `in` | `1` | Synchronous parallel load enable (active-high) |
| `inc` | `in` | `1` | Synchronous increment enable (active-high) |
| `dout` | `out` | `n` (`7 downto 0`) | Register output |

## Hardware & Timing Summary

Compiled in Intel Quartus Prime Lite 24.1 targeting the Intel MAX 10 (`10M50DAF484C7G`), with a 50 MHz clock constraint (`20.000 ns` period) in [`regnbit.sdc`](regnbit.sdc) under the Slow 1200mV 85C model:

| Metric | Result |
| :--- | :--- |
| Target Device | Intel MAX 10 (`10M50DAF484C7G`) |
| Total Logic Elements | 10 / 49,760 (< 1%) |
| Total Registers | 8 |
| Total Pins | 20 / 360 (6%) |
| Maximum Frequency (Fmax) | 95.71 MHz |
| Worst-Case Setup Slack | 9.552 ns (TNS: 0.000 ns) |
| Critical Path | `temp[0]` -> `dout[0]` |

### Screenshots

- **RTL Schematic**: [rtl-viewer.png](docs/images/rtl-viewer.png) | [rtl-register-detail.png](docs/images/rtl-register-detail.png)
- **Compilation Flow Summary**: [flow-summary.png](docs/images/flow-summary.png)
- **Timing Analysis**: [fmax-summary.png](docs/images/fmax-summary.png) | [setup-slack.png](docs/images/setup-slack.png) | [critical-path.png](docs/images/critical-path.png) | [clock-path-detail.png](docs/images/clock-path-detail.png)

## DE10-Lite Pin Mapping

Pin assignments are currently unconstrained in [`regnbit.qsf`](regnbit.qsf) (auto-assigned by the Fitter). Before programming the board, map the ports in **Assignments > Pin Planner** as follows:

| Signal | DE10-Lite Peripheral | Notes |
| :--- | :--- | :--- |
| `din[7..0]` | `SW[7..0]` | 8-bit slide switch input |
| `ld` | `SW[8]` | Load enable switch |
| `inc` | `SW[9]` | Increment enable switch |
| `clk` | `KEY[0]` | Manual clock push button |
| `rst` | `KEY[1]` | Asynchronous active-low reset button |
| `dout[7..0]` | `LEDR[7..0]` | 8-bit LED output |

## How to Open & Compile

1. Clone the repository:
   ```bash
   git clone [https://github.com/johnfovakis/fpga_projects.git](https://github.com/johnfovakis/fpga_projects.git)
