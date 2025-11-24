# Development and Release Strategy

## Overview

This project uses **Release Flow**, a Git branching strategy optimized for continuous delivery with stable release branches.  
Automatic versioning is performed using the [MinVer](https://github.com/adamralph/minver) tool.  
More information about the "Release Flow" strategy can be found here:

- http://releaseflow.org/
- https://devblogs.microsoft.com/devops/release-flow-how-we-do-branching-on-the-vsts-team/

## Key Principles

### Branching Model
- **`main`** - Active development branch (unstable)
- **`release/x.y`** - Long-lived release branches (stable)
- **Feature branches** - Short-lived, merged to `main`
- **Hotfix branches** - Short-lived, merged to release branches

### Versioning Strategy
- **Automatic** - Version calculated from Git tags using MinVer
- **Semantic Versioning** - Follows SemVer 2.0 (MAJOR.MINOR.PATCH)
- **Git-based** - Single source of truth (no manual version management)

### Publishing Strategy
- **Preview builds** (`1.2.3-preview.5`) → Azure Artifacts only
- **Stable releases** (`1.2.3`) → Azure Artifacts + NuGet.org

---

## Branch Structure

```text
main (development - unstable)
├─ feature/feature-1
├─ feature/feature-2
└─ bugfix/fix-bug-1

release/1.0 (production 1.0.x - stable)
├─ v1.0.0 (tag)
├─ v1.0.1 (tag - hotfix)
└─ v1.0.2 (tag - hotfix)

release/1.1 (production 1.1.x - stable)
├─ v1.1.0 (tag)
└─ v1.1.1 (tag - hotfix)

release/2.0 (production 2.0.x - stable)
└─ v2.0.0 (tag)
```

### Branch Characteristics

| Branch | Lifespan | Purpose | Stability |
|--------|----------|---------|-----------|
| `main` | Permanent | Active development | Unstable |
| `release/x.y` | Long-lived | Stable production releases | Stable |
| `feature/*` | Short-lived | New features | Development |
| `hotfix/*` | Short-lived | Critical bug fixes | Patch |

---

## Development Workflow

### 1. Feature Development

**Scenario:** Adding a new feature

Create feature branch from main

```bash
git checkout main
git pull origin main
git checkout -b feature/feature-1
```

Develop and commit

```bash
git add .
git commit -m "Feature development"
git commit -m "Add tests"
git commit -m "Update documentation"
```

Push and create Pull Request
```bash
git push origin feature/feature-1
```

**CI/CD Behavior:**
- Pipeline builds and tests on every push
- Version: `1.1.0-preview.42` (pre-release)
- Publishes to: **Azure Artifacts only**

**Pull Request Review:**
1. Code review by team members
2. All tests must pass
3. Code coverage maintained
4. Documentation updated

**After Merge:**

Feature merged to main via PR  
Delete feature branch

```bash
git branch -d feature/feature-1
git push origin --delete feature/feature-1
```


### 2. Working on Main

**Commits on main** automatically:
- Increment version: `1.1.0-preview.{commits-since-tag}`
- Publish to Azure Artifacts (preview packages)
- Available for internal testing

---

## Release Process

### Creating a New Release

**Scenario:** Releasing version 1.1.0

#### Step 1: Prepare Release Branch

Ensure main is up to date
```bash
git checkout main
git pull origin main
```

Create release branch
```bash
git checkout -b release/1.1
git push origin release/1.1
```

#### Step 2: Tag the Release

Stay on release branch

```bash
git checkout release/1.1
```

Create version tag (MinVer will use this)

```bash
git tag v1.1.0 -m "Release 1.1.0: Add new feature"
git push origin v1.1.0
```

#### Step 3: Automated Publishing

**Pipeline automatically:**
1. Detects stable version `1.1.0` (no pre-release suffix)
2. Builds and tests
3. Publishes to **Azure Artifacts**
4. **Waits for manual approval** (NuGet-Production environment)
5. After approval, publishes to **NuGet.org**

#### Step 4: Post-Release

Continue development on main

```bash
git checkout main
```

Optional: Merge release branch back to main (if any release-specific commits were made)

```bash
git merge release/1.1
git push origin main
```

### Release Checklist

Before creating a release tag:

- [ ] All features for this version merged to main
- [ ] All tests passing on main
- [ ] Documentation updated (README, CHANGELOG)
- [ ] Release notes prepared
- [ ] Version number decided (MAJOR.MINOR.PATCH)
- [ ] Release branch created from main
- [ ] Tag created on release branch
- [ ] Tag pushed to origin
- [ ] Pipeline completed successfully
- [ ] Manual approval given for NuGet.org
- [ ] Package verified on NuGet.org

---

## Hotfix Process

### When a Bug is Found in Production

**Scenario:** Critical bug in version 1.1.0

#### Step 1: Create Hotfix Branch

Start from the release branch (not main!)

```bash
git checkout release/1.1
git pull origin release/1.1
```

Create hotfix branch

```bash
git checkout -b hotfix/fix-critical-bug
```

#### Step 2: Fix the Bug

Fix the issue

```bash
git add .
git commit -m "Fix race condition in toxic update"
```

Add tests

```bash
git commit -m "Add test for toxic update race condition"
```

Push and create PR to release/1.1

```bash
git push origin hotfix/fix-critical-bug
```

**Create Pull Request:**
- Target: `release/1.1` (not main!)
- Review and merge

#### Step 3: Tag the Hotfix

After PR merged to release/1.1

```bash
git checkout release/1.1
git pull origin release/1.1
```

Tag the hotfix release

```bash
git tag v1.1.1 -m "Release 1.1.1: Fixed critical bug"
git push origin v1.1.1
```

Pipeline automatically:
- Builds version `1.1.1`
- Publishes to Azure Artifacts
- After approval, publishes to NuGet.org

#### Step 4: Merge Back to Main

> **Important:** Hotfixes must be merged back to main!

Merge hotfix to main

```bash
git checkout main
git pull origin main
git merge release/1.1 --no-ff -m "Merge hotfix 1.1.1 to main"
git push origin main
```

Or create a PR from `release/1.1` to `main` if you prefer code review.

---

## Versioning with MinVer

### How MinVer Calculates Versions

MinVer reads Git history to automatically determine the package version:

1. **Finds the latest tag** matching pattern `v*` (e.g., `v1.1.0`)
2. **Counts commits** since that tag
3. **Generates version**:
   - On tag: `1.1.0` (stable)
   - After tag: `1.1.1-preview.{commits}` (pre-release)

### Version Format

MAJOR.MINOR.PATCH[-PRERELEASE+BUILD]

Examples:
1.0.0 # Stable release (on tag)
1.0.1-preview.5 # 5 commits after v1.0.0 tag

### Tag Naming Convention

✓ Correct format

```bash
git tag v1.0.0
git tag v1.1.0
git tag v2.0.0
git tag v1.0.1
```

✗ Incorrect format

```bash
git tag 1.0.0 # Missing 'v' prefix
git tag version-1.0 # Wrong format
git tag release-1.0 # Wrong format
```

### Semantic Versioning Rules

**MAJOR version** (`2.0.0`):
- Breaking changes
- API incompatible with previous version
- Consumer code may need updates

**MINOR version** (`1.1.0`):
- New features
- Backward compatible
- No breaking changes

**PATCH version** (`1.0.1`):
- Bug fixes
- Backward compatible
- No new features

### Version Examples in Different Scenarios

| Scenario | Git History | MinVer Output | Type |
|----------|-------------|---------------|------|
| On tag | `v1.0.0` (current) | `1.0.0` | Stable |
| After tag | `v1.0.0` → 5 commits | `1.0.1-alpha.0.5` | Pre-release |
| On main (no tags) | 10 commits | `0.0.0-alpha.0.10` | Pre-release |
| On release branch | `v1.1.0` → 2 commits | `1.1.1-alpha.0.2` | Pre-release |
| Manual pre-release | `v2.0.0-beta.1` (current) | `2.0.0-beta.1` | Pre-release |

---

## Publishing Strategy

### Two-Feed Approach

#### Azure Artifacts (Private Feed)
**Purpose:** Internal testing and preview builds

**Publishes:**
- ✓ All builds from `main` branch
- ✓ All builds from `release/*` branches
- ✓ Pre-release versions (`1.2.3-preview.5`)
- ✓ Stable versions (`1.2.3`)

#### NuGet.org (Public Feed)
**Purpose:** Public releases for consumers

**Publishes:**
- ✗ Pre-release versions (blocked)
- ✓ Stable versions only (`1.2.3`)
- ✓ Requires manual approval
- ✓ Only from tagged commits on `release/*` branches

**Approval Process:**
1. Pipeline builds and tests complete
2. Package uploaded to Azure Artifacts
3. Pipeline pauses at `NuGet Feed` environment
4. Designated approvers review
5. Manual approval triggers NuGet.org publish

---

## Resources

- **MinVer Documentation:** https://github.com/adamralph/minver
- **Semantic Versioning:** https://semver.org/
- **Azure Pipelines:** https://docs.microsoft.com/azure/devops/pipelines/
- **Release Flow:** https://devblogs.microsoft.com/devops/release-flow-how-we-do-branching-on-the-vsts-team/

