# SigmaOS-disk-usage — Development Plan

> **Last Updated:** 2027-01-02 · **Domain:** Storage, Filesystems & Snapshots · **Maturity:** `Stable`

## 1. Current State & Contract

- **Description:** Directory size scanner — ranked du output, human sizes, bars, JSON (baobab/GNOME-disks-style, read-only).
- **Language / Scope:** `Shell` (3 source files, 186 non-empty LOC, 1 test files)
- **Provides:** `disk_usage_analysis`
- **Depends On:** None declared
- **Test Evidence:** bash -n clean; table/bar/JSON verified on real filesystem; bad-path exit 2

## 2. Open-Source OS Parity Benchmarks

External distributions are referenced strictly as engineering benchmarks; shipped `SigmaOS-disk-usage` code and docs remain 100% SigmaOS-branded (`GPL-3.0-or-later`).

- **Fleet Domain Benchmarks:** Btrfs/ZFS snapshots, Snapper/Timeshift, Nix store immutability, Linux VFS/io_uring.
- **Debian / Stable Baseline:** Debian `btrfs-progs` / `e2fsprogs` / `cryptsetup` LUKS2 FHS & initramfs integration
- **Cross-Distro Inspiration:** Linux Mint `timeshift` Btrfs/rsync pre-upgrade snapshot policy and `mintstick` safe USB flashing
- **Domain Engineering Rule:** Default destructive disk operations to `--dry-run`; use temp-file + fsync + rename for metadata.

## 3. Phased Development Roadmap

### Phase 1 — Active Milestone
- 

### Phase 2 — Open-Source OS Parity & Hardening
- Add AAA tests for snapshot metadata, rollback recovery, and corrupt-state handling.
- Verify integration with `90-sigmaos-snapshot.hook` and bootloader recovery entries.

### Phase 3 — Fleet Integration & Release Readiness
- Keep `COMPONENT.toml` (`provides`/`depends_on`) and `tools-sigmaos.sh` synced with `SigmaOS/COMPONENTS.toml`.
- Maintain AAA + FIRST unit and `tests/` CLI integration tests (including deterministic failure-path tests).
- Sync `STATUS.md`, `CHANGELOG.md`, and `wiki/` to `origin/main` and `<repo>.wiki.git`.

## 4. Verification Gate

```sh
bash -n *.sh 2>/dev/null || true
```

## 5. See Also

- [Home](Home.md)
- [README](../README.md) · [STATUS](../STATUS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [Future Plan: Linux & BSD Parity](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki/Future-Plan-Linux-and-BSD-Parity)
- [Competitor Parity & Gap Matrix](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki/Competitor-Parity-And-Gap-Matrix)
