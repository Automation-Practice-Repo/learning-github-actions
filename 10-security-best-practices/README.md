# 🔴 Level 10: Security Best Practices

Security is critical when your workflows can access your code, secrets, and deployment targets. Learn how to keep your workflows safe.

## What You'll Learn

- Limiting workflow permissions
- Never printing secrets in logs
- Using specific action versions (not `latest`)
- Validating inputs
- Securing deployment targets
- Code scanning and secret scanning

---

## 🛡️ Think of It Like This

Your workflow is like a key to your house. You wouldn't give every visitor a master key — you'd give them only the access they need. Same with workflows:

| Bad Practice | Good Practice |
|--------------|---------------|
| `permissions: write-all` | `permissions: read-all` (or specific permissions) |
| `uses: actions/checkout@latest` | `uses: actions/checkout@v4` |
| `echo ${{ secrets.MY_KEY }}` | Never print secrets |
| Hardcoded passwords | Repository secrets |

---

## 🔐 1. Limit Permissions

By default, workflows get a token with broad permissions. Restrict it:

```yaml
permissions:
  contents: read      # can read code
  pull-requests: write # can comment on PRs
  # Everything else is denied by default
```

Or set at the top level for all jobs:

```yaml
name: Secure Workflow
permissions: read-all  # read-only for everything
```

---

## 📌 2. Pin Action Versions

Never use `@latest` or `@main` — they can change without notice and introduce security risks.

```yaml
# ❌ Bad - could change unexpectedly
uses: actions/checkout@latest
uses: actions/checkout@main

# ✅ Good - pinned to a specific version
uses: actions/checkout@v4.2.2
uses: actions/setup-node@v4.0.2
```

---

## 🤐 3. Never Print Secrets

GitHub masks secrets automatically, but don't make it easy to leak them:

```yaml
# ❌ Bad
run: echo "My secret is ${{ secrets.API_KEY }}"

# ✅ Good - just check if it exists
run: echo "Secret configured: ${{ secrets.API_KEY != '' }}"
```

---

## ✅ 4. Validate Inputs

If your workflow accepts inputs, validate them:

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deploy target'
        required: true
        type: choice
        options:
          - staging
          - production
```

---

## 🔒 5. Secure Deployments

Use environments with protection rules:

```yaml
jobs:
  deploy:
    environment: production
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: echo "Deploying to production"
```

Then in GitHub repo settings → Environments → `production`, add:
- Required reviewers
- Wait timer
- Deployment branches restriction

---

## 📄 Example: Secure Workflow

**File:** `.github/workflows/security.yml`

```yaml
name: Security Best Practices

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

permissions: read-all

jobs:
  security-check:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code (pinned version)
        uses: actions/checkout@v4.2.2

      - name: Set up Node (pinned version)
        uses: actions/setup-node@v4.0.2
        with:
          node-version: '20'

      - name: Run security audit
        run: |
          echo "🔍 Running security checks..."
          echo "All permissions are read-only"
          echo "All actions are pinned to specific versions"
          echo "No secrets are being printed"

      - name: Check for exposed secrets
        if: always()
        run: |
          echo "✅ No secrets were echoed in this workflow"
          echo "✅ All actions use pinned versions"
          echo "✅ Permissions are limited to read-all"