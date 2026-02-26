# Package Selection

## Initial set: 10 packages

Choose breadth over pure size.

- 4 Meson packages: small, medium, large, unusual/custom
- 4 CMake packages: small, medium, large, unusual/custom
- 2 direct/custom Ninja packages

## Candidate ranking signal

Use closure size as a practical "size" proxy:

```sh
nix path-info -rsS nixpkgs#<pkg>
```

## Selection rules

- Prefer stable packages with clear maintainers and reproducible builds.
- Avoid packages already known to be broken on baseline.
- Keep at least one package in each group that uses custom targets/aliases.
