### 1. Feature Development

**Scenario:** Adding a new feature

- Create feature branch from main

```bash
git checkout main
git pull origin main
git checkout -b feature/feature-1
```

- Develop and commit

```bash
git add .
git commit -m "Feature development"
git commit -m "Add tests"
git commit -m "Update documentation"
```

- Push and create Pull Request

```bash
git push origin feature/feature-1
```

**CI/CD Behavior:**
- Pipeline builds and tests on every push
- Version: `1.1.0-preview.42` (pre-release)
- Publishes to: **Azure Artifacts only**

**Pull Request Review checklist:**
- [ ] Code review by team members
- [ ] All tests must pass
- [ ] Code coverage maintained
- [ ] Documentation updated

**After Merge:**

- Feature merged to `main` via PR  
- Delete feature branch

```bash
git branch -d feature/feature-1
git push origin --delete feature/feature-1
```

### 2. Working on Main

Commits on main automatically:
- Increment version: `1.1.0-preview.{commits-since-tag}`
- Publish to Azure Artifacts (preview packages)
- Available for internal testing
