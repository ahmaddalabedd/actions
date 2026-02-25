# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a minimal repository containing only GitHub Actions workflow files in `.github/workflows/`. There is no application code, no runtime dependencies, and no build system.

### Workflows

| File | Trigger | Purpose |
|---|---|---|
| `.github/workflows/hello_world.yaml` | Push/PR to `main`, manual | Runs `echo "Hello world"` and `echo "Goodbye world"` |
| `.github/workflows/issue_comment.yml` | New issue opened | Posts an automated comment on the issue |

### Lint / Test / Build / Run

- **Lint:** `yamllint .github/workflows/` (install via `pip3 install yamllint`). Existing files have minor style warnings (missing `---`, truthy values, trailing spaces) which are pre-existing.
- **Test:** No automated tests exist. Validate YAML syntax with `python3 -c "import yaml; yaml.safe_load(open('<file>'))"`.
- **Build:** N/A — no build step.
- **Run:** Workflows run on GitHub Actions infrastructure. To run steps locally, execute the shell commands from the workflow YAML directly (e.g., `echo "Hello world"`).

### Notes

- No dependencies to install. No `package.json`, `requirements.txt`, or similar.
- The `issue_comment.yml` workflow uses `peter-evans/create-or-update-comment@v3` which only runs in GitHub Actions context.
