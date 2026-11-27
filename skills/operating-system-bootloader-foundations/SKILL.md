---
name: operating-system-bootloader-foundations
description: Explain and prototype the early boot path of a small x86 BIOS system using assembly, disk images, sector loading, and emulator-based validation.
metadata:
  author: Bayazid Habib Siddikee
  category: Systems / Low-Level
  source_projects: "Tools: NASM, x86 real mode, BIOS interrupts, Make, QEMU, disk images. Source project: BHS-OS."
  status: "portfolio skill; adapt and validate per project"
---

# Bootloader & Operating-System Foundations

## Purpose
Create a small educational boot chain that demonstrates BIOS handoff, boot-sector constraints, loading a second stage, and transferring control to a kernel stub.

## Use when
Learning low-level systems programming or prototyping a bootable x86 real-mode image.

## Inputs
Target boot mode, memory map, disk layout, assembler, emulator, and expected console output.

## Workflow
1. Document BIOS entry assumptions and the boot drive register.
2. Keep the first-stage boot sector within the 512-byte sector limit and include the boot signature.
3. Initialize segment registers and stack deliberately.
4. Use BIOS disk services to load a known second-stage region.
5. Validate destination addresses and avoid memory overlap.
6. Load a minimal kernel stub and transfer control with a far jump.
7. Build the disk image reproducibly and inspect the partition table and sectors.
8. Test in QEMU and capture boot logs for regressions.

## Deliverables
Assembly source, image build script, memory/disk map, emulator command, and troubleshooting notes.

## Validation
Check sector sizes, signature bytes, load addresses, register assumptions, and repeatable QEMU boot.

## Guardrails
This is an educational real-mode boot chain, not a complete modern operating system or production filesystem driver.

## Source project
BHS-OS.
