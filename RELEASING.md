# Releasing Rust binaries across platforms

All Rust binaries in `hongkongkiwi-ai-lab` use one shared reusable workflow:

`hongkongkiwi-ai-lab/.github/.github/workflows/release-rust.yml@main`

Each repo has a thin `.github/workflows/release.yml` caller. On a `v*` tag (or manual `workflow_dispatch` with an existing tag), it:

1. Verifies the tag matches the crate's `Cargo.toml` version (configurable) and computes binaries/artifact name.
2. Builds four jobs covering five targets:
   - Linux x86_64 + Linux arm64 (native runners; default static **musl**, or **gnu** when `linux-libc: gnu`)
   - macOS arm64 + x86_64 in **one** `macos-latest` job (cross-compiles x86_64; saves runner startup/cache)
   - Windows x86_64
3. Packages tar.gz archives with binaries + LICENSE/README/SKILL when present, smoke-tests the native binary (`--version`/`--help`), and uploads short-retention artifacts.
4. A single release job compares checksums, builds notes from `CHANGELOG.md` (or fallback), includes dynamic install instructions (`scripts/install.sh` / `SKILL.md`), and creates/updates the GitHub Release with `SHA256SUMS`.

Minute-saving choices: release-only trigger, per-target cargo cache, combined macOS targets on one runner, `--release --bins` only, incremental off, symbols stripped, fail-fast build matrix, one release job (no per-platform API calls), and signed `[skip ci]` rollout commits.

## Caller example

```yaml
name: Release

on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      tag:
        description: "Release tag to publish, e.g. v0.1.0"
        required: true
        type: string
      publish:
        description: "Publish/update the GitHub Release"
        required: false
        type: boolean
        default: true

permissions:
  contents: read

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: true

jobs:
  release:
    uses: hongkongkiwi-ai-lab/.github/.github/workflows/release-rust.yml@main
    with:
      tag: ${{ github.event_name == 'workflow_dispatch' && inputs.tag || github.ref_name }}
      package-dir: .
      artifact-name: my-binary
      linux-libc: musl
      publish: ${{ github.event_name != 'workflow_dispatch' || inputs.publish }}
    permissions:
      contents: write
```

### Inputs

| Input | Default | Purpose |
|---|---|---|
| `tag` | required | Existing tag; tag must match `v<Cargo.toml version>` unless `verify-version: false` |
| `package-dir` | `.` | Directory containing the crate `Cargo.toml` (for monorepos e.g. `packages/proxy`, `rust`) |
| `package` | empty | Cargo package name (for workspace members) |
| `artifact-name` | single bin name or package name | Archive base name; also preferred smoke-test binary if it is a bin |
| `linux-libc` | `musl` | `musl` (static, rustls crates) or `gnu` (native-tls/OpenSSL crates) |
| `verify-version` | `true` | Enforce tag == `v<version>` |
| `verify-changelog` | `false` | Require a `CHANGELOG.md` section for the version |
| `publish` | `true` | Set `false` for a build-only dry run (no release changes) |
| `smoke-test` | `true` | Run native binary with `--version`/`--help` |
| `retention-days` | `1` | Artifact retention between build and release |

## Dry-run / troubleshooting

```sh
gh workflow run release.yml -R hongkongkiwi-ai-lab/<repo> --ref main -f tag=v0.1.0 -f publish=false
```

Protected skill repos require PRs (signed commits + required checks); use a branch + PR instead of pushing to `main` directly.

### Linux libc choices in the org

- `musl`: most skills/MCPs and pure-rustls crates (`no-shameless-promotion`, `commandcode-fleet`, `zcode-smart-proxy` Rust, `hongkong-mcp`, and `hongkong-retail-mcp` except `crates/wsd`).
- `gnu`: `cookie-bridge`, `codex-as-api` (native-tls), `hongkong-retail-mcp` (`crates/wsd`, native-tls).

## Public agent skills

Use the [public skill catalog](SKILLS.md) and keep each skill in a single source directory. For new skills, prefer `skills/<name>/SKILL.md`. Existing root and `.agents/skills/<name>` layouts are supported. Quote YAML descriptions containing colons. Document any separate CLI installation in the skill and README.

To include a standalone archive, add a sibling job to the Rust release caller and make the release job depend on it with `needs: skill`. Preserve any existing dependencies. Use the same tag input for both jobs. For example, a tag push can use the following job.

```yaml
  skill:
    uses: hongkongkiwi-ai-lab/.github/.github/workflows/package-skill.yml@main
    with:
      skill: example
      directory: skills/example
      ref: ${{ github.ref_name }}
```

The job only runs in public repositories. It packages the instructions, license and optional scripts, references and assets. It verifies a local installation in an isolated directory with telemetry disabled. Review the archive contents before release, especially when packaging a root skill. The Rust publisher includes the archive in SHA256SUMS. Avoid adding a second packaging job if one already exists.

After merging, verify a real installation from the public default branch and compare the installed SKILL.md with the source. Check the directory page before announcing a listing. Skills.sh discovers public installs, while SkillsMP indexes GitHub independently. Neither service guarantees immediate indexing.
