# 🚀 GitHub Actions Learning Journey

Welcome! This repository is a **step-by-step, beginner-friendly guide** to learning GitHub Actions. No prior CI/CD experience needed.

## 📚 What is GitHub Actions?

Imagine you have a robot assistant that lives inside your GitHub repository. You can teach this robot to do things automatically — like:

- 🧪 Run tests every time you push code
- 🏗️ Build your app when you create a release
- 🚀 Deploy your website when you merge to `main`
- 📬 Send a Slack message when something breaks

GitHub Actions is the platform that lets you write "recipes" (called **workflows**) for this robot. Each recipe lives in a YAML file inside `.github/workflows/` in your repo.

## 🗺️ The Learning Roadmap

| Level | Topic | What You'll Learn |
|-------|-------|-------------------|
| 01 | [Basics](01-basics/README.md) | What is a workflow, YAML syntax, your first "Hello World" |
| 02 | [Triggers & Events](02-triggers-events/README.md) | When workflows run (push, pull request, schedule, manual) |
| 03 | [Jobs & Steps](03-jobs-steps/README.md) | Organizing work into jobs and individual steps |
| 04 | [Runners](04-runners/README.md) | Where your jobs run (Ubuntu, Windows, macOS, self-hosted) |
| 05 | [Variables, Secrets & Contexts](05-variables-secrets-contexts/README.md) | Storing data, secrets, and accessing GitHub info |
| 06 | [Reusable Workflows & Composite Actions](06-reusable-composite/README.md) | DRY: write once, use many times |
| 07 | [Docker Containers](07-docker-container/README.md) | Running steps inside Docker containers |
| 08 | [Advanced Patterns](08-advanced-patterns/README.md) | Matrix builds, conditionals, outputs, expressions |
| 09 | [CI/CD Pipeline](09-cicd-pipeline/README.md) | Real-world: build → test → deploy |
| 10 | [Security Best Practices](10-security-best-practices/README.md) | Keeping your workflows safe |

## 🏁 How to Use This Repo

1. **Start at Level 01** and work your way down in order.
2. Read each `README.md` — concepts are explained with simple analogies.
3. Look at the example workflow files in `.github/workflows/` — they're heavily commented.
4. Copy an example into your own repo and try running it.
5. Complete the "Try It Yourself" exercises at the end of each level.
6. Check the [exercises folder](exercises/README.md) for extra practice challenges.
7. Use the [glossary](glossary.md) if you forget what a term means.

## 📁 Repository Structure

```
learning-github-actions/
├── README.md                      # You are here
├── glossary.md                    # Simple term definitions
├── exercises/                     # Extra practice challenges
│   └── README.md
├── 01-basics/
│   ├── README.md
│   └── .github/workflows/
│       └── hello-world.yml
├── 02-triggers-events/
│   ├── README.md
│   └── .github/workflows/
│       ├── push.yml
│       └── pull-request.yml
├── 03-jobs-steps/
│   ├── README.md
│   └── .github/workflows/
│       └── jobs-steps.yml
├── 04-runners/
│   ├── README.md
│   └── .github/workflows/
│       └── runners.yml
├── 05-variables-secrets-contexts/
│   ├── README.md
│   └── .github/workflows/
│       └── vars-secrets.yml
├── 06-reusable-composite/
│   ├── README.md
│   ├── .github/workflows/
│   │   └── reusable.yml
│   └── .github/actions/
│       └── composite-action/
│           └── action.yml
├── 07-docker-container/
│   ├── README.md
│   └── .github/workflows/
│       └── docker.yml
├── 08-advanced-patterns/
│   ├── README.md
│   └── .github/workflows/
│       └── advanced.yml
├── 09-cicd-pipeline/
│   ├── README.md
│   └── .github/workflows/
│       └── ci-cd.yml
└── 10-security-best-practices/
    ├── README.md
    └── .github/workflows/
        └── security.yml
```

## 🤝 Contributing

This is a learning repository. If you find a mistake or have a suggestion for making something clearer, open an issue or pull request!

---

**Ready? Let's go → [Level 01: Basics](01-basics/README.md)**