# 🟡 Level 08: Advanced Patterns

Level up with powerful techniques for complex workflows.

## What You'll Learn

- **Matrix builds** — run the same job with different variables
- **Conditionals (`if`)** — run steps only when certain conditions are met
- **Outputs** — pass data between jobs
- **Expressions** — compute values dynamically

---

## 🔄 Matrix Builds

A matrix runs the same job multiple times with different variables. Perfect for testing across versions.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
    steps:
      - name: Use Node.js ${{ matrix.node-version }}
        run: node --version
```

This creates 3 jobs: one with Node 18, one with 20, one with 22.

### Matrix with multiple axes:

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node-version: [18, 20]
```
This creates 4 jobs (2 OS × 2 Node versions).

---

## 🎯 Conditionals (`if`)

Control when steps or jobs run:

```yaml
steps:
  - name: Only on main branch
    if: github.ref == 'refs/heads/main'
    run: echo "This is the main branch!"

  - name: Only on PR
    if: github.event_name == 'pull_request'
    run: echo "This is a pull request"

  - name: Custom expression
    if: ${{ success() && github.actor == 'machari' }}
    run: echo "Success and triggered by machari"
```

---

## 📤 Job Outputs

Pass data from one job to another:

```yaml
jobs:
  job1:
    runs-on: ubuntu-latest
    outputs:
      result: ${{ steps.step1.outputs.myvalue }}
    steps:
      - id: step1
        run: echo "myvalue=hello" >> $GITHUB_OUTPUT

  job2:
    needs: job1
    runs-on: ubuntu-latest
    steps:
      - name: Use output from job1
        run: echo "Job1 said: ${{ needs.job1.outputs.result }}"
```

---

## 📄 Example: Advanced Patterns

**File:** `.github/workflows/advanced.yml`

```yaml
name: Advanced Patterns

on:
  push:
    branches: [ main ]

jobs:
  # Matrix: test on multiple Node versions
  test-matrix:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
    steps:
      - name: Test on Node ${{ matrix.node-version }}
        run: |
          echo "Testing with Node.js ${{ matrix.node-version }}"
          node --version

  # Conditional: only deploy on main
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    needs: test-matrix
    steps:
      - name: Deploy to production
        run: echo "🚀 Deploying to production!"

  # Outputs: pass data between jobs
  generate-info:
    runs-on: ubuntu-latest
    outputs:
      build-id: ${{ steps.gen.outputs.build-id }}
    steps:
      - id: gen
        run: |
          BUILD_ID="build-${{ github.run_id }}"
          echo "build-id=$BUILD_ID" >> $GITHUB_OUTPUT

  use-info:
    needs: generate-info
    runs-on: ubuntu-latest
    steps:
      - name: Use the build ID
        run: echo "Build ID from previous job: ${{ needs.generate-info.outputs.build-id }}"
```

---

## 🧠 Key Takeaways

- **Matrix** runs the same job with different variables (great for testing across versions/OS)
- **`if:`** controls whether a step or job runs based on conditions
- **`$GITHUB_OUTPUT`** is how you set output values from a step
- **`needs.job.outputs.value`** is how you access another job's output
- Expressions use `${{ }}` syntax

---

## ✅ Try It Yourself

1. Copy `advanced.yml` into your repo.
2. Push to `main` and watch the matrix jobs run in parallel.
3. Add a fourth Node version to the matrix (e.g., 16).
4. Change the deploy job condition to only run when the actor is your username.
5. Add a new output to `generate-info` and use it in `use-info`.

---

**Next: [Level 09: CI/CD Pipeline →](../09-cicd-pipeline/README.md)**
