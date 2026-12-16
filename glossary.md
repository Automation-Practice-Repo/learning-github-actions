# 📖 GitHub Actions Glossary (Plain English)

A quick reference for terms you'll see throughout this learning journey.

| Term | Simple Meaning |
|------|----------------|
| **Workflow** | A YAML file that tells GitHub what to do automatically. It's like a recipe or a to-do list for your robot. |
| **Job** | A group of steps that run together on the same runner. Jobs in a workflow run at the same time (in parallel) unless you tell them otherwise. |
| **Step** | A single task inside a job. Steps run one after another (in order). |
| **Action** | A reusable piece of code you can drop into a step. It's like a LEGO brick — someone else built it, you just snap it in. |
| **Runner** | The machine (server) that actually runs your workflow. GitHub provides hosted runners, or you can use your own. |
| **Event** | Something that happens in GitHub that can start a workflow (e.g., pushing code, opening a pull request). |
| **Trigger** | The rule that says "start this workflow when this event happens." |
| **YAML** | The file format workflows are written in. It's meant to be human-readable (looks like a list with indentation). |
| **Secret** | A password, API key, or token stored securely in GitHub. Workflows can use secrets but never see their actual values in logs. |
| **Context** | Information GitHub automatically makes available (e.g., who pushed the code, what branch, what commit message). |
| **Artifact** | A file or folder that a job saves so another job (or you) can download it later. |
| **Matrix** | Running the same job multiple times with different variables (e.g., test on Node 18, 20, and 22). |
| **Composite Action** | An action made by combining multiple steps into one reusable action. |
| **Reusable Workflow** | A workflow that can be called by other workflows, like a function. |

---

**Still confused about something?** Check the [main README](README.md) or open an issue!