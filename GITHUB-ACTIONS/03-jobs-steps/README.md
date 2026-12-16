# 🟡 Level 03: Jobs & Steps

Now that you know how to trigger a workflow, let's learn how to **organize the work** inside it.

## What You'll Learn

- What a **job** is and how jobs relate to each other
- What a **step** is and how steps run in order
- How to make one job wait for another (`needs`)
- How to control whether a step runs (`if`)
- How to pass data between steps

---

## 🏗️ Think of It Like This

A workflow is like a construction project:

- **Job** = A team of workers with their own tools, working on one part of the project
- **Step** = One task that a worker does, one after another
- **`runs-on`** = The job site (which computer they work on)
- **`needs`** = "Job B can't start until Job A finishes"

Jobs run **at the same time** (in parallel) by default. Steps within a job run **one after another** (in order).

---

## 📄 Anatomy of a Job & Step

```yaml
jobs:
  job-name:                           # ← name of the job
    runs-on: ubuntu-latest            # ← which machine
    needs: [ previous-job ]           # ← wait for this job first (optional)
    
    steps:
      - name: Step One                # ← label for this step
        run: echo "First task"        # ← shell command
      
      - name: Step Two
        run: echo "Second task"       # ← runs after Step One
      
      - name: Step Three
        if: success()                 # ← only run if previous step succeeded
        run: echo "Only runs on success"
```

### The `if` Condition

Control when a step runs:

| Expression | Meaning |
|------------|---------|
| `if: success()` | Run only if previous steps succeeded |
| `if: failure()` | Run only if a previous step failed |
| `if: always()` | Run no matter what |
| `if: cancelled()` | Run only if the workflow was cancelled |

---

## 📄 Example: Jobs with Dependencies

**File:** `.github/workflows/jobs-steps.yml`

```yaml
name: Jobs & Steps Demo

on:
  push:
    branches: [ main ]

jobs:
  # Job 1: Build - runs first
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build the app
        run: echo "🏗️ Building the application..."
        run: echo "Build complete!"

  # Job 2: Test - waits for build to finish
  test:
    needs: [ build ]                    # ← waits for build job
    runs-on: ubuntu-latest
    steps:
      - name: Run tests
        run: echo "🧪 Running tests..."
        run: echo "All tests passed!"

  # Job 3: Deploy - waits for test to finish
  deploy:
    needs: [ test ]                     # ← waits for test job
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: echo "🚀 Deploying to production..."
        run: echo "Deployment complete!"
```

In this example:
1. `build` starts immediately
2. `test` waits for `build` to finish
3. `deploy` waits for `test` to finish
4. Total time = build + test + deploy (sequential chain)

---

## 📄 Example: Steps with Conditions

```yaml
jobs:
  demo:
    runs-on: ubuntu-latest
    steps:
      - name: Step That Might Fail
        run: exit 1                     # ← this step fails on purpose
      
      - name: Runs Only on Failure
        if: failure()
        run: echo "❌ Something went wrong!"
      
      - name: Runs No Matter What
        if: always()
        run: echo "✅ Cleanup step - always runs"
```

---

## 🧠 Key Takeaways

- **Jobs** run in parallel by default
- **Steps** within a job run one after another
- Use `needs:` to make a job wait for another job
- Use `if:` to control when a step runs
- Common `if` conditions: `success()`, `failure()`, `always()`
- Each step gets a fresh shell (variables don't persist between steps by default)

---

## ✅ Try It Yourself

1. Copy `jobs-steps.yml` into your repo.
2. Push to `main` and watch the jobs run in the Actions tab.
3. Notice the order: build → test → deploy.
4. Modify the `deploy` job to NOT wait for `test` (remove `needs: [ test ]`) and push again. Notice they now run at the same time.
5. Add a step with `if: failure()` that prints a message when something fails.

---

**Next: [Level 04: Runners →](../04-runners/README.md)**
