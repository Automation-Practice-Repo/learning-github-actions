# 🟡 Level 06: Reusable Workflows & Composite Actions

Don't repeat yourself! Learn how to write logic once and reuse it across many workflows.

## What You'll Learn

- **Composite actions** — combine multiple steps into one reusable action
- **Reusable workflows** — call one workflow from another (like a function)
- Inputs and outputs for reusable pieces
- Where to store reusable actions (`.github/actions/`)

---

## 🧱 Think of It Like This

| Concept | Analogy |
|---------|---------|
| **Composite Action** | A LEGO sub-assembly — you build it once, then snap it into many different models |
| **Reusable Workflow** | A function you call from other programs — write once, call many times |

---

## 📦 Composite Actions

A composite action groups multiple steps into a single, named action you can use in any workflow.

**File:** `.github/actions/composite-action/action.yml`

```yaml
name: 'Say Hello'
description: 'A reusable composite action that greets someone'
inputs:
  name:
    description: 'Who to greet'
    required: true
    default: 'Friend'
runs:
  using: "composite"
  steps:
    - run: echo "Hello ${{ inputs.name }}! 👋"  # shell: bash (default for composite)
      shell: bash
    - run: echo "Nice to meet you!"
      shell: bash
```

### Using it in a workflow:

```yaml
steps:
  - name: Greet
    uses: ./.github/actions/composite-action
    with:
      name: 'Alice'
```

---

## 🔄 Reusable Workflows

A reusable workflow is a complete workflow that can be called by another workflow.

**File:** `.github/workflows/reusable.yml` (the workflow being called)

```yaml
name: Reusable Build Workflow

on:
  workflow_call:
    inputs:
      build-command:
        description: 'Command to run the build'
        required: true
        type: string
    outputs:
      build-status:
        description: 'Result of the build'
        value: ${{ jobs.build.outputs.status }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      status: ${{ steps.build-step.outputs.result }}
    steps:
      - id: build-step
        run: |
          ${{ inputs.build-command }}
          echo "result=success" >> $GITHUB_OUTPUT
```

**File:** `.github/workflows/caller.yml` (the workflow that calls it)

```yaml
name: Caller Workflow

on:
  push:
    branches: [ main ]

jobs:
  call-reusable:
    uses: ./.github/workflows/reusable.yml
    with:
      build-command: 'echo "Building the app..."'
```

---

## 🧠 Key Takeaways

- Composite actions live in `.github/actions/<name>/action.yml`
- Use `uses: ./.github/actions/<name>` to call a composite action
- Reusable workflows are triggered by `on: workflow_call`
- Use `workflow_call` inputs to pass data into a reusable workflow
- Use `workflow_call` outputs to get data back
- Reusable workflows are called with `uses: ./.github/workflows/<name>.yml`

---

## ✅ Try It Yourself

1. Create the composite action in `.github/actions/composite-action/action.yml`.
2. Create `reusable.yml` and `caller.yml` workflows.
3. Push and watch the caller workflow invoke the reusable workflow.
4. Modify the composite action to accept a `greeting` input (e.g., "Hi", "Hello", "Hey").

---

**Next: [Level 07: Docker Containers →](../07-docker-container/README.md)**
