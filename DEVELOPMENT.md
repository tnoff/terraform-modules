# Development

Setup, conventions, and workflows for developing the modules in this
repository. User-facing module documentation is in [README.md](README.md);
non-obvious internals are in [AGENTS.md](AGENTS.md).

## Prerequisites

- **Terraform** ≥ 1.9
- **Docker** — every pre-commit hook runs inside a pinned container, so
  Docker must be running before `git commit`
- **pre-commit** — `pip install pre-commit` (any Python ≥ 3.10)

## One-time setup

```bash
pre-commit install
```

This installs the git hook that runs `terraform fmt` and per-provider
`terraform-docs` on every commit.

## Pre-commit hooks

Configured in [.pre-commit-config.yaml](https://github.com/tnoff/terraform-modules/blob/main/.pre-commit-config.yaml). Each
hook uses `pass_filenames: false` and operates on a whole provider
directory:

| Hook | What it does |
|---|---|
| `terraform-fmt` | Runs `terraform fmt -recursive` across the whole repo |
| `terraform-docs-cloudflare` | Regenerates `cloudflare/**/terraform.md` |
| `terraform-docs-discord` | Regenerates `discord/**/terraform.md` |
| `terraform-docs-github` | Regenerates `github/**/terraform.md` |
| `terraform-docs-gitlab` | Regenerates `gitlab/**/terraform.md` |
| `terraform-docs-kubernetes` | Regenerates `kubernetes/**/terraform.md` |
| `terraform-docs-oci` | Regenerates `oci/**/terraform.md` |

Run all hooks manually:

```bash
pre-commit run --all-files
```

Run one hook:

```bash
pre-commit run terraform-docs-oci --all-files
```

## Formatting

`terraform-fmt` runs automatically on commit. To format manually:

```bash
docker run --rm -v "$(pwd):/workspace" -w /workspace \
  hashicorp/terraform:1.11 fmt -write=true -recursive
```

## Documentation

Every module has an auto-generated `terraform.md`. **Never edit it by
hand** — the pre-commit hook will overwrite changes.

Regenerate all docs without committing:

```bash
for provider in cloudflare discord github gitlab kubernetes oci; do
  docker run --rm -v "$(pwd):/workspace" -w /workspace \
    quay.io/terraform-docs/terraform-docs:0.20.0 ${provider}/
done
```

Regenerate one provider:

```bash
docker run --rm -v "$(pwd):/workspace" -w /workspace \
  quay.io/terraform-docs/terraform-docs:0.20.0 oci/
```

### Why lockfile is disabled in terraform-docs

`.terraform.lock.hcl` is gitignored. Reading it during doc generation
(where it exists locally but not in CI) produced inconsistent
provider-version output. Each provider's `.terraform-docs.yml` sets
`lockfile: false` so docs only reflect `required_providers` constraints,
not the resolved lock.

## Validating that docs are up to date

The repo ships a helper script that re-runs `terraform-docs` and fails
if the working tree changed afterward — useful for CI checks:

```bash
./.pre-commit-scripts/check-terraform-docs.sh <provider-dir>
```

## Renovate regenerates the docs for you

Dependency PRs keep their own docs current. `renovate.json` registers
`ci/renovate-terraform-docs.sh` as a `postUpgradeTasks` command, so
Renovate re-runs the generator on its branch and folds any `terraform.md`
change into the same commit as the bump.

This is not a nicety. Each module's Providers table renders the version
*constraint* out of its `provider.tf`, so a plain constraint bump
(`~> 8.0` -> `~> 9.0`) stales the docs in every module using that
provider while touching no variable, output or resource — 13 modules at
once in #50. Renovate has no way to infer that; only re-running
`terraform-docs` fixes it.

Two things about that script are worth knowing before editing it:

* It downloads the `terraform-docs` binary instead of running the
  `quay.io/terraform-docs/terraform-docs` image that CI and the
  pre-commit hooks use. It executes *inside* the Renovate container,
  which has no Docker socket mounted, so `docker run` is not available
  to it. Same generator, different delivery.
* Its pinned version has to match every other terraform-docs pin in the
  repo, because satisfying the CI job is the entire point and the output
  changes between minor versions. `ci/check-terraform-docs-pins.sh`
  enforces this — see below.

The command string in `renovate.json` must also match the allowlist
regex in the shared `renovate.yml` workflow byte for byte. Renovate
refuses to run `postUpgradeTasks` shell unless the *self-hosted* config
allowlists it; a repo cannot authorize its own commands.

## Keeping the terraform-docs version in sync

terraform-docs output changes between minor versions, so every pin in this
repo has to name the same one. When they disagree, the tool that generates
a `terraform.md` and the tool that checks it are different programs, and
you get a PR that fails `terraform-docs (<provider>)` on a file you just
regenerated. That is not hypothetical: `.pre-commit-config.yaml` sat on
0.19.0 while CI used 0.20.0, so `pre-commit run --all-files` could produce
docs CI would reject.

`ci/check-terraform-docs-pins.sh` enforces it, and runs in CI as the
`Secrets, contracts and pins` job. It asserts that:

* every pin found anywhere in the repo names the same version — image pins,
  the download script's `TERRAFORM_DOCS_VERSION`, and the release URLs;
* the files that must carry a pin still do, so one cannot quietly vanish;
* the checksums in `ci/renovate-terraform-docs.sh` are the ones the release
  actually publishes for that version.

**To bump the version**, change it everywhere and run the check — it prints
the expected checksums when they are stale, so paste those in:

```bash
./ci/check-terraform-docs-pins.sh
```

The pins currently live in `.github/workflows/ci.yml`,
`.pre-commit-config.yaml` (six hooks), `.pre-commit-scripts/check-terraform-docs.sh`,
`ci/renovate-terraform-docs.sh`, and the examples in this
file and `AGENTS.md`. Do not hand-maintain that list — the check discovers
them.

Renovate deliberately does *not* bump these automatically. It would move the
image pins without touching the checksums beside them, and every such PR
would fail this check until a human fixed it by hand. Bumping terraform-docs
is a manual, deliberate act.

## Adding a new module

1. Create the directory under the appropriate provider:

   ```
   <provider>/<module>/
   ├── main.tf
   ├── variables.tf
   ├── outputs.tf
   └── provider.tf
   ```

2. Follow the conventions in [AGENTS.md](AGENTS.md): primary resource
   named `this`, `*_ocid` suffixes for OCI identifiers, `display_name` for
   OCI resource names, `freeform_tags` for tagging.

3. Run `pre-commit run --all-files`. The provider-level `terraform.md`
   regenerates and picks up your new module automatically.

4. Add the module to the provider table in [README.md](README.md).

## Adding a new provider

1. Create the provider directory (e.g. `aws/`) with at least one module.
2. Append a new hook to `.pre-commit-config.yaml`, mirroring the
   existing entries:

   ```yaml
   - id: terraform-docs
     name: terraform-docs-aws
     language: docker_image
     entry: quay.io/terraform-docs/terraform-docs:0.20.0
     args: ["aws/"]
     pass_filenames: false
   ```

3. Add the directory to the provider list in the `terraform-docs and Checkov` job of
   [.github/workflows/ci.yml](https://github.com/tnoff/terraform-modules/blob/main/.github/workflows/ci.yml), which lists the
   provider directories literally. `ci/renovate-terraform-docs.sh` works
   its own list out from the tree and needs no change.
4. Add a row to the provider table in [README.md](README.md).

## Validating `github/repo` needs the patched github provider

`github/repo` manages the fork-PR contributor approval policy with
`github_actions_repository_fork_pr_contributor_approval`, which the registry's
`integrations/github` (v6.13.0) does not have. It comes from
[`tnoff/terraform-provider-github`](https://github.com/tnoff/terraform-provider-github)
(upstream [#3446](https://github.com/integrations/terraform-provider-github/pull/3446)),
installed under the same `integrations/github` address. Against the registry
provider, `terraform validate` fails with `Invalid resource type`. CI installs the
fork's latest release before validating; to do the same locally:

```bash
export TF_CLI_CONFIG_FILE="$(ci/install-fork-provider.sh)"   # needs `gh auth login`
cd github/repo && terraform init -backend=false && terraform validate
```

`gh` older than 2.49 has no `gh attestation`; the script says so and accepts
`PROVIDER_MIRROR_NO_ATTESTATION=1` (checksum only). Remove the script and this
section once an upstream release has the resource.

## Workflows

Three files in `.github/workflows/`, plus the fleet failure notifier:

* `ci.yml` runs on pull requests. `CI result` is the one context the branch ruleset requires. A PR that changes
  only documentation (the README, DEVELOPMENT, AGENTS and CONTRIBUTING pages, `docs/`, `oci/docs/`,
  `mkdocs.yml`, `catalog-info.yaml`) runs just the secret scan; anything else, including a regenerated `terraform.md`, also runs
  `Terraform fmt and validate`, `terraform-docs and Checkov` and the pins check, and a change under `.github/` adds
  the workflow contracts check. `fmt and validate` stays a job of its own because `terraform init` writes a lock
  file, and once one exists terraform-docs renders the resolved provider version instead of the constraint.
* `cd.yml` runs on pushes to `main`: it asks fleet-mirror to mirror the repo and publishes these docs to Backstage
  TechDocs when the docs sources changed. There are no releases; the modules are consumed by git ref.
* `scheduled.yml` runs weekly, and by hand from the Actions tab: Renovate and stale-branch pruning. A manual run
  does Renovate only, unless you tick branch cleanup.
