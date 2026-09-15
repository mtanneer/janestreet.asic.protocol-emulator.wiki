# Setup: Windows

**Not yet verified.** No Windows environment has been tested against
this repo yet.

The expectation is that Docker Desktop for Windows with the WSL2 backend
should work the same way as [Setup: macOS](Setup-macOS) — same image,
same `docker run` invocation, run from a WSL2 shell rather than
PowerShell directly (bind-mount paths and the `--skip` entrypoint should
behave identically once you're in a Linux-style shell). `scripts/dev-shell.sh`
is a POSIX shell script, so it should run as-is from WSL2 or Git Bash.

This page will get filled in properly once someone actually verifies it
end to end. If that's you: update this page with what worked (and what
didn't) rather than assuming the macOS steps translate perfectly.
