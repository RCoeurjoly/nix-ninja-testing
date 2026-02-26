# nix-ninja-testing

External compatibility and regression testing for `nix-ninja` as a plug-and-play replacement for `ninja`.

## Mission

Validate that replacing Ninja with `nix-ninja` works across real projects from `nixpkgs`, especially generators that emit Ninja graphs (Meson/CMake) and projects that call Ninja directly.

## Immediate target

- Run an A/B sweep on an initial 10-package set.
- Identify gaps where `baseline (ninja) passes` but `nix-ninja` fails.
- Classify each failure into a feature gap bucket and propose fixes upstream in `nix-ninja`.

## Docs

- [01-goals.md](./01-goals.md)
- [02-test-matrix.md](./02-test-matrix.md)
- [03-package-selection.md](./03-package-selection.md)
- [04-runbook.md](./04-runbook.md)
- [05-results-template.md](./05-results-template.md)
