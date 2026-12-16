# 🟡 Level 05: Variables, Secrets & Contexts

Workflows need to know things — like who triggered them, what branch they're on, or secret API keys. This level covers how to access and use that information.

## What You'll Learn

- **Contexts** — automatic info GitHub provides (who, what, when, where)
- **Environment variables** — custom variables you set
- **Secrets** — secure storage for passwords and API keys
- **Outputs** — passing data from one step to another

---

## 🎒 Think of It Like This

| Concept | Analogy |
|---------|---------|
| **Context** | A name tag GitHub automatically gives your robot ("I'm running on branch main, triggered by user alice") |
| **Variable** | A sticky note you write yourself ("Deploy target: staging") |
| **Secret** | A locked box — your robot can use the key inside but can't see what's written on it |

---

## 🔍 Contexts (Automatic Info)

GitHub automatically provides a `github` context with useful info:

| Context | Example Value | What It Is |
|---------|--------------|------------|
| `github.ref` | `refs/heads/main` | The branch or tag |
| `github.sha` | `a1b2c3d4...` | The commit hash |
| `github.actor` | `machari` | Who triggered the workflow |
| `github.event_name` | `push` | What event started it |
| `github.repository` | `user/repo` | The repo name |
| `github.run_id` | `12345678` | Unique ID for this run |
| `github.workflow` | `My Workflow` | The workflow name |
| `github.job` | `build` | The current job name |
| `github.ref_name` | `main` | Just the branch name (no `refs/heads/`) |

### Usage in a workflow:

```yaml
steps:
  - name: Show Context Info
    run: |
      echo "Triggered by: ${{ github.actor }}"
      echo "Branch: ${{ github.ref_name }}"
      echo "Commit: ${{ github.sha }}"
      echo "Event: ${{ github.event_name }}"
```

The `${{ }}` syntax means "evaluate this expression."

---

## 🔐 Secrets (Secure Storage)

Secrets store sensitive data like passwords, API keys, and tokens. They're encrypted and never shown in logs.

### Setting up a secret:
1. Go to your repo on GitHub → **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Name it (e.g., `API_TOKEN`) and add the value
4. Use it in your workflow:

```yaml
steps:
  - name: Use a Secret
    run: echo "The token is ${{ secrets.API_TOKEN }}"
```

⚠️ **Never hardcode secrets in your workflow file!** Always use `secrets.SECRET_NAME`.

---

## 📄 Example Workflow

See `.github/workflows/vars-secrets.yml` for a complete working example.

---

## 🧠 Key Takeaways

- Use `${{ context.property }}` to access automatic GitHub info
- Common contexts: `github.actor`, `github.ref_name`, `github.sha`, `github.event_name`
- Set environment variables with `echo "NAME=value" >> $GITHUB_ENV`
- Secrets are encrypted — never print them directly in logs
- Check if a secret exists with `secrets.SECRET_NAME != ''`

---

## ✅ Try It Yourself

1. Copy `vars-secrets.yml` into your repo.
2. Add a repository secret called `MY_TEST_SECRET` in your repo settings.
3. Push to `main` and check the Actions tab output.
4. Notice that the secret value is masked (`***`) in the logs.
5. Add a step that sets a custom env var and uses it in a later step.

---

**Next: [Level 06: Reusable Workflows & Composite Actions →](../06-reusable-composite/README.md)**