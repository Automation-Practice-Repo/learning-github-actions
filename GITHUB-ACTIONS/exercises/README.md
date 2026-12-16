# 💪 Practice Exercises

Here are extra challenges to help you practice what you've learned. Try these after completing each level.

## Level 01: Basics
1. Create a workflow that prints "Hello from my repo!" when you push to `main`.
2. Modify the workflow to also print today's date.

## Level 02: Triggers & Events
1. Create a workflow that runs only on pull requests (not on pushes).
2. Create a workflow that runs every day at 9 AM UTC using `schedule`.
3. Create a workflow that you can start manually with the `workflow_dispatch` button.

## Level 03: Jobs & Steps
1. Create a workflow with two jobs. Have Job B wait for Job A to finish using `needs`.
2. Add a step that fails on purpose, then add another step that runs only if the previous step failed.

## Level 04: Runners
1. Create a workflow that prints the operating system it's running on.
2. Create a workflow with two jobs — one on `ubuntu-latest`, one on `windows-latest`. Compare the outputs.

## Level 05: Variables, Secrets & Contexts
1. Add a repository secret called `MY_SECRET` and print it in a workflow (masked).
2. Use `github.ref` to print which branch triggered the workflow.

## Level 06: Reusable Workflows & Composite Actions
1. Create a composite action that says hello with a customizable name input.
2. Call a reusable workflow from another workflow.

## Level 07: Docker Containers
1. Run a step inside the `python:3.11` Docker image and print the Python version.
2. Create a Python virtual environment (`venv`) on a regular Ubuntu runner, activate it, and install a package like `requests`.
3. Create a `requirements.txt` file and install dependencies inside a venv in your workflow.

## Level 08: Advanced Patterns
1. Create a matrix that runs a job on Node.js versions 18, 20, and 22.
2. Use a conditional to run a step only when the branch is `main`.

## Level 09: CI/CD Pipeline
1. Build a pipeline: lint → test → build → deploy (use `echo` for deploy).
2. Make the deploy job only run on pushes to `main`.

## Level 10: Security Best Practices
1. Audit your workflows: are any secrets printed in logs? Are you using `latest` tags?
2. Add `permissions: read-all` to restrict what your workflow can do.

---

**Tip:** After each exercise, check the **Actions** tab in your GitHub repo to see if your workflow ran successfully!