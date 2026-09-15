# Protocol Emulator ASIC — Wiki

Entry for the [Jane Street protocol emulator ASIC competition](https://blog.janestreet.com/protocol-emulator-asic-competition/).
See [SPEC.md](https://github.com/mtanneer/janestreet.asic.protocol-emulator/blob/main/SPEC.md)
in the repo for the full competition requirements.

This wiki covers **local development** — how to get a working EDA
environment on your machine and run the existing sim/lint/synth flows.
For CI/CD, branch protection, and repo-level conventions, see the
[repo README](https://github.com/mtanneer/janestreet.asic.protocol-emulator#readme)
instead — that's the source of truth for anything CI-related.

## Start here

New to this repo? Go to **[Setup: macOS](Setup-macOS)** first.

## Pages

- **[Setup: macOS](Setup-macOS)** — Docker setup, pulling the EDA image, entering the dev shell
- **[Setup: Windows](Setup-Windows)** — not yet verified, stub for now
- **[Local Flows](Local-Flows)** — what each sim/lint/synth command actually does
- **[Makefile Reference](Makefile-Reference)** — every `make` target, one row each

## The short version

Everything runs inside a Docker container — nothing (fusesoc, iverilog,
yosys, verilator) is expected on your host. One script gets you in:

```sh
./scripts/dev-shell.sh
```

Once inside, it's a normal shell: `make help` lists what you can run.
