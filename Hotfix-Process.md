### When a Bug is Found in Production

**Scenario:** Critical bug in version 1.1.0

#### Step 1: Create Hotfix Branch

- Start from the release branch (not `main`!):

```bash
git checkout release/1.1
git pull origin release/1.1
```

- Create hotfix branch:

```bash
git checkout -b hotfix/fix-critical-bug
```

#### Step 2: Fix the Bug

- Fix the issue:

```bash
git add .
git commit -m "Fixed bug"
```

- Add tests:

```bash
git commit -m "Add tests for bug"
```

- Push and create PR to `release/1.1`:

```bash
git push origin hotfix/fix-critical-bug
```

- Create the Pull Request:

  - Target: `release/1.1` (not `main`!)
  - Review and merge

#### Step 3: Tag the Hotfix

- After PR merged to `release/1.1`, ensure that your release branch is up to date:

```bash
git checkout release/1.1
git pull origin release/1.1
```

- Tag the hotfix release:

```bash
git tag v1.1.1 -m "Release 1.1.1: Fixed critical bug"
git push origin v1.1.1
```

- Pipeline automatically:

  - Builds version `1.1.1`
  - Publishes to Azure Artifacts
  - After approval, publishes to NuGet.org

#### Step 4: Merge Back to Main

> **Important:** Hotfixes must be merged back to main!

- Merge hotfix to main:

```bash
git checkout main
git pull origin main
git merge release/1.1 --no-ff -m "Merge hotfix 1.1.1 to main"
git push origin main
```

Or create a PR from `release/1.1` to `main` if you prefer code review.
