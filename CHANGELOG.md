# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.1] 2026-12-01

### Compatibility

- Builds now require Rust 1.95 or newer.

### Changed
- Refresh Rust dependencies to latest compatible stable versions (including `kube` 5.2.0, `k8s-openapi` 0.29.0 with `v1_33`, `similar` 3.2.1, `toml` 1.2.3, and updated `tokio`/`rustls` lockfile dependencies).

## [0.9.0] 2026-10-06

### Added
- Apply now shows the live pod and log dashboard during interactive rollouts and configuration restarts, including Helm upgrades, before committing selected changes.

## [0.8.1] 2026-10-06

### Fixed
- Helm apply discovery now warns and skips unsupported or invalid Applications instead of blocking other applicable changes.

## [0.8.0] 2026-10-06

### Added
- Extended `davit apply` to Helm values and chart YAML, with rendered diffs, grouped upgrades from selected changes, and optional dependent workload restarts.

## [0.7.0] 2026-10-06

### Added
- Added `davit apply` for manually edited manifests, with multiple file selection, keyboard diff preview, ordered application, optional dependent workload restarts, and targeted Git commits.

## [0.6.2] 2026-10-05

### Fixed
- Helm discovery and tag updates now support full `repository:tag` image values, preferring the application image over sidecars.

## [0.6.1] 2026-10-01

### Fixed
- Direct Helm releases now commit and push values only after successful rollout, restore local values on upgrade failure, show live rollout logs while waiting with automatic rollback enabled, and retain commit-before-sync for ArgoCD.

## [0.6.0] 2026-09-25

### Added
- Added optional per-environment annotated release tags with configurable date formats and automatic increments for names already present locally or on the remote.

## [0.5.0] 2026-09-24

### Added
- Added per-source Helm, ArgoCD, and manifest deployment drivers so one environment can aggregate repositories during migration, with Application discovery, values updates, chart validation/rendering, rendered cluster diffs, exact-revision sync, and rollout monitoring.

### Changed
- Helm-backed releases now commit and push their desired state before deployment, while existing manifest environments retain their previous workflow by default.
- Source refresh now always attempts a fast-forward pull even with local changes, aborting visibly on conflicts or divergence instead of silently reading stale files.

## [0.4.1] 2026-09-19

### Added
- Added `davit --version`.

### Fixed
- `list services` no longer pads every row to the width of the longest fully-qualified service name, which made the listing unreadable on environments with many services. Names past the cap overflow their own row instead, and are never truncated.
- Non-interactive errors now read "Cannot ask for an image tag" rather than "a image tag".

## [0.4.0] 2026-09-19

### Added
- Added a global `--non-interactive` flag, also inferred when stdin is not a terminal, that never prompts and instead fails naming the decision it could not ask and the valid values to supply. Ambiguous `--service`, `--env` and `--tag` values now list their candidates instead of surfacing `The input device is not a TTY`.
- Added `davit list envs` and `davit list services`, so the exact values accepted by `--env` and `--service` can be discovered instead of guessed. Services are now listed in a stable order.
- Added `deploy --namespace`, matching the option `info` already had, so a service name declared in several namespaces can be selected without passing a rendered display name. `--namespace -` selects the manifests that declare no namespace, mirroring the `-` shown in the listing, and a listed name can be passed with or without its namespace suffix.
- Added `deploy --confirm-env <NAME>`, the explicit opt-in that replaces the typed confirmation when deploying to a protected environment without a terminal.
- Added `--no-fetch` to `deploy`, `info` and `list services`, so a query can read the manifests as they are on disk instead of running `git pull` across every configured YAML source first.

### Changed
- YAML sources with uncommitted changes are no longer pulled: the refresh reports them as skipped and leaves the working copy alone, instead of turning a read into a merge.
- Added a pre-apply remote alignment check during `deploy` using `kubectl diff`, warning with the live diff and asking for confirmation before continuing when the selected manifest has drifted from the cluster.

### Fixed
- `deploy --dry-run` no longer reaches any interactive prompt: the protected-environment confirmation, the diff approval, the rollout dashboard and the commit confirmation are all skipped, so a dry run now completes without a terminal.

## [0.3.0] 2026-06-17

### Changed
- Added validation for provided deploy tags against the registry tag list, including a `--wait-for-tag <tag>` mode with cleaner live status feedback that now avoids wrapping on narrow terminals while polling for the exact tag before continuing.
- Updated multi-repo YAML source refresh to run `git pull` in parallel batches of up to five repositories while keeping each repository's output grouped and ordered.
- Added `deploy --auto-continue` and `deploy --auto-apply` modes to continue automatically through rollout and Git steps, with `--auto-apply` also skipping the diff confirmation prompt after showing the pending change.
- Added rollout completion detection to the post-release dashboard and a confirmation modal to either continue to the next step or keep monitoring.
- Adjusted the post-release log dashboard so the pod status panel grows with the number of pods while keeping consistent minimum and maximum heights.

## [0.2.2] 2026-06-16

### Changed
- Reduced dashboard log rendering jitter by batching updates more efficiently and avoiding unnecessary redraws.
- Updated dashboard log panes to render like `kubectl logs`, with the newest lines appearing at the bottom.

## [0.2.1] 2026-06-15

### Changed
- Improved dashboard responsiveness so quitting with `q` stays immediate even when Kubernetes pod refreshes are slow.

## [0.2.0] 2026-06-11

### Changed
- Added support for named `env_yaml_dir_extra` YAML sources, with tolerant `git pull` across all configured sources and source-aware Git/file display behavior for multi-repo environments.
- Updated `davit info` to run `git pull` before loading services and to show a YAML vs cluster image comparison, highlighting version drift when present.

## [0.1.3] 2026-03-26

## [0.1.2] 2026-03-26

## [0.1.1] 2026-03-26

### Added
- Added `davit info` command to inspect deployed services: shows workload status, current image, last release commit (from git), labels/annotations, pod details, resources, and recent events.
- Added `--namespace` flag to `info` command for filtering services by Kubernetes namespace.
- Added `kind` field to `ServiceSource` for workload-type-aware K8s API queries.
- Added `Git::last_commit_for_file()` to retrieve the last commit that modified a specific file.
- Added Arch Linux AUR packaging files in `packaging/arch`.
- Refactored `repo_root` to `env_yaml_dir` in configuration for better clarity.
- Improved Git repository detection to correctly identify repositories when operating from subdirectories.
- Integrated an automatic `git pull` as the first step of the deployment process, with a user prompt on failure.
- Implemented a commit recap and confirmation prompt before pushing deployment changes to Git.
- Added a `--dry-run` flag to the `deploy` command to preview actions without executing them.
- Improved microservice disambiguation in selection menu (showing namespace and relative path for duplicates).
- Initial project structure.
- Requirements document (`docs/REQUIREMENTS.md`).
- Project documentation: `README.md`, `CHANGELOG.md`, and `AGENT.md`.
- Coding standards and best practices guidelines.
- Versioning strategy definition (Trunk-based development).
