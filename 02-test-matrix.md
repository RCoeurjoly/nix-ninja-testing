# Test Matrix

## Why A/B

Only count regressions where:

1. Baseline (`ninja`) succeeds, and
2. Replacement (`nix-ninja`) fails.

This avoids chasing package-local breakage unrelated to `nix-ninja`.

## Build-system matrix

- Meson-generated Ninja builds
- CMake-generated Ninja builds
- Direct/custom Ninja builds

## Expected failure buckets

- `phony`
- `depfile`
- command/path normalization
- tool invocation parity (`ninja -t ...` behavior)
- environment/toolchain assumptions
- unsupported edge behavior in generated Ninja rules
