# 🟡 Level 04: Runners

A **runner** is the machine (server) that actually executes your workflow steps.

## What You'll Learn

- What runners are
- GitHub-hosted runners (ubuntu, windows, macos)
- Self-hosted runners (your own machine)
- How to choose the right runner
- How to see system info from a runner

---

## 🖥️ Think of It Like This

A runner is like a **workspace** where your robot does the work. GitHub provides ready-to-use workspaces, or you can bring your own.

| Runner | Best For |
|--------|----------|
| `ubuntu-latest` | Most general tasks (Linux) — most common |
| `windows-latest` | Windows-specific builds, .NET, PowerShell |
| `macos-latest` | iOS/macOS apps, Xcode, Swift |
| Self-hosted | Your own server, special hardware, cost savings |

---

## 📄 Example: Runners Comparison

**File:** `.github/workflows/runners.yml`

```yaml
name: Runners Demo

on:
  push:
    branches: [ main ]

jobs:
  # Job on Ubuntu (Linux)
  ubuntu-job:
    runs-on: ubuntu-latest
    steps:
      - name: Show OS Info
        run: |
          echo "🐧 Running on Ubuntu!"
          echo "OS: $(uname -a)"
          echo "User: $(whoami)"
          echo "Date: $(date)"

  # Job on Windows
  windows-job:
    runs-on: windows-latest
    steps:
      - name: Show OS Info
        run: |
          echo "🪟 Running on Windows!"
          echo "OS: $env:OS"
          echo "User: $env:USERNAME"

  # Job on macOS
  macos-job:
    runs-on: macos-latest
    steps:
      - name: Show OS Info
        run: |
          echo "🍎 Running on macOS!"
          echo "OS: $(uname -a)"
          echo "Xcode: $(xcodebuild -version | head -1)"
```

---

## 🧠 Key Takeaways

- `runs-on:` tells GitHub which machine to use
- `ubuntu-latest` is the default and most common choice
- Each job gets a fresh runner (clean slate)
- Runners come with pre-installed tools (git, docker, node, python, etc.)
- Windows uses PowerShell by default; Linux/macOS use bash

---

## ✅ Try It Yourself

1. Copy `runners.yml` into your repo.
2. Push to `main` and watch all three jobs run in parallel.
3. Click each job in the Actions tab to see its output.
4. Notice the differences between Ubuntu, Windows, and macOS.
5. Try changing `ubuntu-latest` to `ubuntu-22.04` (a specific version).

---

**Next: [Level 05: Variables, Secrets & Contexts →](../05-variables-secrets-contexts/README.md)**
