Welcome to the jHardware wiki.

This page tracks the public roadmap. For integration docs, see the
[README](https://github.com/profesorfalken/jHardware#readme); for shipped
changes, see [GitHub Releases](https://github.com/profesorfalken/jHardware/releases).

## Current release: v1.3.0 (2026-12-13)

- Updated runtime dependencies: WMI4Java 1.7.1, jSensors 4.0.1,
  jPowerShell 3.3.1, JNA 5.19.1 and SLF4J 2.0.20.
- Added Windows per-interface network counters (bytes, packets, errors and
  discards) when the interface can be matched to its performance counters.
- Kept Java 8 support and 1.2.0 public API compatibility.
- Added Windows CI smoke tests, updated GitHub Actions and enabled Dependabot.

## Next: v1.4.0 — opt-in live metrics

- CPU load globally and per logical core, plus raw ticks and delta helpers.
- Disk I/O counters: bytes and operations read/written, busy time where exposed.
- Unified network counters on both platforms.
- Sample timestamps and an explicit counter reset/overflow policy.
- Java 8-compatible sample types (no `record` in 1.x).

Acceptance criteria:

- Two samples 2 s apart are consistent with `top` / Task Manager within ±10 %.
- A decreasing counter is treated as a reset, never as a negative rate.
- Missing permission/counter yields `null`/`unknown`, never a silent `0`.
- Integration tests run on Linux and Windows CI.

## v1.5.0 — platform depth and hardening

- Multiple batteries.
- Disk health/SMART where the platform exposes it without elevation hacks.
- Linux memory pressure (PSI) where available.
- Bounded filesystem queries so hung NFS/FUSE/autofs mounts cannot block a
  snapshot indefinitely.
- Optional sensor details through jSensors with explicit availability reasons.
- Privacy redaction for serials, UUIDs, hostnames, MAC/IPs and raw payloads.
- Windows performance work: fewer repeated WMI/PowerShell calls and documented
  latency expectations.

## v2.0.0 — API modernization (breaking, by design)

- Immutable models with builders; numeric/enum types instead of `String`.
- Provider registry/SPI instead of duplicated factory switches.
- Split inventory snapshots from live metrics; add capture timestamps.
- Decide the minimum Java version; only then may `record` and newer language
  features be used.
- Decide macOS for real: supported and CI-validated, or remove the `MACOS`
  family instead of promising it.
- Redaction on by default for identifiers in raw payloads.

## Guiding principles

- **Inventory first.** Live metrics are opt-in and must not change inventory
  semantics.
- **Stay a complement, not an OSHI clone.** OSHI remains the better backend for
  full system-wide live metrics; process management belongs to
  jProcesses/OSHI.
- **Java 8 through 1.x.** Modern language/API breaks belong to 2.0.0.
- **Never invent a zero.** Missing data is `null`/empty plus a warning where
  meaningful.
- **Compatibility by default.** 1.x releases are additive; serialized snapshots
  are not a cross-version contract.

## Deliberately out of scope for 1.x

- Process listing, process metrics and process management — use jProcesses or
  OSHI.
- Installed-software inventory — OS/package-manager specific and outside the
  hardware inventory scope.

## Previous milestones

- **v1.2.0** — richer inventory, battery and storage components, ten-component
  snapshots, opt-in TTL cache and typed accessors.
- **v1.1.0** — cache/snapshot infrastructure and typed accessors.
- **v1.0.0** — Java 8 baseline, Maven Central publication and stable API.
- **v0.8** — GPU information, network improvements and jSensors temperatures.
- **v0.7** — temperature sensors and basic display information.
- **v0.3** — BIOS/motherboard information.
- **v0.2** — Java-only implementation and memory information.
