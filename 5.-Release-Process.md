### Creating a New Release

**Scenario:** Releasing version 1.1.0

#### Step 1: Prepare Release Branch

- Ensure `main` is up to date

```bash
git checkout main
git pull origin main
```

- Create release branch

```bash
git checkout -b release/1.1
git push origin release/1.1
```

#### Step 2: Tag the Release

- Stay on release branch

```bash
git checkout release/1.1
```

- Create version tag (MinVer will use this)

```bash
git tag v1.1.0 -m "Release 1.1.0: Add new feature"
git push origin v1.1.0
```

#### Step 3: Automated Publishing

When the pipeline runs, automatically:

1. Detects stable version `1.1.0` (no pre-release suffix)
2. Builds and tests
3. Publishes to **Azure Artifacts**
4. **Waits for manual approval** (_NuGet Feed_ environment)
5. After approval, publishes to **NuGet.org**

#### Step 4: Post-Release

- Continue development on `main`

```bash
git checkout main
```

- Optional: Merge release branch back to `main` (if any release-specific commits were made)

```bash
git merge release/1.1
git push origin main
```

### Release Checklist

Before creating a release tag:

- [ ] All features for this version merged to `main`
- [ ] All tests passing on `main`
- [ ] Documentation updated (README, CHANGELOG)
- [ ] Release notes prepared
- [ ] Version number decided (MAJOR.MINOR.PATCH)
- [ ] Release branch created from `main`
- [ ] Tag created on release branch
- [ ] Tag pushed to origin
- [ ] Pipeline completed successfully
- [ ] Manual approval given for NuGet.org
- [ ] Package verified on NuGet.org
