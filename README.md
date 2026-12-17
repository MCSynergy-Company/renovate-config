# Repository Dependency Automation (Renovate)

This repository holds the centralized [Renovate](https://docs.renovatebot.com/) preset (`default.json`) shared across `MCSynergy-Company` repositories (`"extends": ["local>MCSynergy-Company/renovate-config"]`).

## Core Guardrails

* **Timezone**: `Europe/Amsterdam`.
* **Supply-Chain Quarantine (`minimumReleaseAge`)**: Standard updates wait **3 days** after release to avoid newly published broken or compromised packages.
* **Automerge**: Disabled (`false`). All PRs go through CI checks and human review.
* **Rate Limits & Dashboard**: `prConcurrentLimit: 4`, `prHourlyLimit: 2`, and `dependencyDashboard: true` keep PR queues manageable.
* **No Semver Range Pinning / No Lockfile Maintenance Noise**: `:pinAllExceptPeerDependencies` and `lockFileMaintenance` are disabled so apps keep clean `^`/`~` ranges in `package.json` while lockfiles, Docker digests, and GitHub Action SHAs stay pinned.

---

## Digest & SHA Pinning

* **Docker Images** (`docker:pinDigests`): Base images are pinned to immutable `@sha256` digests while preserving semantic tags. Untagged or `:latest` images are resolved to explicit version tags.
* **GitHub Actions** (`helpers:pinGitHubActionDigests`): Actions and reusable workflows are pinned to full 40-character commit SHAs with inline version comments (e.g., `# v6.0.2`).

---

## Security Strategy (Immediate Priority)

* **Dual Advisory Sources**: Uses both GitHub Dependabot Alerts (`vulnerabilityAlerts`) and [OSV.dev](https://osv.dev) (`osvVulnerabilityAlerts`).
* **Immediate Bypass**: Vulnerability fixes bypass the 3-day release-age buffer (`minimumReleaseAge: null`) and weekly schedule (`at any time`).
* **Isolation & Clear Titles**: Both `vulnerabilityAlerts` and a trailing `matchJsonata` rule force security updates out of weekly batching (`groupName: null`, `semanticCommitType: "fix"`, `security` label, `prPriority: 10`), so each vulnerable package opens an immediate, clearly named PR (e.g., `fix(deps): update dependency vite to v8.1.7`).

---

## Custom Package Registries

For `.NET / C#` projects, Renovate checks both:
1. **Public**: `https://api.nuget.org/v3/index.json`
2. **Internal**: `https://nuget.riderapp.nl/v3/index.json`

---

## PR Grouping & LTS Rules

### 1. Weekly Non-Major Updates
* **Target**: All `minor`, `patch`, `digest`, and `pinDigest` updates (including `0.x` packages, Docker digests, and GitHub Action SHAs).
* **Schedule**: Batched into a single PR every **Monday before 8:00 AM Amsterdam time**.

### 2. Internal RideR Updates
* **Target**: Internal NuGet packages matching `^MCSynergy\.RideR`.
* **Behavior**: Grouped separately and delivered **immediately** (`at any time`, `minimumReleaseAge: null`).

### 3. .NET 10 LTS Policy
* **Target**: `Microsoft.*`, `System.*`, `Npgsql.EntityFrameworkCore*`, and `mcr.microsoft.com/dotnet/*`.
* **Behavior**: `allowedVersions: "<11.0.0"` blocks non-LTS `.NET 11` (STS) major bumps until the organization upgrades to the next LTS release.

### 4. Grouped Major Updates
* Related ecosystems (`NATS.Client.*`, `Serilog.*`) are grouped into one major PR per family instead of separate PRs per sub-package.