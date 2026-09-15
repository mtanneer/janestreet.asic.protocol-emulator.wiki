# Makefile Reference

This documents intent. If it ever drifts from reality, `make help`
(run inside the container — see [Setup: macOS](Setup-macOS)) is the
source of truth, not this page.

All targets assume you're already inside the full EDA container —
fusesoc/iverilog/yosys live there, not on your host. See
[Local Flows](Local-Flows) for what each one does under the hood.

| Target | What it does | When to use it |
|---|---|---|
| `make help` | Lists all targets with descriptions | First thing to run if you forget what's available |
| `make sim` | Runs fusesoc's `sim` target (Icarus) over `src/` + `test/tb.v` | Quick local iteration on RTL changes |
| `make cocotb` | Delegates to `test/Makefile` — the canonical cocotb+Icarus testbench | Before pushing — this is what CI and Tiny Tapeout's gate-level check both run |
| `make clean` | Removes `build/`, `sim_build/`, `test/sim_build/` | Stale build artifacts causing weird failures |

## Not a Makefile target (yet)

Verilator lint and the yosys synth-check aren't wrapped as `make`
targets — they're single-line commands, documented as-is in
[Local Flows](Local-Flows). No `xwave`/GTKWave-forwarding target exists
either; that gets added if/when someone actually needs a waveform
viewing workflow, not before.
