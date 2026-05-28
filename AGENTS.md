# AGENTS.md

## Cursor Cloud specific instructions

This is the ARM Trusted Firmware-A (TF-A) v1.5 codebase — bare-metal firmware for Armv7-A/Armv8-A processors. It is a C/Assembly project built with GNU Make and cross-compilation toolchains.

### Build commands

Build for the QEMU platform (the only emulatable target in this environment):

```bash
make PLAT=qemu CROSS_COMPILE=aarch64-linux-gnu- \
  CC="aarch64-linux-gnu-gcc-12 -Wno-error=array-bounds" \
  TF_LDFLAGS="--fatal-warnings -O1 --gc-sections --no-warn-rwx-segments" \
  all
```

**Why the extra flags:**
- `CC="aarch64-linux-gnu-gcc-12 -Wno-error=array-bounds"` — GCC 12+ raises false-positive array-bounds warnings in `lib/psci/psci_common.c` that the codebase treats as errors (`-Werror`). GCC 12 is preferred over 13 for fewer spurious warnings.
- `TF_LDFLAGS="... --no-warn-rwx-segments"` — newer binutils warns about RWX LOAD segments, which combined with `--fatal-warnings` causes link failure.

Add `DEBUG=1 LOG_LEVEL=50` for verbose debug builds.

### Host tools

```bash
make fiptool                           # Firmware Image Package tool
make PLAT=qemu USE_TBBR_DEFS=1 certtool  # Certificate creation tool (needs USE_TBBR_DEFS=1)
```

### Running in QEMU

TF-A uses semihosting to load images. Create symlinks in the CWD pointing to the built binaries, then:

```bash
qemu-system-aarch64 -nographic -machine virt,secure=on -cpu cortex-a57 \
  -smp 2 -m 1024 -bios bl1.bin \
  -d unimp -semihosting-config enable=on,target=native
```

Without a BL33 (normal-world bootloader like UEFI), TF-A will boot through BL1 → BL2 → load BL31, then error on missing BL33. This is expected behavior for testing TF-A alone.

### Lint / style checking

The `checkcodebase` and `checkpatch` targets require Linux kernel's `checkpatch.pl`. Set `CHECKPATCH` env var:

```bash
make CHECKPATCH=/path/to/linux/scripts/checkpatch.pl checkcodebase
```

There is no built-in unit test suite; validation is done by building for various platforms and running on hardware/emulators.

### Key notes

- Default platform is `fvp` (Fixed Virtual Platform). Always pass `PLAT=qemu` for builds runnable in this environment.
- `make clean PLAT=qemu` only cleans that platform's build directory.
- `make distclean` removes all build artifacts.
- The `CROSS_COMPILE` variable must be set (prefix, not full path to gcc).
