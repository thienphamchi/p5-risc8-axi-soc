# P5: RISC8 AMBA SoC, RTL to GDSII on Sky130 at 100 MHz

The P4 chip grown into a small system on chip: a 5-stage pipelined RISC8 CPU,
an AXI4-Lite bus, an AXI-to-APB bridge, and five peripherals (RAM, timer, ADC,
UART, GPIO). Taken through synthesis, LEC, STA, gate-level simulation, place and
route, and signoff to GDSII with open-source tools (Yosys, OpenSTA, LibreLane,
Sky130 HD).

| | P4 | P5 |
|---|---|---|
| CPU | 3 cycles per instruction | 5-stage pipeline, forwarding, hazard unit |
| Bus | address decode | AXI4-Lite + APB bridge |
| Peripherals | RAM, UART | RAM, timer, ADC, UART, GPIO |
| UART clocks per bit | 1736 | 868 |
| Clock | 200 MHz | 100 MHz |

After reset the chip prints `OK`, configures the timer (25 % PWM), then forever
reads the ADC, shows the code on `gpio_out` and prints the voltage, for
example `625mV`. A byte received on the UART becomes the new PWM compare value.

## Architecture

```
                 +-----------+     +---------------+
  prog_rom ----> | risc8_pipe| --> | axil_master   |  (LD / ST -> AXI4-Lite)
  (local)        +-----------+     +-------+-------+
                                           |  AXI4-Lite
                               +-----------+-----------+
                               |   axil_interconnect   |  (address decoder)
                               +--+-----+-----+-----+--+
                     0x00-0x0F    |     |     |     |  0xE0-0xFF
                        axil_ram -+     |     |     +- axil2apb --APB--+- apb_gpio (0xE0)
                     0x10-0x1F          |     |                       +- apb_uart (0xF0)
                        axil_adc -------+     +------- axil_timer
                        (SAR + P3 regs)        0x30-0x3F (P3 timer)
  any other address -> default slave in the interconnect -> DECERR
```

Instruction fetch stays on the local ROM; only LD / ST use the bus. `bus_err`
goes to 1 and stays 1 after any response that is not OKAY.

Chip pins: `clk`, `rst_n`, `uart_rx`, `uart_tx`, `gpio_out[7:0]`, `cap_in`,
`pwm_out`, `timer_irq`, `adc_dac[7:0]`, `adc_sample`, `adc_cmp`, `bus_err`, `halted`.
The ADC is digital only (SAR controller); the sample-and-hold, DAC and
comparator are outside the chip and are modelled by the testbench.

| Address | Block | Registers |
|---|---|---|
| 0x00–0x0F | RAM (16 bytes, flip-flops) | data |
| 0x10–0x13 | ADC | DATA, MVH, MVL, STAT |
| 0x30–0x3A | Timer (16-bit, PWM + capture) | CTRL, PSC, CNT, TOP, CMP, CAP, STATUS |
| 0xE0 | GPIO (APB) | OUT |
| 0xF0 / 0xF4 / 0xF8 | UART (APB) | TXDATA, STATUS, RXDATA |

The instruction set is the same 16-bit set as P4. Hazards are handled in
hardware, so programs need no NOPs: forwarding EX/MEM → EX and MEM/WB → EX,
a 1-cycle load-use stall, and a 2-cycle flush on a taken branch. `freeze`
holds the pipeline while the AXI bus is busy.

## Results

Simulation (`make sim`): TEST PASSED, 1,956 instructions in 6,075 cycles
(CPI 3.10). AXI4-Lite: 56 writes, 608 reads, 0 error responses, 0 protocol
errors. APB: 552 transfers, 0 protocol errors. Lost cycles: 2,432 bus wait,
546 branch flush, 592 hazard stall.

Experiments (`make exp`), all end in TEST PASSED:

| Experiment | CPI |
|---|---|
| none | 3.10 |
| NO_FORWARDING | 4.03 |
| APB_WAIT | 3.60 |
| AXI_WAIT | 3.20 |
| APB_WAIT + AXI_WAIT | 3.73 |

Before layout:

| Stage | Result |
|---|---|
| Synthesis (Yosys) | 5,143 cells, 765 flip-flops, 40,921.7 µm², 0 problems |
| STA, 100 MHz, tt | setup +6.252 ns, hold +0.114 ns |
| LEC | 781 / 781 points proven equal |
| Gate-level simulation | TEST PASSED (868 clocks per UART bit) |

Layout and signoff (100 MHz, `make summary`: `ALL CORNERS CLEAN`):

| Corner | Setup (ns) | Hold (ns) | Skew (ns) |
|---|---|---|---|
| tt (25 °C, 1.8 V) | +5.268 | +0.311 | 0.051 |
| ss (100 °C, 1.6 V) | +1.102 | +0.837 | 0.065 |
| ff (−40 °C, 1.95 V) | +6.530 | +0.107 | 0.043 |

Routing, Magic and KLayout DRC: 0. LVS: 0. Antenna: 0. Max slew and max cap
violations: 0. 14,154 instances, die 301.09 × 311.81 µm, utilization 0.653,
total power 6.48 mW.

## Differences from the course handout

The handout's configuration did not reach a clean signoff on this setup
(LibreLane 3.0.17). Everything below is a deliberate change:

1. **`FP_CORE_UTIL` 60 → 50.** At 60, global routing stopped with
   `GRT-0116` (congestion), reproduced three times. Allowing congestion let
   routing continue, but detailed routing did not converge. The die is
   therefore 301 × 312 µm instead of about 275 × 286 µm.
2. **Separate PnR and signoff constraints.** `constraints/risc8_soc_pnr.sdc`
   uses an 8.5 ns clock for place and route; signoff uses
   `constraints/risc8_soc.sdc` at 10 ns (100 MHz).
3. **Timing and repair settings in `config.json`:** `RSZ_CORNERS` = tt, ss, ff;
   `PL_RESIZER_SETUP_SLACK_MARGIN` = 0.8 (default 0.05);
   `DESIGN_REPAIR_MAX_SLEW_PCT` and `DESIGN_REPAIR_MAX_CAP_PCT` = 50
   (default 20); `MAX_FANOUT_CONSTRAINT` = 16.
4. **`scripts/run_synth.sh`:** the ABC step runs with
   `-script +strash;map,-M,1,{D};buffer;upsize;dnsize`, which adds buffers and
   resizes cells (more cells, more pre-layout slack).
5. **`set_false_path -from [get_ports rst_n]` in `constraints/risc8_soc.sdc`.**
   The handout uses this only in the pre-layout STA script. Here it is also in
   the SDC used for place and route and for signoff, so reset recovery and
   removal paths are not part of the signoff numbers.

With the handout's settings except item 1, the run had ss setup −0.565 ns,
9 max-slew and 1 max-cap violations; every other check passed.

## Repository layout

```
p5-risc8-axi-soc/
├── src/                  RTL (Verilog-2005)
│   ├── risc8_soc_top.v     top: CPU + ROM + AXI interconnect + peripherals
│   ├── risc8_pipe.v        5-stage CPU
│   ├── axil_master.v       CPU LD / ST -> AXI4-Lite
│   ├── axil_interconnect.v 1 master -> 4 slaves + default slave (DECERR)
│   ├── axil_ram.v, axil_adc.v, axil_timer.v   AXI4-Lite slaves
│   ├── axil2reg8.v         AXI4-Lite -> 8-bit register port (timer, ADC)
│   ├── axil2apb.v          AXI4-Lite -> APB bridge and decoder
│   ├── apb_uart.v, apb_gpio.v   APB slaves
│   ├── gp_timer.v, adc_sar.v, adc_periph.v, adc_to_bcd.v
│   ├── alu.v, regfile.v, uart_tx.v, uart_rx.v   reused from P4
│   └── prog_rom.v          program ROM (256 x 16 bits)
├── tb/                   tb_soc.v (self-checking), amba_checker.v
├── constraints/          risc8_soc.sdc, risc8_soc_pnr.sdc, risc8_soc_200mhz.sdc
├── config.json           LibreLane configuration (100 MHz)
├── config_200mhz.json    configuration for the 200 MHz experiment
├── scripts/              run_sim, run_experiments, run_synth, run_sta, sta.tcl,
│                         run_lec, run_gls, signoff_summary.cpp
├── Makefile              one-word commands
└── runs/                 LibreLane run output (not committed)
```

## Requirements

- Windows with WSL2 (Ubuntu 24.04) and Docker Desktop (WSL integration on)
- Icarus Verilog, GTKWave, `build-essential` (in WSL)
- LibreLane 3.0.17 in a Python venv, with the Sky130 PDK (`ciel`)

```bash
python3 -m venv ~/ll-venv && source ~/ll-venv/bin/activate
pip install --upgrade librelane
librelane --dockerized --smoke-test     # first time only
```

## How to run

**WSL** is a normal Ubuntu terminal. The **tool shell** is the Docker shell
opened by `librelane --dockerized`; inside it use absolute paths
(`/home/<user>/p5-risc8-axi-soc`), because `~` points to `/var/empty` there.

| Step | Command | Where |
|---|---|---|
| RTL simulation | `make sim` (expect `TEST PASSED`) | WSL |
| All experiments | `make exp` | WSL |
| Waveform | `gtkwave sim/tb_soc.vcd &` | WSL |
| Synthesis | `bash scripts/run_synth.sh` | tool shell |
| Pre-layout STA | `bash scripts/run_sta.sh` | tool shell |
| LEC | `make lec` (expect `LEC PASSED`) | WSL |
| Gate-level simulation | `make gls` | WSL |
| Layout, 100 MHz | `make flow` (about 7 minutes) | WSL, venv active |
| Signoff table | `make summary` | WSL |

Copy the cell library once before synthesis:
`mkdir -p lib && cp ~/.ciel/sky130A/libs.ref/sky130_fd_sc_hd/lib/sky130_fd_sc_hd__tt_025C_1v80.lib lib/`.

`make flow` writes `runs/run_100mhz/`; the GDSII is
`runs/run_100mhz/final/gds/risc8_soc_top.gds`. Delete `runs/run_100mhz` before
running it again with the same tag. To view the layout:

```bash
klayout -l ~/.ciel/sky130A/libs.tech/klayout/tech/sky130A.lyp runs/run_100mhz/final/gds/risc8_soc_top.gds
```

Experiment switches are the three `` `define `` lines at the top of
`tb/tb_soc.v` (`NO_FORWARDING`, `APB_WAIT`, `AXI_WAIT`). Leave them commented
out for normal runs; `make exp` sets them for you.

`config_200mhz.json` (`make flow200`) is provided for a 200 MHz run. No 200 MHz
run is included in this repository.

## Troubleshooting

- `GRT-0116 Global routing finished with congestion`: lower `FP_CORE_UTIL`
  (this project uses 50).
- `liberty file not found`: run `ciel enable --pdk-family sky130 <hash>` and
  check that `~/.ciel/sky130A` exists.
- `No compatible container engine found`: start Docker Desktop.
- `librelane: command not found`: activate the venv in this terminal.
- A `signoff_summary` binary built in WSL does not run inside the tool shell;
  run `make summary` in WSL.
- After any change to the RTL or the synthesis script, re-run `make lec` and
  `make gls`.
