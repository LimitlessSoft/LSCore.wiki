# Build and Release (Internal)

This document covers the LSCore build project, version upgrade tooling, and the release process.

---

## LSCore.Build Project

**Location:** `src/LSCore.Build/LSCore.Build.csproj`

The `LSCore.Build` project is a non-publishable aggregation project. It references every packable project in the LSCore solution, serving two purposes:

1. **Build verification** -- building `LSCore.Build` compiles the entire LSCore ecosystem in one step, catching cross-project compilation errors early.
2. **NuGet pack orchestration** -- the project is configured with `<Configuration>Release</Configuration>` hardcoded in its property group, making it the entry point for producing release-mode builds of all packages.

The project itself contains no source code (no `.cs` files). It is purely a `.csproj` with project references.

### Referenced Projects

The build project references the full set of LSCore packages:

| Area | Projects |
|---|---|
| API Client | `LSCore.ApiClient.Rest`, `LSCore.ApiClient.Rest.DependencyInjection` |
| Authentication | `LSCore.Auth.Key.DependencyInjection`, `LSCore.Auth.Permission.Contracts`, `LSCore.Auth.Permission.DependencyInjection`, `LSCore.Auth.Permission.Domain`, `LSCore.Auth.Role.Contracts`, `LSCore.Auth.Role.DependencyInjection`, `LSCore.Auth.Role.Domain`, `LSCore.Auth.UserPass.Contracts`, `LSCore.Auth.UserPass.DependencyInjection`, `LSCore.Auth.UserPass.Domain` |
| Dependency Injection | `LSCore.DependencyInjection` |
| Exceptions | `LSCore.Exceptions`, `LSCore.Exceptions.DependencyInjection` |
| Logging | `LSCore.Logging` |
| Mapper | `LSCore.Mapper.Contracts`, `LSCore.Mapper.Domain` |
| Repository | `LSCore.Repository.Contracts`, `LSCore.Repository` |
| Sort and Page | `LSCore.SortAndPage.Contracts`, `LSCore.SortAndPage.Domain` |
| Validation | `LSCore.Validation.Contracts`, `LSCore.Validation.Domain` |

When a new LSCore package is created, a corresponding `<ProjectReference>` must be added to `LSCore.Build.csproj`.

---

## Version Upgrade Tooling

**Location:** `tools/version-upgrade/`

A Node.js tool that bumps the `<Version>` element in every `.csproj` file under `src/` and commits the change. All LSCore packages share a single version number.

### Files

| File | Purpose |
|---|---|
| `version-upgrade.js` | Main script. Parses `.csproj` XML, updates `<Version>`, writes files back, then runs the shell script. |
| `version-upgrade.sh` | Post-update shell script. Stages all changes and creates a git commit with the message `"Version upgrade to {version}"`. |
| `version-upgrade.config` | JSON file tracking the current version. Example: `{"currentVersion":"10.0.0"}` |
| `package.json` | Node.js dependencies. Requires `fast-xml-parser` (^4.4.0). |

### How It Works

1. Reads `version-upgrade.config` to determine the current version.
2. Computes the next version:
   - **Patch bump** (default): increments the third segment (`10.0.0` becomes `10.0.1`).
   - **Minor bump** (`--upgrade-minor` flag): increments the second segment and resets patch to zero (`10.0.0` becomes `10.1.0`).
   - **Major bump** (`--upgrade-major` flag): increments the first segment and resets the rest (`10.0.0` becomes `11.0.0`). The major tracks the targeted .NET version, so a major bump is never routine -- see [Major Releases](#major-releases).
3. Recursively finds every `.csproj` file under `src/` in directories starting with `LSCore`.
4. Parses each `.csproj` as XML, sets `Project.PropertyGroup.Version` to the new version, and writes it back.
5. Updates `version-upgrade.config` with the new version.
6. Runs `version-upgrade.sh`, which:
   - Stages all changes under the repository root (`git add ../../.`).
   - Commits with the message `"Version upgrade to {version}"`.

### Running the Tool

```bash
cd tools/version-upgrade

# Install dependencies (first time only)
npm install

# Patch bump (e.g., 10.0.0 -> 10.0.1)
node version-upgrade.js

# Minor bump (e.g., 10.0.0 -> 10.1.0)
node version-upgrade.js --upgrade-minor

# Major bump (e.g., 10.0.0 -> 11.0.0)
node version-upgrade.js --upgrade-major
```

### Version Format

LSCore uses a three-segment version (`major.minor.patch`) for standard releases tracked in `version-upgrade.config`. Hotfix releases add a fourth segment (e.g., `9.1.4.1`) which is applied manually outside this tool.

---

## NuGet Packaging

Each LSCore project is an independent NuGet package. The `.csproj` files include standard NuGet packaging metadata:

```xml
<PropertyGroup>
    <Version>10.0.0</Version>
    <RepositoryUrl>https://github.com/LimitlessSoft/LSCore</RepositoryUrl>
    <PackageLicenseFile>LICENSE</PackageLicenseFile>
    <PackageRequireLicenseAcceptance>True</PackageRequireLicenseAcceptance>
    <PackageReadmeFile>README.md</PackageReadmeFile>
    <Description>Package description here</Description>
</PropertyGroup>
```

Both the `LICENSE` file and `README.md` are included in each package via `<None>` and `<Content>` items with `Pack=True`.

To produce NuGet packages:

```bash
# Pack a single project
dotnet pack src/LSCore.DependencyInjection/LSCore.DependencyInjection.csproj -c Release

# Pack all projects via the build aggregation project
dotnet build src/LSCore.Build/LSCore.Build.csproj
```

---

## Release Process

All 28 published packages share one version number. A release is *getting the version bump onto
`main`* -- publishing is a side effect of that merge, not a separate step.

The repository skill at `.claude/skills/release/` is the executable version of this section; the
steps below are what it automates.

### The branch model

Work lands on `advance/X.Y.Z`, named for the version it will release. That branch is protected by a
ruleset covering `refs/heads/advance/*`, and nobody can bypass it: every change arrives through a
pull request with **Build and test** and **Format** green. That includes the version bump itself.
Creating a new `advance/*` branch is allowed; pushing directly to one is not.

`main` receives only release merges. **Any push to `main` triggers
`.github/workflows/pack-and-publish-nuget.yml`**, which runs 28 independent `dotnet pack` +
`dotnet nuget push --skip-duplicate` jobs against nuget.org. No tag, no manual approval and no
GitHub release gates publishing.

Because `--skip-duplicate` is used, re-pushing an already published version is a harmless no-op.
The practical consequence runs the other way: **if the version bump is missing from the merge, the
release silently publishes nothing new.** Always confirm the bump commit is in the PR.

Work happens in a git worktree, never in the main checkout:

```bash
sh .claude/skills/worktree/scripts/new-worktree.sh feature/<topic>
cd ../lscore-<topic>
```

### Preflight

```bash
bash .claude/skills/release/scripts/preflight.sh advance/X.Y.Z
```

It moves the checkout onto that advance branch and fast-forwards it to `origin` first, so every
check runs against the commit the release will actually contain rather than a stale local copy.
The switch happens only from a clean tree. It then verifies that the solution builds, that the
config version matches the branch name, and that packable projects and publish jobs are still 1:1 --
a project with pack metadata but no workflow job would silently never ship.

### 1. Bump the version

The bumper stages the entire repository (`version-upgrade.sh` runs `git add ../../.`), so the tree
must be clean first or unrelated files ride along in the version commit.

```bash
sh .claude/skills/worktree/scripts/new-worktree.sh feature/version-bump-X.Y.Z
cd ../lscore-version-bump-X.Y.Z
cd tools/version-upgrade && node version-upgrade.js
```

Verify, then land it on the advance branch like any other change:

```bash
git show --stat HEAD                     # only csprojs and the config
gh pr create --base advance/X.Y.Z --head feature/version-bump-X.Y.Z --title "Version upgrade to X.Y.Z"
```

Nothing publishes yet -- this PR targets the advance branch.

### 2. Merge to main

```bash
gh pr create --base main --head advance/X.Y.Z --title "Release X.Y.Z"
```

Merging *this* PR is what publishes. Confirm the bump commit is in it first; the protection on
`advance/*` does not extend to `main`, which takes the release merge directly.

### 3. Watch the publish

28 jobs run in parallel, and a partial failure leaves some packages published and others not.

```bash
gh run list --workflow pack-and-publish-nuget.yml --limit 1
gh run watch <run-id>
```

Re-running failed jobs is safe -- the succeeded ones become no-ops. Note that nuget.org takes a few
minutes to index a new package after the push reports success, so a package missing from the API
immediately afterwards is normal.

### 4. Tag, announce, release

Tags are lightweight and point at the **merge commit on `main`**, not at the bump commit.

```bash
git checkout main && git pull
git tag vX.Y.Z && git push origin vX.Y.Z

bash .claude/skills/release/scripts/release-discussion.sh X.Y.Z
gh release create vX.Y.Z --title "vX.Y.Z" --notes "[Release logs](<URL the script prints>)"
```

See [Release discussions](#release-discussions) for what that script does.

### 5. Open the next advance branch

```bash
git checkout main && git pull
git checkout -b advance/<next> && git push -u origin advance/<next>
bash .claude/skills/release/scripts/release-discussion.sh <next> --preview
```

Contributors branch from here and PR back into it; it is not merged to `main` until its release.
Leave `version-upgrade.config` alone -- it holds the *released* version, and the bumper derives the
next one from it.

---

## Release discussions

Every cycle has a `vX.Y.Z - preview` thread, opened when the advance branch is cut, and a `vX.Y.Z`
announcement at release. Both carry a **`vX.Y.Z` label**, as does every change discussion raised
during the cycle, and the release notes link to the label-filtered view collecting them:

```
https://github.com/LimitlessSoft/LSCore/discussions?discussions_q=label%3A"v10.0.1"
```

```bash
bash .claude/skills/release/scripts/release-discussion.sh 10.0.1 --preview   # cycle opens
bash .claude/skills/release/scripts/release-discussion.sh 10.0.1             # at release
bash .claude/skills/release/scripts/release-discussion.sh 10.0.1 --dry-run   # writes nothing
```

The script creates the label if needed, posts the discussion into the `Releases` category, applies
the label, and prints both URLs. It is idempotent -- an existing label or discussion is reused, never
duplicated -- so re-running after a partial failure is safe. Title matching is case-insensitive,
because earlier cycles were inconsistent (`v9.1.4 - preview` but `v9.1.5 - Preview`).

Change discussions keep the existing workflow labels -- `accepted`, `implemented`, `on hold`,
`wontfix` -- alongside the version label.

### Why labels, not a category per version

Releases 9.1.3 through 9.1.5 each had their own discussion category, nested under a **Releases**
section. That convention was retired in 10.0.1 for two independent reasons:

| | |
|---|---|
| It had a ceiling | a repository may hold at most 25 discussion categories, and 9.1.3 -> 10.0.0 spent four of them |
| It could not be automated | GraphQL exposes eight discussion mutations and none for categories; REST has no `discussions/categories` endpoint; and the Releases sidebar section is UI-only -- `DiscussionCategory` has no group field and no such type exists in the schema |

Labels have neither problem: `createLabel` and `addLabelsToLabelable` exist, `Discussion` implements
`Labelable`, and there is no cap. The old per-version categories were deleted and their discussions
moved into a single permanent `Releases` category, retaining their version labels. v10.0.0 shipped
before this existed and had to have its notes link repaired afterwards, along with 9.1.3 and 9.1.5
once their categories were removed.

The script resolves its target category as `LSCORE_RELEASE_CATEGORY`, then `Releases`, then
`General`, so a release is never blocked on a category that has been renamed or removed.

---

## Hotfix Release

Hotfix versions use a fourth version segment (e.g., `9.1.4.1`). These are applied manually:

1. Create a branch (e.g., `hotfix/9.1.4.1`).
2. Apply the fix.
3. Manually update the `<Version>` in affected `.csproj` files to the hotfix version.
4. Open a PR, merge, pack, and publish.

The `version-upgrade.config` file is **not** updated for hotfix releases -- it continues tracking the three-segment base version.

## Major Releases

The major number tracks the targeted .NET version (`10.x.x` -> `net10.0`), so a major release is a
retarget of the whole solution rather than a bigger bump. `node version-upgrade.js --upgrade-major`
handles the version itself; everything around it has to land first, as ordinary PRs into the
advance branch:

- retarget `<TargetFramework>` in every `.csproj` under `src/` and in `tests/Directory.Build.props`;
- move the `Microsoft.*` packages onto the matching wave and refresh the third-party ones;
- bump `dotnet-version` in every workflow under `.github/workflows/`, and the base image tags in
  the sample app Dockerfiles;
- re-approve `tests/LSCore.Architecture.Tests/ApprovedApi/*.verified.txt` if the framework or a
  dependency moved the public surface;
- call out the consumer-visible breaks in the release notes.

The architecture tests enforce most of this: they fail if a `.csproj` is left on the old framework,
if a runtime-aligned `Microsoft.*` package is off the target major, if a workflow installs the wrong
SDK, or if a sample Dockerfile still names the old base image tag.

Never hand-edit `version-upgrade.config` to fake a major bump -- it corrupts the recorded version
history, and hand-editing the csprojs instead publishes at the wrong version if one is missed.

