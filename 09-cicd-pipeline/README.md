# 🟡 Level 09: CI/CD Pipeline

Put it all together! Build a real-world CI/CD pipeline: build → test → deploy.

## What You'll Learn

- What CI/CD means
- Building a multi-stage pipeline
- Using artifacts to pass files between jobs
- Deployment gates (only deploy on main)
- Pipeline best practices

---

## 🔄 What is CI/CD?

| Term | What It Means |
|------|---------------|
| **CI** (Continuous Integration) | Automatically build and test code every time someone pushes |
| **CD** (Continuous Deployment/Delivery) | Automatically deploy code to staging/production after tests pass |

Think of it like an assembly line:
1. Code is pushed → CI builds and tests it
2. If tests pass → CD deploys it to users

---

## 🏗️ A Typical Pipeline

```
push code
    ↓
┌─────────────┐
│   Lint      │  ← Check code style
└──────┬──────┘
       ↓
┌─────────────┐
│   Test      │  ← Run automated tests
└──────┬──────┘
       ↓
┌─────────────┐
│   Build     │  ← Create the app bundle
└──────┬──────┘
       ↓
┌─────────────┐
│   Deploy    │  ← Send to server (only on main)
└─────────────┘
```

---

## 📄 Example: CI/CD Pipeline

**File:** `.github/workflows/ci-cd.yml`

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  # 1️⃣ Lint - check code style
  lint:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

  # 2️⃣ Test - run automated tests
  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

  # 3️⃣ Build - create the app
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Build the app
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/

  # 4️⃣ Deploy - only on main branch
  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: build-output
          path: dist/

      - name: Deploy to production
        run: |
          echo "🚀 Deploying to production..."
          echo "Build files: $(ls dist/)"
          echo "Deployment complete!"
```

---

## 📦 Artifacts

Artifacts let you save files from one job and use them in another (or download them later).

```yaml
# Upload
- uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: dist/

# Download
- uses: actions/download-artifact@v4
  with:
    name: build-output
    path: dist/
```

---

## 🧠 Key Takeaways

- CI/CD = build → test → deploy automatically
- Jobs depend on each other using `needs:`
- Use `actions/checkout@v4` to get your code in the job
- Use `actions/setup-node@v4` (or similar) to set up languages
- Use `upload-artifact`/`download-artifact` to share files between jobs
- Use `if: github.ref == 'refs/heads/main'` to only deploy on main

---

## ✅ Try It Yourself

1. Copy `ci-cd.yml` into your repo.
2. Create a simple `package.json` with `lint`, `test`, and `build` scripts.
3. Push to `main` and watch the full pipeline run.
4. Create a pull request → notice lint and test run, but deploy does NOT (because it's not main).
5. Push to `main` → notice all four jobs run including deploy.

---

**Next: [Level 10: Security Best Practices →](../10-security-best-practices/README.md)**
