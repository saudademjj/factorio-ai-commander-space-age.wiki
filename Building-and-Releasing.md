## Building from source

You need the stable Rust toolchain, CMake and a C++ compiler (for the bundled HiGHS solver).

```bash
cd rust
cargo build --release --locked --bins
cargo test --locked --all-targets
target/release/fai check-mod
```

On Windows use `pwsh -NoProfile -File rust/scripts/cargo.ps1 build --release --locked --bins`. It picks the MSVC
or GNU toolchain and links the C runtime statically.

The full guide, including COPT and running against a test copy of a save, is
[docs/BUILDING.md](https://github.com/saudademjj/factorio-ai-commander-space-age/blob/main/docs/BUILDING.md).

## Packages

| Command | Output |
|---|---|
| `fai pack-mod --out dist` | `factorio_ai_bridge_<mod version>.zip` in the official mod format |
| `fai pack-windows --out dist` | `factorio-ai-commander-space-age-<version>-windows-x64.zip` and its `.sha256` |
| `fai pack-release --out dist --windows-package <zip>` | `factorio-ai-commander-space-age-<version>-full.zip`, the source with an optional Windows package |

The program packages carry the version in `rust/Cargo.toml`. The mod zip carries the version in
`mod/factorio_ai_bridge/info.json`. The two are versioned separately.

## Continuous integration

Every push to `main` and every pull request runs [CI](https://github.com/saudademjj/factorio-ai-commander-space-age/actions/workflows/ci.yml):

- **Linux:** build, all tests, `fai check-mod`.
- **Windows:** release build, all tests, `check-mod`, then `pack-mod`, `pack-windows` and `pack-release`. The
  packages are kept as the `windows-packages` artifact of the run.

Cargo downloads and build output are cached per compiler version and `Cargo.lock`.

## Cutting a release

1. Set the new version in `rust/Cargo.toml` and run a build so `Cargo.lock` follows.
2. Move the entries under `## [Unreleased]` in `CHANGELOG.md` into a new `## [<version>] - <date>` section and add
   its link at the bottom.
3. Merge to `main` and wait for CI to pass.
4. Tag and push:

   ```bash
   git tag v<version>
   git push origin v<version>
   ```

The [release workflow](https://github.com/saudademjj/factorio-ai-commander-space-age/actions/workflows/release.yml)
checks that the tag matches `rust/Cargo.toml`, builds on Windows, and publishes a GitHub release with the Windows
package, the mod zip, their `.sha256` files and the changelog section as notes.
