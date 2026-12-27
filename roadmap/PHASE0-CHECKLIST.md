Model: Neon
Date: 2026-12-27

# `shaglama/nitpick-ide` Phase-0 Bootstrap Checklist

- **Upstream Repository**: `https://github.com/shaglama/nitpick-ide` (skeleton commit `9c67a7edb24d30b30dd58d38507e67157bf25928`)
- **Ecosystem Build Tier**: `Tier 5` (Linux-only)
- **Scope**: `40` Work Packages | `17` Frozen Interface Ports | `33` Acceptance Gates
- **Toolchain prerequisites**: `12` items (`EXT-IDE-01..12`, blueprint section 1.1); `WP-IDE-20` and `WP-IDE-29` are deferred behind them

## Included Blueprints
- `research/NITPICK-IDE-MASTER-BLUEPRINT.md`

## Phase-0 Seeds

Each seed compiles with `npkc --extra-picky=no-wildx`, links and exits `0` at `-O0` and `-O2`. A NIKOS pass covers the calls the seed's harness makes with its fixed arguments; it does not cover every input or Nitpick's own traps (`IntOverflow`, `ShiftRange`, ...). See the header of `scripts/verify_seed.sh`.

- `src/seed/nitpick_ide_seed.npk`: NIKOS `0` errors, `0` warnings (`47` checks: `35` `Ok`, `12` `Unreachable`)

## Quick Verification Command
```bash
./scripts/verify_seed.sh                  # skips NIKOS, out loud, when it is not installed
./scripts/verify_seed.sh --require-nikos  # CI and before landing
```
