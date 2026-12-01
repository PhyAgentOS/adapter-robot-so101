# SO101

[English](README.md) | [简体中文](README_zh.md)

## Node interfaces and wiring

Run the SO-101 leader and follower with separate configurations. The real recording example connects the leader’s state to the follower through its action input.

| Entry point | Inputs | Outputs | Typical upstream | Typical downstream |
| --- | --- | --- | --- | --- |
| `robots-so101` (leader) | `tick` | `state` | timer | teleop / recorder |
| `robots-so101` (follower) | `tick`, `action` | `state` | teleop / controller | recorder / policy |

Declared commands · [pyproject.toml](pyproject.toml) (`robots-so101`, `robots_so101`)

Port definitions · [driver.py](src/robots_so101/driver.py) · [main.py](src/robots_so101/main.py)

Example connections

- [examples/03_workflows/real_record/real_teleop.yaml](examples/03_workflows/real_record/real_teleop.yaml) — `master_arm/state` → `slave_arm/action`

### Endpoints and Tool bindings

This node has no Forge ToolEndpoint registration. Its Dora ports are the integration surface.

### Version lines

| Branch | Runtime family | Source for this line |
| --- | --- | --- |
| `main` | Forge 2.x | [pyproject.toml](pyproject.toml) · [interface](src/robots_so101/main.py) |
| `stable/1.x` | Forge 1.x | [pyproject.toml](https://github.com/PhyAgentOS/adapter-robot-so101/blob/7f1f2950786ed4d349af12823b3e801eda005d01/pyproject.toml) · [interface](https://github.com/PhyAgentOS/adapter-robot-so101/blob/7f1f2950786ed4d349af12823b3e801eda005d01/src/robots_so101/main.py) |

## BREAKING CHANGE: Forge 2.x / Dora 1.x migration

This migration from Forge 1.x / Dora 0.4.x requires coordinated deployment. Align the Forge packages, Dora CLI/coordinator/daemon, this node and its peer nodes before connecting a dataflow; replacing only one node in a Forge 1.x deployment is unsupported. Rebuild and redeploy executable artifacts with the matching environment. Keep `stable/1.x` for deployments that still use the previous stack.

The validated Python baseline is `forge-msgs==2.1.0`, `Pillow==13.0.0`, `forge-common==2.1.0`, the applicable `forge-robot` / `forge-policy` / `forge-kinematics` / `forge-tool` packages at `2.0.0`, and `dora-rs==1.0.1`. Respect this repository's Python and SDK platform requirements. Forge package families have independent versions. Rust nodes retain the published `forge_msgs` crate `2.0.0` with Dora `1.0.1`; Python Msgs `2.1.0` does not require a nonexistent Rust `2.1.0` release. The `forge_msgs.v1` message namespace remains unchanged.

This notice describes the deployment break from the previous stack; it does not declare hardware, real-model or sustained-run acceptance complete. See [this round's verification report](migration/msgs-2.1.0-report.json) for actual tests and outstanding gates.

SO101 robot assets, a Dora hardware node, serial-port tools and a PyInstaller executable.

## Setup and commands

See [robot description](description.md) and `assets/mjcf/SO101.xml`. Copy `configs/config.example.yaml` to `configs/config.yaml` and set the actual serial port. Configuration precedence is `--config`, `SO101_NODE_CONFIG`, then dataflow `config`/`config_path`.

```bash
uv sync
uv run robots-so101 --config configs/config.yaml
uv run robots-so101 list-devices --json
uv run robots-so101 activate-devices --json
```

`robots-so101` and `robots_so101` are CLI aliases for `robots_so101.main:main`; no subcommand and `run` both start the node. Port tools match `ttyACM*`. JSON uses `ports` with `name`, `address` and `status`; status records whether permissions are already `666`. Activation uses Linux `pkexec` to change permissions temporarily; membership in `dialout` is the persistent alternative. `robots-so101 test --config configs/config.yaml --duration 15` moves the gripper: use only with the correct device and a prepared robot.

## Packaging

```bash
uv sync --extra pyinstaller
./scripts/build_pyinstaller.sh
./dist/robots_so101 --help
```

The `uv_build` module is `robots_so101`. The PyInstaller spec is `scripts/robots_so101.spec`; add genuinely missing runtime imports to `hiddenimports`. Dependencies include Dora, Forge robot/message APIs, `pyserial` and MuJoCo. See [license](LICENSE) and repository notices.

## Entrypoints

- `robots-so101`: `robots_so101.main:main`.
- `robots_so101`: `robots_so101.main:main`.

Use each entrypoint's `--help` to inspect its options. Review the supplied configurations and robot limits before enabling hardware. Existing assets, workflow examples, calibration and device setup details are preserved in the [Chinese guide](README_zh.md) and repository documentation.

## Versioned releases

**Mandatory tag-first release rule:** merge the version/lock change, create an annotated version tag on that reviewed commit, build that exact tag, validate the artifacts, then publish. Moving branch names, untagged commit IDs and replacement of published tags are not release inputs.

| Release line | Source | Node/package version | Runtime |
| --- | --- | --- | --- |
| Forge 1.x | `stable/1.x` | `1.x`, tag `v1.X.Y` | Forge 1.x / Dora 0.4.x |
| Forge 2.x | `main` | `2.x`, tag `v2.X.Y` | Forge 2.x / Dora 1.x |

**Legacy normalization:** nodes previously at 0.x on `stable/1.x` release as **1.0.0**, retaining Forge 1.x / Dora 0.4.x dependencies and runtime behavior. Existing 1.x package versions are retained. Node/package majors now follow the Forge compatibility line; a 0.x tag is rejected.

The default branch uses Forge 2.x / Dora 1.x; Forge 1.x / Dora 0.4.x is maintained on `stable/1.x`.

Run **Build versioned release** from `main` for either line. First merge the version/lock changes into the selected source branch, then create an unused **annotated** tag on that reviewed commit. The tag must match package metadata. Never move existing tags or reuse a published version. Dispatch uses the workflow's reviewed tooling with the exact tagged source, so legacy tags need not contain the new release helper.

```bash
# Replace with an existing, reviewed and unpublished tag matching source metadata.
TAG=v1.X.Y
gh workflow run release.yml --ref main -f release_line=1.x -f tag="$TAG"
TAG=v2.X.Y
gh workflow run release.yml --ref main -f release_line=2.x -f tag="$TAG"
```

The workflow verifies tag type, source commit, branch ancestry, source version and locked Forge/Dora compatibility. It builds source archives and wheel/sdist where supported, checks Python distribution metadata and SHA-256, and creates or attaches to a **draft GitHub Release**. Published releases/assets are not overwritten; review all build results and acceptance evidence before publishing. This workflow does not publish node packages to PyPI.

Set `build_binaries=true` to call the existing Ubuntu 20.04 binary workflow; its existing architecture, CLI and archive checks remain in force. You can also run `build-ubuntu20.yml` directly with `ref`, `version` and `release_line`; `ref` must be an annotated tag, not a moving branch. Binary artifacts are attached only after all selected jobs succeed.

The source archive preserves the tagged tree; external SDKs/submodules, model downloads and site configuration remain separate prerequisites. A dependency or SDK build failure is not successful release acceptance. Build success does not establish single-node or Gateway-chain `dora run`, hardware, real-model, sustained-run or rollback acceptance. Every acceptance chain must include `adapter-forge-gateway` from the same compatibility line. Forge 2.x is a **breaking change**: align Forge libraries, node versions and Dora across the entire deployment; keep 1.x on its maintenance branch.

## Forge 2.x migration

This branch prepares node version `2.0.0` for Dora 1.x, frozen to Dora `1.0.1` for migration validation. It uses the official Forge 2.x distributions; Common is at least `2.1.0`. Regenerated locks and all executable entrypoints are part of the change.

Every change report must list repository, changes and test evidence, including per-node `dora run` records and a chained test containing `adapter-forge-gateway`. Unavailable hardware/model checks remain pending. Source PRs do not publish stable releases or synchronize GitLab; synchronization follows full acceptance.

## Dependency maintenance

The lockfile includes fsspec 2026.6.0 to address PYSEC-2026-4217. This dependency update does not change robot commands or device configuration.
