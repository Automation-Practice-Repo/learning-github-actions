# 🟢 Level 02: Triggers & Events

In Level 01, you learned that a workflow runs when you push code. But GitHub Actions can start on **many different events** — not just pushes.

## What You'll Learn

- What triggers and events are
- Common triggers: `push`, `pull_request`, `schedule`, `workflow_dispatch`
- How to run workflows on specific branches or tags
- How to combine multiple triggers

---

## ⏰ Think of It Like This

A trigger is like an alarm clock for your robot. You set it to ring when something specific happens:

- "Ring when someone pushes code" → `push`
- "Ring when someone opens a pull request" → `pull_request`
- "Ring every night at 2 AM" → `schedule`
- "Ring when I click a button" → `workflow_dispatch`

---

## 🔥 Common Triggers

### 1. `push` — When code is pushed

```yaml
on:
  push:
    branches: [ main ]          # only the main branch
    # branches-ignore: [ dev ]  # run on all branches EXCEPT dev
    tags: [ v* ]                # run when a tag like v1.0 is pushed
```

### 2. `pull_request` — When a PR is opened/updated

```yaml
on:
  pull_request:
    branches: [ main ]          # run when PRs target main
    types: [ opened, synchronize, reopened ]
```

### 3. `schedule` — On a timer (cron)

```yaml
on:
  schedule:
    - cron: '0 9 * * *'         # every day at 9:00 AM UTC
```

Cron format: `minute hour day month weekday`

| Example | Meaning |
|---------|---------|
| `*/15 * * * *` | Every 15 minutes |
| `0 9 * * *` | Daily at 9 AM UTC |
| `0 0 * * 0` | Weekly on Sunday at midnight |
| `0 0 1 * *` | Monthly on the 1st at midnight |

### 4. `workflow_dispatch` — Manual trigger

Lets you run the workflow from the GitHub UI (Actions tab → "Run workflow" button).

```yaml
on:
  workflow_dispatch:
    inputs:
      name:
        description: 'Your name'
        required: true
        default: 'Friend'
```

### 5. `workflow_run` — When another workflow finishes

```yaml
on:
  workflow_run:
    workflows: [ CI ]
    types: [ completed ]
```

---

## 📄 Example: Multiple Triggers

You can combine triggers so the workflow runs in more than one situation.

**File:** `.github/workflows/push.yml`

```yaml
name: Run on Push

on:
  push:
    branches: [ main, develop ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Show Trigger
        run: echo "This ran because of a push!"
```

**File:** `.github/workflows/pull-request.yml`

```yaml
name: Run on Pull Request

on:
  pull_request:
    branches: [ main ]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Show Trigger
        run: echo "This ran because of a pull request!"
```

---

## 🧠 Key Takeaways

- `on:` defines what starts your workflow
- Common events: `push`, `pull_request`, `schedule`, `workflow_dispatch`
- You can filter by branch, tag, or PR type
- Multiple triggers can be combined
- `schedule` uses cron syntax (UTC time)

---

## ✅ Try It Yourself

1. Copy `push.yml` and `pull-request.yml` into your repo.
2. Push to `main` → check the Actions tab (push workflow runs).
3. Open a pull request → check the Actions tab (PR workflow runs).
4. Add a `workflow_dispatch` trigger to one workflow and run it manually from the UI.
5. Add a `schedule` trigger that runs every hour (for testing) and see it appear in the Actions tab.

---

**Next: [Level 03: Jobs & Steps →](../03-jobs-steps/README.md)**
