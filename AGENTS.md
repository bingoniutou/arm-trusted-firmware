# AGENTS.md

## Cursor Cloud specific instructions

This is ARM Trusted Firmware-A (TF-A) v1.5, a bare-metal firmware project for ARMv7-A/ARMv8-A processors. It is **not** a web application or microservice — it cross-compiles firmware images that run on ARM hardware or the ARM FVP (Fixed Virtual Platform) emulator.

### Build

```bash
# Build all firmware images for the FVP platform (primary dev target):
make PLAT=fvp CROSS_COMPILE=aarch64-linux-gnu- TF_LDFLAGS="--fatal-warnings -O1 --gc-sections --no-warn-rwx-segments" all

# Build host tools (run on x86-64):
make -C tools/fiptool
make -C tools/cert_create
```

**Important**: The `--no-warn-rwx-segments` linker flag is required because the newer `aarch64-linux-gnu-ld.bfd` (binutils 2.40+) warns about RWX LOAD segments and `--fatal-warnings` turns these into errors. Without this flag, the build fails at the link step.

### Lint

The project uses the Linux kernel's `checkpatch.pl` for style checking. It is not bundled in-repo; download it once to `scripts/checkpatch.pl`:

```bash
mkdir -p scripts
curl -sL https://raw.githubusercontent.com/torvalds/linux/master/scripts/checkpatch.pl -o scripts/checkpatch.pl
curl -sL https://raw.githubusercontent.com/torvalds/linux/master/scripts/spelling.txt -o scripts/spelling.txt
curl -sL https://raw.githubusercontent.com/torvalds/linux/master/scripts/const_structs.checkpatch -o scripts/const_structs.checkpatch
chmod +x scripts/checkpatch.pl
```

Then run:
```bash
# Check a single file:
scripts/checkpatch.pl --no-patch --no-summary --terse -f <file>

# Check entire codebase (slow):
make CHECKPATCH=scripts/checkpatch.pl checkcodebase
```

### Tests

There are **no automated unit tests** in this repository. Verification is done by:
1. Successful cross-compilation for a target platform (e.g., `PLAT=fvp`)
2. Running the produced firmware on an ARM FVP emulator (not available in this VM)
3. Using `fiptool` to create/inspect Firmware Image Packages

### Host tools demo (hello-world equivalent)

```bash
# Create a FIP from built binaries:
tools/fiptool/fiptool create --soc-fw build/fvp/release/bl31.bin --tb-fw build/fvp/release/bl2.bin build/fvp/release/fip.bin

# Inspect FIP contents:
tools/fiptool/fiptool info build/fvp/release/fip.bin
```

### Key gotchas

- `make distclean` removes **everything** under `build/` AND cleans host tools. Use `make clean` (cleans only current platform build) when iterating.
- The `CROSS_COMPILE` variable must end with a trailing hyphen (e.g., `aarch64-linux-gnu-`).
- `cert_create` uses deprecated OpenSSL 3.0 APIs — deprecation warnings during build are expected and harmless.
- DTC warnings about `simple_bus_reg` in FVP device tree files are expected upstream issues, not build failures.
- The firmware cannot be "run" on x86-64; it requires an ARM FVP emulator or real ARM hardware.
