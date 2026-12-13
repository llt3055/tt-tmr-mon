# tt-tmr-mon

Designed by **Eddie Tsao** (Tianyi Cao).

Triple-modular-redundant (TMR) digital fault monitor targeting SKY130 on a Tiny Tapeout 1x1 tile. It detects vibration bursts in an unsigned 8-bit sensor stream using a delta encoder and a saturating leaky integrate-and-fire (LIF) accumulator, protected by three state-scrubbed processing replicas with dedicated capture paths.

A pin-driven self-test mode loads selected replicas directly from the I/O pins so fault masking, mismatch flagging, and state repair can be demonstrated on the bench.

## Overview

* **Datapath:** Unsigned 8-bit sensor stream -> delta encoder -> saturating LIF accumulator
* **Redundancy:** 3 state-scrubbed processing replicas (17 flip-flops each) with independent capture paths (12 flip-flops each; 87 flip-flops total)
* **Documentation:** See the [datasheet](docs/info.md) for pinout, source timing, default test configuration, and the bench self-test sequence
* **CI & Silicon Flow:** The [Tiny Tapeout workflow](.github/workflows/gds.yaml) targets SKY130 and runs the GDS build, precheck, and gate-level simulation; `cocotb` tests in [`test/`](test/) run against both RTL and the routed netlist

## Local Verification

Requires Python and Icarus Verilog (`iverilog` / `vvp`) on `PATH`:

```bash
python -m pip install numpy matplotlib
python sim/gen_vectors.py
python scripts/run_seu_benchmark.py
```

The runner checks all 2,000 golden samples before starting the SEU sweep and writes the functional VCD and benchmark outputs to `sim/`.

### Netlist TMR Audit

Verify that synthesis preserved all triplicated registers (17 distinct flip-flops per replica, 12 per capture path, 87 total) without merging duplicates:

```bash
python scripts/verify_tmr_netlist.py --expected-ffs 17 path/to/design.nl.v
```
