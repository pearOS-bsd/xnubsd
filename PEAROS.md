# xnubsd (pearOS BSD fork of xnulinux)

Goal: host the XNU kernel of macOS Tahoe (x86_64) as a loadable module inside our FreeBSD, next to FreeBSD processes, and run the
macOS userland of the owner's own Mac VM on it. Alternative to emulating XNU in `darwinator`: the real kernel gives Apple's exact Mach IPC,
BSD syscalls and launchd behaviour.

Upstream: https://github.com/AFK-surf/xnulinux (arm64 + Linux). Keep `upstream` as a remote; licences stay per file (see LICENSES/).

## Licence rule for this fork
- `xnu-patches/`, `xnu-ko/`: APSL-2.0 (may be reused, keep headers).
- `fki-ko/`, `linux/`, `scripts/`, `tools/`, `gpu/xnu-drm/`, `gpu/venus/`: GPL-2.0. NEVER copy into pearOS code. Only the idea (the interface in fki.h) is reimplemented, from scratch, for FreeBSD (`fbsd/`, BSD-2-Clause).
- Apple binaries (kexts, kernelcache, system disk) come from the owner's Mac VM; never committed.

## Target (measured 2026-11-24 on the Mac VM)
`Darwin 25.6.0 xnu-12377.161.15.701.48~2/RELEASE_X86_64`, macOS 26.7.2 (25G332), Skylake. Apple's newest published tag is `xnu-12377.121.6`
(apple-oss-distributions/xnu), older than the VM's kernel: kext KPI differences are to be checked. `osfmk/i386` and `config/MASTER.x86_64` exist at that tag.

## Steps
1. Build `xnu-12377.121.6` RELEASE_X86_64 from source (toolchain of upstream scripts/vm-xnu-build.sh, read only) and compare its exports with the VM's kernel.
2. Read what the arm64 patches changed (0001..0005) and list the x86_64 equivalents (boot, pmap, interrupts, timers, idle, IPI, commpage, console).
3. Write `fbsd/fki` (FreeBSD kernel module, BSD-2) implementing the same host interface: contiguous memory, CPU-pinned threads, IPI, clock, disk, net.
4. Hosted boot to launchd with the VM's disk; then WindowServer-less apps.
Open issues: IDT/APIC ownership, SYSCALL (LSTAR) dispatch between FreeBSD and XNU processes (darwinator already dispatches), CR3/PCID/KPTI sharing.
