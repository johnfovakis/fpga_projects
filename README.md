# Generic n-Bit Register (`regnbit`) — FPGA Lab 1

A parameterized, synchronous n-bit register with asynchronous active-low reset, synchronous parallel load, and synchronous increment, implemented in VHDL for the **Terasic DE10-Lite** (**Intel MAX 10**) as part of the *Digital Systems Design on FPGAs* course.

## Overview

The `regnbit` entity defaults to `n = 8` bits and supports the following operations on the rising edge of `clk` (when `rst = '1'`):

1. **Asynchronous Reset (`rst = '0'`)**: Immediately clears the register output to zero (active-low for DE10-Lite push-button usage).
2. **Parallel Load (`ld = '1'`)**: Loads `din` into the register (takes priority over `inc`).
3. **Increment (`inc = '1'`, `ld = '0'`)**: Increments the stored value by `1`.
4. **Hold (`ld = '0'`, `inc = '0'`)**: Retains the current register value.

## Entity & Ports

**Generic:**
- `n : integer := 8` — Register width in bits.

| Port | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `din` | `in` | `n` (`7 downto 0`) | Parallel data input |
| `clk` | `in` | `1` | Clock input (rising-edge triggered) |
| `rst` | `in` | `1` | Asynchronous active-low reset (`'0'` resets) |
| `ld` | `in` | `1` | Synchronous parallel load enable (active-high) |
| `inc` | `in` | `1` | Synchronous increment enable (active-high) |
| `dout` | `out` | `n` (`7 downto 0`) | Register output |

## Hardware & Timing Summary

Compiled with **Intel Quartus Prime Lite 24.1** (`24.1std.0 Build 1077 SC Lite Edition`) targeting **Intel MAX 10 (`10M50DAF484C7G`)**, constrained with a **50 MHz** clock (`20.000 ns` period) in [`regnbit.sdc`](regnbit.sdc) under the **Slow 1200mV 85C Model**:

| Metric | Result |
| :--- | :--- |
| **Target Device** | Intel MAX 10 (`10M50DAF484C7G`) |
| **Total Logic Elements** | 10 / 49,760 (< 1%) |
| **Total Registers** | 8 |
| **Total Pins** | 20 / 360 (6%) |
| **Maximum Frequency ($F_{\max}$)** | 95.71 MHz |
| **Worst-Case Setup Slack** | 9.552 ns (TNS: 0.000 ns) |
| **Critical Path** | `temp[0]` $\rightarrow$ `dout[0]` |

### Synthesis & Timing Screenshots

- **RTL Schematic**: [rtl-viewer.png](docs/images/rtl-viewer.png) | [rtl-register-detail.png](docs/images/rtl-register-detail.png)
- **Compilation Flow Summary**: [flow-summary.png](docs/images/flow-summary.png)
- **Timing Analysis**: [fmax-summary.png](docs/images/fmax-summary.png) | [setup-slack.png](docs/images/setup-slack.png) | [critical-path.png](docs/images/critical-path.png) | [clock-path-detail.png](docs/images/clock-path-detail.png)

## DE10-Lite Pin Mapping

> **Note:** Pin assignments are currently **unconstrained** in [`regnbit.qsf`](regnbit.qsf) (the Quartus Fitter auto-assigns pins during compilation). Before programming the board, assign the intended Terasic DE10-Lite pins below in **Assignments > Pin Planner**:

| Signal | DE10-Lite Peripheral | Notes |
| :--- | :--- | :--- |
| `din[7..0]` | `SW[7..0]` | 8-bit slide switch input |
| `ld` | `SW[8]` | Load enable switch |
| `inc` | `SW[9]` | Increment enable switch |
| `clk` | `KEY[0]` | Manual clock push button |
| `rst` | `KEY[1]` | Asynchronous active-low reset push button |
| `dout[7..0]` | `LEDR[7..0]` | 8-bit LED output |

## How to Open & Compile in Quartus

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/fpga_projects.git
   ```
2. Open **Intel Quartus Prime Lite 24.1** (or compatible version).
3. Select **File > Open Project...** and choose [`regnbit.qpf`](regnbit.qpf).
4. *(Optional, for hardware deployment)* Open **Assignments > Pin Planner** and map the ports to the DE10-Lite pins listed above.
5. Run **Processing > Start Compilation** to synthesize, fit, and generate the `.sof` programming file.
6. Open **Tools > Timing Analyzer** to inspect setup slack and $F_{\max}$ against [`regnbit.sdc`](regnbit.sdc).

## License

This project is licensed under the **GNU General Public License v3.0** — see [`LICENSE`](LICENSE) for details.
