# 🟢 Level 01: Basics

Welcome to your very first GitHub Actions workflow! 🎉

## What You'll Learn

- What a GitHub Actions workflow is
- The basic structure of a YAML workflow file
- How to create your first "Hello World" workflow
- Where workflow files live in your repo

---

## 🤖 Think of It Like This

GitHub Actions is like hiring a robot assistant for your code. You write down instructions in a file, and the robot follows them whenever certain things happen (like you pushing code).

The instructions file is called a **workflow**, and it's written in **YAML** (a simple, readable format).

---

## 📄 Where Do Workflow Files Go?

All workflow files live in this folder:

```
.your-repo/
└── .github/
    └── workflows/
        └── hello-world.yml   ← your workflow goes here
```

The folder path `.github/workflows/` is special — GitHub looks there automatically.

---

## 🎯 Your First Workflow: "Hello World"

Here's the simplest possible workflow. It runs whenever you push code, and it prints a friendly message.

**File:** `.github/workflows/hello-world.yml`

```yaml
# This line tells GitHub "this is a GitHub Actions workflow"
name: Hello World

# WHEN this workflow runs
on:
  push:
    branches: [ main ]

# WHAT the workflow does
jobs:
  # A job is a group of steps that run together
  say-hello:
    # The type of machine to run on
    runs-on: ubuntu-latest

    # Steps run one after another, in order
    steps:
      # This step runs a shell command
      - name: Print Hello
        run: echo "Hello, World! 👋"

      # This step shows the current date
      - name: Show Date
        run: date
```

### Breaking It Down

| Part | What It Means |
|------|---------------|
| `name:` | A friendly name for your workflow (shows up in the Actions tab) |
| `on:` | The **trigger** — what event starts the workflow |
| `push` | Runs when code is pushed to the repo |
| `branches: [main]` | Only run when pushing to the `main` branch |
| `jobs:` | The work to be done |
| `say-hello:` | A name you give this job (you can call it anything) |
| `runs-on:` | Which computer to use (`ubuntu-latest` = Linux) |
| `steps:` | Individual tasks, run top to bottom |
| `name:` | A label for the step |
| `run:` | The actual shell command to execute |

---

## ▶️ How to Try It

1. Create the folder `.github/workflows/` in your repository
2. Create the file `hello-world.yml` with the content above
3. Commit and push to `main`
4. Go to your repo on GitHub → click the **Actions** tab
5. You'll see your workflow run! Click it to see the output.

---

## 🧠 Key Takeaways

- Workflows live in `.github/workflows/`
- They're written in YAML (indentation matters!)
- A workflow has: `name`, `on` (trigger), and `jobs`
- Jobs have `runs-on` and `steps`
- Steps run commands with `run:`

---

## ✅ Try It Yourself

1. Copy the `hello-world.yml` example into your repo.
2. Change the message to say your name instead of "World".
3. Push it and watch it run in the Actions tab.
4. Add a third step that prints `echo "I am learning GitHub Actions!"`

---

**Next: [Level 02: Triggers & Events →](../02-triggers-events/README.md)**
