# 🟡 Level 07: Docker Containers

Sometimes you need a specific tool or environment that isn't pre-installed on GitHub runners. Docker containers solve this.

## What You'll Learn

- Running steps inside a Docker container
- Using `container:` at the job level
- Using `container:` at the step level
- Popular container images to use

---

## 🐳 Think of It Like This

A GitHub runner is like an empty apartment. Docker containers are like **fully furnished rooms** you can move into — each one comes with specific tools already installed (Node.js, Python, Java, etc.).

Instead of installing tools on the runner, you say "run this step inside the `python:3.11` container" and GitHub handles the rest.

---

## 📄 Using Container at Job Level

The entire job runs inside the container:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container: python:3.11     # ← the whole job runs in this container
    steps:
      - run: python --version   # Python is already available!
```

## 📄 Using Container at Step Level

Only one step runs inside a container:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Run Python script
        run: python script.py
        container: python:3.11   # ← just this step uses the container
```

---

## 📄 Example: Docker Container

**File:** `.github/workflows/docker.yml`

```yaml
name: Docker Container Demo

on:
  push:
    branches: [ main ]

jobs:
  # Entire job inside a Python container
  python-job:
    runs-on: ubuntu-latest
    container: python:3.11
    steps:
      - name: Check Python Version
        run: python --version

      - name: Run Python Code
        run: python -c "print('Hello from Python 3.11 container! 🐍')"

  # Single step inside a Node container
  node-step:
    runs-on: ubuntu-latest
    steps:
      - name: Check Node Version
        run: node --version
        container: node:20

      - name: Regular Step
        run: echo "This step runs on the regular runner"
```

---

## 🐍 Using Python `venv` (Virtual Environments)

Even when you use a Python Docker container, it's a **best practice** to use a virtual environment (`venv`) to keep your project's dependencies isolated from the system Python.

### What is `venv`?

`venv` is Python's built-in tool for creating isolated environments. Think of it like a separate bubble for each project — if Project A needs `requests==2.25` and Project B needs `requests==2.30`, `venv` keeps them from conflicting.

### `venv` on a Regular Runner (Ubuntu)

```yaml
jobs:
  test-python:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Create and activate virtual environment
        run: |
          python -m venv venv
          source venv/bin/activate

      - name: Install dependencies
        run: |
          source venv/bin/activate
          pip install -r requirements.txt

      - name: Run tests
        run: |
          source venv/bin/activate
          pytest
```

⚠️ **Important:** Each `run:` step gets a fresh shell, so you need to `source venv/bin/activate` in every step that uses the virtual environment.

### `venv` Inside a Docker Container

```yaml
jobs:
  test-python:
    runs-on: ubuntu-latest
    container: python:3.11
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Create and activate virtual environment
        run: |
          python -m venv venv
          source venv/bin/activate

      - name: Install dependencies
        run: |
          source venv/bin/activate
          pip install -r requirements.txt
```

---

## 🏷️ Popular Container Images

| Image | Use For |
|-------|---------|
| `python:3.11` | Python projects |
| `node:20` | Node.js/JavaScript projects |
| `golang:1.21` | Go projects |
| `openjdk:17` | Java projects |
| `ruby:3.2` | Ruby projects |
| `ubuntu:22.04` | Bare Linux with apt-get |

---

## 🧠 Key Takeaways

- Use `container:` at the job level to run the whole job in a container
- Use `container:` at the step level for just one step
- The container image must be from Docker Hub or a registry you have access to
- Containers give you exact control over the tools and versions available
- `runs-on` is still needed (the container runs on top of the runner)
- **Always use `venv` for Python projects** to keep dependencies isolated
- Each `run:` step gets a fresh shell — you must `source venv/bin/activate` in every step

---

## ✅ Try It Yourself

1. Copy `docker.yml` into your repo.
2. Push to `main` and watch all three jobs run.
3. Notice the `python-venv` job — it creates a virtual environment and activates it.
4. Add a step that installs a package inside the venv: `pip install requests`
5. Add a step that runs a Python script using the venv's packages.
6. Change `python:3.11` to `python:3.12` and see if it still works.

---

**Next: [Level 08: Advanced Patterns →](../08-advanced-patterns/README.md)**
