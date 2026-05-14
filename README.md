# Reusable workflows

[![Workflow lint](https://github.com/EmilVorre/reuseable-workflows/actions/workflows/actionlint.yml/badge.svg)](https://github.com/EmilVorre/reuseable-workflows/actions/workflows/actionlint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Consumer ref](https://img.shields.io/static/v1?label=consumers&message=%40v1&logo=github&color=blue)](https://github.com/EmilVorre/reuseable-workflows/tree/v1)

This repository hosts **GitHub Actions reusable workflows** you can call from your own repos with [`workflow_call`](https://docs.github.com/en/actions/using-workflows/reusing-workflows). Workflows cover common CI steps (lint, build, test, package to containers) for several language stacks, plus Kubernetes deploy helpers.

Examples live under [`ci-example-workflows/`](ci-example-workflows/); each file is a copy-paste-ready caller workflow that composes the reusable jobs.

## Usage

Reference a workflow by repo path and **pin a git ref** (tag or SHA). All examples use the floating major tag **`@v1`**:

```yaml
jobs:
  lint:
    uses: EmilVorre/reuseable-workflows/.github/workflows/go-lint.yml@v1
    with:
      go-version: "1.26.2"
```

If that ref does not exist on this repository, GitHub reports **“ref not found”** and the job fails immediately—so consumers should verify the tag (see [Versioning](#versioning-and-release-policy)).

Grant permissions in the **caller** workflow when reusable workflows need them (for example `packages: write` for GHCR pushes). Each reusable workflow’s YAML describes what it expects.

## Available workflows

Workflow files live in [`.github/workflows/`](.github/workflows/). Naming pattern: `<stack>-<phase>.yml`.

| Stack | Lint | Build | Test | Package |
| ----- | ---- | ----- | ---- | ------- |
| Go | `go-lint.yml` | `go-build.yml` | `go-test.yml` | `go-package.yml` |
| Rust | `rust-lint.yml` | `rust-build.yml` | `rust-test.yml` | `rust-package.yml` |
| Python | `python-lint.yml` | `python-build.yml` | `python-test.yml` | `python-package.yml` |
| JavaScript | `js-lint.yml` | `js-build.yml` | `js-test.yml` | `js-package.yml` |
| TypeScript | `ts-lint.yml` | `ts-build.yml` | `ts-test.yml` | `ts-package.yml` |
| Java | `java-lint.yml` | `java-build.yml` | `java-test.yml` | `java-package.yml` |
| C# | `csharp-lint.yml` | `csharp-build.yml` | `csharp-test.yml` | `csharp-package.yml` |
| C | `c-lint.yml` | `c-build.yml` | `c-test.yml` | `c-package.yml` |
| C++ | `cpp-lint.yml` | `cpp-build.yml` | `cpp-test.yml` | `cpp-package.yml` |

Other callable workflows:

| Workflow | Purpose |
| -------- | ------- |
| [`k8s-deploy.yml`](.github/workflows/k8s-deploy.yml) | Roll out an image on a Kubernetes deployment (`kubectl set image` + rollout wait). Accepts a full image ref **or** GHCR digest + image name (see workflow inputs). |

Repo maintenance:

| Workflow | Purpose |
| -------- | ------- |
| [`actionlint.yml`](.github/workflows/actionlint.yml) | Static checks on workflow YAML under `.github/workflows/` and `ci-example-workflows/` ([actionlint](https://github.com/rhysd/actionlint)). |

## Examples

The [`ci-example-workflows/`](ci-example-workflows/) directory contains full CI pipelines (PR vs `main` branching, optional packaging) wired to **`@v1`**. Use them as templates when adopting this repo.

## Versioning and release policy

Consumers should pin **`@v1`** (or a specific semver tag or commit SHA for maximum reproducibility).

### Requirement: `v1` must exist

Example call sites resolve paths such as:

`uses: EmilVorre/reuseable-workflows/.github/workflows/go-lint.yml@v1`

**GitHub resolves the ref (`v1`) on this repository.** If no matching tag exists, workflows fail with **ref not found**.

### Maintainers: tagging workflow

**Initial / one-off:** create and push the floating major tag:

```bash
git tag v1
git push origin v1
```

**Going forward**, either:

1. **Floating major (recommended for `@v1` consumers):** tag each release with an immutable version, then move `v1` to that commit so existing `@v1` callers pick up compatible updates.

   ```bash
   git tag v1.2.0
   git tag -f v1        # move floating major to current HEAD (or to v1.2.0)
   git push origin v1.2.0
   git push origin v1 --force
   ```

2. **Immutable only:** publish only `v1.x.y` tags and document that callers must bump the tag explicitly when they want updates.

Breaking changes should coincide with a **new major tag** (for example `v2`) rather than silently breaking `@v1`.

### Acceptance checklist for releases

- [ ] The **`v1`** tag exists on GitHub and points at the intended stable commit.
- [ ] Example workflows under [`ci-example-workflows/`](ci-example-workflows/) reference **`@v1`** and validate successfully when copied into a consumer repo (or run via Actionlint / Actions).

## License

This project is licensed under the [MIT License](LICENSE).
