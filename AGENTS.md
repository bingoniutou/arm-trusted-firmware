# AGENTS.md

## Cursor Cloud specific instructions

This is **ARM Trusted Firmware-A (TF-A) v1.5**, a bare-metal C firmware project for ARMv8-A processors. There are no web services, databases, or package managers — it is a pure C/assembly project built with GNU Make.

### Build commands

All build commands are in the top-level `Makefile`. See `docs/user-guide.rst` for full documentation.

```bash
# Build for FVP (default platform), debug
export CROSS_COMPILE=aarch64-linux-gnu-
make PLAT=fvp DEBUG=1 LDFLAGS="--no-warn-rwx-segments" all

# Build for QEMU
make PLAT=qemu DEBUG=1 LDFLAGS="--no-warn-rwx-segments" all

# Build host tools
make fiptool
make certtool

# Clean
make PLAT=fvp DEBUG=1 clean
make realclean
```

### Important: `--no-warn-rwx-segments` linker flag

The modern `aarch64-linux-gnu-ld` (binutils >= 2.39) emits a warning about LOAD segments with RWX permissions. TF-A's `Makefile` uses `--fatal-warnings` for the linker, which causes the build to fail on this warning. **Always pass `LDFLAGS="--no-warn-rwx-segments"` when building firmware targets.** This flag is not needed for host tools (`fiptool`, `certtool`).

### Lint / style checking

Lint uses the Linux kernel `checkpatch.pl` script. Download it to `/tmp/checkpatch.pl` if not present:

```bash
curl -sSfLO https://raw.githubusercontent.com/torvalds/linux/master/scripts/checkpatch.pl -o /tmp/checkpatch.pl
chmod +x /tmp/checkpatch.pl
```

Then run:
```bash
# Check entire codebase
make CHECKPATCH=/tmp/checkpatch.pl checkcodebase

# Check patches against base commit
make CHECKPATCH=/tmp/checkpatch.pl checkpatch
```

Note: `checkcodebase` returns non-zero exit on existing style warnings in the codebase — this is expected and pre-existing.

### Supported platforms

Run `make help` to list all supported platforms. Key ones: `fvp` (default), `qemu`, `rpi3`, `hikey`, `hikey960`, `stm32mp1`.

### No runtime services

This is firmware — there are no servers, daemons, or services to start. The build output is binary firmware images (`bl1.bin`, `bl2.bin`, `bl31.bin`) in `build/<platform>/<build-type>/`. Testing requires ARM FVP models (proprietary) or QEMU with appropriate setup.
