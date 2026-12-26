# GitHubSecurityAudit
Scans all my github repositories to verify that dependabot is enabled and working.

## Usage

```bash
uv run audit.py                 # summary table of every non-archived repo you own (forks included)
uv run audit.py --csv audit.csv # also write the full per-repo detail to a CSV file
```

`audit.csv` in this repo holds the latest results and is committed on purpose. It includes private repo names and their alert counts.

### Scope

- **Repos:** only repos you own. Archived repos are skipped; forks are included.
- **Checked:** Dependabot alerts and security updates. Version updates (`dependabot.yml`) are out of scope for now.
- **Repos with nothing to scan:** a repo where the dependency graph finds no dependencies is N/A if the graph did find manifest files and they just list none (e.g. a `.csproj` with no NuGet packages; a `.sln` isn't a manifest). If it finds no manifests at all, the repo is FAIL, with two exceptions that make it N/A:
  - it contains a project type Dependabot can't scan (currently Unity), or
  - it has no dependencies by design (e.g. data files only) and you've given it the `no-dependencies` [topic](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics). The audit checks that this is still true: if GitHub's language stats show any code (they ignore data and prose such as JSON, CSV and Markdown), the repo is FAIL (if that code is only helper scripts that launch locally installed tools, exclude them from the stats in the repo's `.gitattributes`, e.g. `*.bat linguist-detectable=false`); if the dependency graph finds dependencies, it's audited normally and WARN until you remove the topic.
- **Not checked:** malware alerts. GitHub's API can't tell whether they're turned on, and there's no account-wide setting for them, so check each repo's Settings → Code security page.

### Statuses

Each repo gets a status:

| Status | Meaning |
| --- | --- |
| ❌ FAIL | Dependabot alerts or security updates are off, the dependency graph is off or finds no manifests (see Scope for exceptions), the last Dependabot run failed, or there are open critical/high alerts. |
| ❓ ERROR | A check couldn't run, usually because the token is missing a permission (the Problems column says which), or because GitHub kept rate-limiting it. The script waits and retries rate-limited requests a few times first; if one still fails, run the audit again later or with fewer `--workers`. |
| ⚠️ WARN | Open medium/low alerts, security updates paused, a Dependabot PR open for more than 30 days, a manifest the dependency graph can't parse or that's too large for it, or a `no-dependencies` repo whose dependency graph found dependencies. |
| ➖ N/A | Dependabot has nothing to scan in this repo: it has no ecosystems Dependabot supports, and either manifests that list no dependencies, only a project type it doesn't support (currently Unity), or the `no-dependencies` topic and no code. Settings problems still make it FAIL. |
| ✅ OK | None of the above. |

The script exits with code 1 if any repo is FAIL or ERROR.

### Columns

Summary table columns (`?` or `n/a` means the value couldn't be read; see the Problems column):

| Column | Meaning |
| --- | --- |
| Repository | Repo name; forks are marked `(fork)`. |
| Status | See above. |
| Alerts on | Whether Dependabot alerts are enabled. |
| Sec. updates | Whether Dependabot security updates are enabled (`paused` if GitHub has paused them, e.g. after many unmerged PRs). |
| Ecosystems | Package ecosystems the dependency graph found, which are what Dependabot alerts cover. `—` means none were found. Project types Dependabot can't scan are shown dimmed as `(unsupported)`, e.g. `nuget, unity (unsupported)` for a Unity project that also uses NuGet packages. |
| Open alerts | Open Dependabot alerts by severity: **C**ritical, **H**igh, **M**edium, **L**ow. |
| Last run | How long ago Dependabot last ran any job in the repo (from its built-in GitHub Actions runs), marked `✗` if that run failed. See below for `none`. |
| Problems | Every reason behind the status, plus notes, e.g. the Unity editor version for Unity projects. |

**About `Last run` and `none`:** GitHub doesn't publish when Dependabot last scanned a repo for alerts, so this column shows the closest available signal: the most recent Dependabot job. There are two kinds:

- **Graph updates** (`update-graph`): Dependabot re-resolves the repo's dependencies so the dependency graph, and therefore alerts, stay current. These run routinely, but only for ecosystems where GitHub can't read the full dependency list straight from the files (for example, pip projects without a lock file).
- **Security updates** (`dependabot-updates`): Dependabot opens a PR to fix an alert. These run only when there is an alert to fix and security updates are on.

So `none` is normal for a repo whose dependencies GitHub reads directly from its files and that has no fixable alerts, and on its own it isn't a problem. It's worth a look if the repo has open alerts and security updates are on but `Last run` is still `none`, or if a run failed (`✗`). The CSV (`--csv`) also has the exact run timestamp, job type and conclusion, plus the count and age of open Dependabot PRs.

The CSV's `manifests` column lists the manifest files the dependency graph found, including ones with no dependencies. They come from GitHub's GraphQL `dependencyGraphManifests` field, because the dependency graph's SBOM only lists packages.

### Token

The script reads a read-only token from `DEPENDABOT_AUDIT_TOKEN`. (The `GITHUB_TOKEN` that Codespaces provides only covers this repo, so it can't be used.)

1. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new):
   - **Resource owner:** your account. **Repository access:** All repositories.
   - **Repository permissions, all Read-only:** Administration, Contents, Dependabot alerts, Actions, Pull requests. (Metadata is added automatically.)
2. Make it available as `DEPENDABOT_AUDIT_TOKEN`, either by running `export DEPENDABOT_AUDIT_TOKEN=...` in the terminal or by adding it as a [Codespaces secret](https://github.com/settings/codespaces) for this repo, then rebuilding the codespace.

"Administration: read" is needed because GitHub only shows whether Dependabot alerts and security updates are enabled to tokens that can read repository settings. Read-only access can't change those settings.

## Development environment

This repo includes a [dev container](.devcontainer/devcontainer.json) with Python 3.12, [uv](https://docs.astral.sh/uv/), the GitHub CLI, and [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).

- **Codespaces:** on GitHub, choose **Code → Codespaces → Create codespace on main**, then open it in VS Code.
- **Local VS Code:** install the Dev Containers extension and run **Dev Containers: Reopen in Container**.

On first start the container installs uv and creates `.venv` (running `uv sync` once a `pyproject.toml` exists). Add dependencies with `uv add <package>` and run code with `uv run`. Run `claude` in the terminal (or open the Claude Code panel) and sign in.

Lint and format with `uvx ruff check audit.py` and `uvx ruff format audit.py`.

## Fixing alerts (recommended process)

This is optional and a draft, to be revised as more repos are updated. The goal is that most fixes are just merging Dependabot's PRs, with manual work only for the unusual cases.

### One-time setup per repo

1. **Add CI that runs the code.** At minimum, install from the lock file (`uv sync --locked`, `npm ci`) and import or build the project. Add a short smoke test where you can. A green check that runs nothing proves nothing.
2. **Group Dependabot's security PRs** with a `.github/dependabot.yml`, so a stale repo gets one PR per ecosystem instead of many conflicting ones:
   ```yaml
   version: 2
   updates:
     - package-ecosystem: uv
       directory: /
       schedule:
         interval: weekly
       open-pull-requests-limit: 0  # security updates only, no routine version bumps
       groups:
         security:
           applies-to: security-updates
           patterns: ["*"]
   ```
3. **Add any secrets CI needs as Dependabot secrets** (Settings → Secrets and variables → Dependabot). Workflows on Dependabot PRs can't see the repo's normal Actions secrets, or keep CI from calling live APIs.
4. **Optional: auto-merge.** Make the CI check required on the default branch and enable auto-merge on Dependabot PRs, so patch and minor updates merge on their own once CI passes.

### Routine

- **Merge Dependabot PRs when CI passes.** Review major-version bumps before merging.
- **Rerun the audit** after merging. Alerts only close once the fix is on the default branch.

### When Dependabot can't fix it

The audit flags these cases: a failed Dependabot run (`✗` in `Last run`), a Dependabot PR open more than 30 days, or alerts that stay open.

- **Refresh the lock file yourself:** `uv lock --upgrade`, then `uv sync`. This stays within the ranges in `pyproject.toml`. Dependabot closes its own PRs once the default branch has the same or newer versions; if it's slow, close them with an `@dependabot close` comment.
- **Direct dependency capped by its range:** raise the floor with `uv add 'pkg>=X'` and lock again.
- **Transitive dependency held back:** don't add it to `[project] dependencies`, since your code doesn't use it directly. Set a floor without making it a dependency, and remove it once the parent package catches up:
  ```toml
  [tool.uv]
  constraint-dependencies = ["pkg>=X"]
  ```
- **Check before pushing:** `uv export --frozen --no-hashes -o /tmp/req.txt && uvx pip-audit -r /tmp/req.txt --no-deps --disable-pip` (or `npm audit`). pip-audit uses a different advisory database from Dependabot, so the audit after pushing is the real check.
- **Forks:** syncing with upstream usually beats merging Dependabot PRs, since commits of your own turn future syncs into merges.
