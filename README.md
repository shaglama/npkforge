# npkforge

An IDE for Nitpick for the [npkgui](https://github.com/shaglama/npkgui) stack, in [Nitpick](https://github.com/alternative-intelligence-cp/nitpick), without C libraries. It will be a workbench for Nitpick, and a library with its parts: editor, project tree, terminal, documentation, and a view of what has been proven.

**Planned.** Nothing here can be used yet. The [execution order](https://github.com/shaglama/npkgui/blob/main/roadmap/EXECUTION-ORDER.md) shows what comes before it.

## What it will do

- Editing with highlighting, completion and diagnostics from the language server.
- The state of each proof next to the code it is about.
- Builds, tests, git and debugging in one window.
- No browser engine inside.

It is built from [npkgui](https://github.com/shaglama/npkgui), [npkterm](https://github.com/shaglama/npkterm) and [npkdocview](https://github.com/shaglama/npkdocview), and tested with [npktest-ui](https://github.com/shaglama/npktest-ui).

## What's here

| | |
|---|---|
| [Blueprint](research/NPKFORGE-MASTER-BLUEPRINT.md) | The design, the interfaces that others rely on, the work packages and their acceptance tests |
| [Phase 0](roadmap/PHASE0-CHECKLIST.md) | Where to begin |
| `src/seed` | Small programs that pin down the riskiest arithmetic of the plan |

`scripts/verify_seed.sh` builds the seed with `npkc`, runs it at `-O0` and `-O2`, and has NIKOS check it where that is installed. It
needs Linux on x86-64 and LLVM 20.1.8.

## License

Apache-2.0. See [LICENSE](LICENSE).
