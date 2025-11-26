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

