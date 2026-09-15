# Local Flows

Everything below assumes you're already inside the container (see
[Setup: macOS](Setup-macOS) — run `./scripts/dev-shell.sh` first). None
of this needs `docker run` typed manually; that's the launcher script's
job.

## `src/project.v` is currently a dummy placeholder

Before anything else: the design in `src/project.v` right now is a
placeholder from the Tiny Tapeout template, used to validate the
sim/build/CI pipeline. It's not the real protocol emulator design. The
flows below all work against whatever's in `src/`, dummy or real.

## Sim, two parallel paths

There are two ways to simulate, because two different things consume
them:

**`make sim`** — fusesoc, our own convenience layer
(`protocol_emulator.core`). Points fusesoc at `src/project.v` +
`test/tb.v`, `toplevel: tb`, backed by Icarus Verilog. Good for quick
local iteration.

**`make cocotb`** — delegates to `test/Makefile`, the actual cocotb+Icarus
testbench (`test/tb.v`, `test/test.py`). This is the **canonical** path —
it's what CI's `sim` job runs, and it's what Tiny Tapeout's own
gate-level check exercises at tapeout time. If you only run one thing
before pushing, run this one.

Both use the same `src/` files; they're not testing different code, just
invoked through different tooling (fusesoc vs. cocotb's own Makefile).

## Verilator lint

Not currently a `make` target — run directly:

```sh
verilator --lint-only -Wall -Wno-DECLFILENAME src/project.v
```

`-Wno-DECLFILENAME` suppresses a warning that always fires here: Tiny
Tapeout's convention is every project's top file is named `project.v`
regardless of the module name inside it, which trips verilator's
filename-matches-modulename check. This is intentional, not a bug to fix.

This is exactly the command CI's `lint` job runs
(`.github/workflows/ci.yaml`).

## Yosys synth check

Also not currently a `make` target — run directly:

```sh
yosys -p "read_verilog src/project.v; hierarchy -top $(grep top_module info.yaml | sed -E 's/.*\"(.*)\".*/\1/'); proc; opt; stat"
```

This elaborates the design and prints a cell-count summary (`stat`) — a
quick sanity check that the RTL is synthesizable and roughly the size
you'd expect, without running a full place-and-route. The `-top` value
is pulled from `info.yaml`'s `top_module` field rather than hardcoded, so
it stays correct if the module gets renamed.

This is exactly the command CI's `synth-check` job runs.

## Full LibreLane/GDS build

Not run locally in this workflow — that's `tt-gds.yaml`, a
`workflow_dispatch`-only CI job (Tiny Tapeout's own action, PDK-heavy,
slow). Run it from the Actions tab when checking submission-readiness,
not as part of local iteration.
