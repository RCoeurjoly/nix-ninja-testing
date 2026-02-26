# Runbook

## Concepts

- `ninja` = executor of `build.ninja`
- `cmake` / `meson` = generators of Ninja graphs

## Local replacement setup

```sh
export NIX_NINJA="$(nix build --print-out-paths github:pdtpartners/nix-ninja#nix-ninja)"
export PATH="${NIX_NINJA}/bin:${PATH}"
export NINJA="${NIX_NINJA}/bin/nix-ninja"
```

Notes:

- Meson honors `NINJA`.
- CMake often needs `-G Ninja -DCMAKE_MAKE_PROGRAM=${NIX_NINJA}/bin/nix-ninja`.
- For broad nixpkgs sweeps, prefer a wrapper/symlink named `ninja` that points to `nix-ninja` (or overlay replacement of `pkgs.ninja`) to catch call-sites that invoke `ninja` by name.

## A/B loop (per package)

1. Build baseline with stock `ninja`.
2. Build with `nix-ninja` replacement.
3. Compare pass/fail.
4. If mismatch, capture logs and classify failure bucket.

## Output per package

- package name
- build system class (meson/cmake/direct)
- baseline result
- replacement result
- bucket
- minimal repro command
