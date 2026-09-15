# Setup: macOS

Everything (fusesoc, iverilog, yosys, verilator, gtkwave, klayout,
openlane, cocotb) runs inside a Docker container. Your host only needs
Docker itself — no EDA tools installed locally, no version drift between
contributors.

## Prereqs

- [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/) — install and make sure it's running (menu bar whale icon)

No version pin needed for Docker Desktop itself — it auto-updates, and
the actual toolchain version pinning happens at the image level (below).

## Pull the image

```sh
docker pull hpretl/iic-osic-tools:2026.08
```

This is the **full local EDA image** — yosys, openlane, klayout, ngspyce,
gtkwave, verilator, iverilog, cocotb, fusesoc, all in one place. It's
~3.76GB, so the first pull takes a few minutes. This is a different,
much bigger image than the one CI uses
([`ghcr.io/mtanneer/protocol-emulator-ci`](https://github.com/mtanneer/janestreet.asic.protocol-emulator/pkgs/container/protocol-emulator-ci),
~830MB) — CI only needs a lint/sim/synth-check subset of tools; local
work needs the rest (openlane for real synthesis/PnR, klayout for
layout viewing, gtkwave for waveforms).

## Enter the container

From the repo root:

```sh
./scripts/dev-shell.sh
```

This drops you into an interactive `bash` shell inside the container,
with the repo mounted at `/foss/designs` (the image's own default working dir). `exit` returns you to your host shell.

Under the hood, this runs:

```sh
docker run --rm -it -v "$(pwd)":/foss/designs -w /foss/designs hpretl/iic-osic-tools:2026.08 --skip bash
```

The `--skip` flag is required — without it, the image's default
entrypoint tries to launch a VNC/X11 UI server instead of running the
command you gave it. This isn't a mysterious flag; it's just how this
particular image's entrypoint script works.

Want a different image tag? Override the env var:

```sh
IMAGE=hpretl/iic-osic-tools:latest ./scripts/dev-shell.sh
```

## One-time repo setup (do this inside the container)

```sh
git config core.hooksPath .githooks
```

This activates the gitleaks pre-commit hook (secret scanning on staged
changes). Git doesn't track hook activation automatically — only the
hook files themselves — so this is a one-time step per clone.

## What next

Once you're in the shell, `make help` lists what you can run — see
**[Local Flows](Local-Flows)** and **[Makefile Reference](Makefile-Reference)**
for details on what each target does.
