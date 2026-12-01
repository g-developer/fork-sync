# fork-sync

Cloud-hosted GitHub Actions scheduler that automatically keeps [`g-developer/persona`](https://github.com/g-developer/persona) and [`g-developer/persona-extensions`](https://github.com/g-developer/persona-extensions) synced with upstream `nwverse/*@main` every 30 minutes (`17,47 * * * *`, off-peak) with **zero commits added** to either fork.

## How It Works

1. Runs on GitHub Actions (`ubuntu-latest`) via [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) every 30 minutes (`17,47 * * * *`, avoiding `:00`/`:30` queue congestion) or manually via `workflow_dispatch`.
2. Compares `g-developer/<repo>@main` against `nwverse/<repo>@main`.
3. When upstream is ahead (`ahead_by > 0`), calls GitHub's official `POST /repos/g-developer/<repo>/merge-upstream` endpoint (`{"branch": "main"}`) to fast-forward (or merge cleanly without touching fork history unnecessarily).
4. On merge conflict (`HTTP 409`), creates a deduplicated `[Conflict] g-developer/<repo>@main` issue in this repository with compare and run links, and auto-closes it once `main` is synced again.

## One-Time Setup (`FORK_SYNC`)

1. Create a Fine-Grained Personal Access Token at <https://github.com/settings/personal-access-tokens/new>:
   - **Repository access**: `Only select repositories` -> select:
     - `g-developer/persona`
     - `g-developer/persona-extensions`
   - **Repository permissions**:
     - `Contents`: **Read and write**
     - `Workflows`: **Read and write** *(required when upstream modifies `.github/workflows/*.yml`)*
     - `Metadata`: **Read-only** (selected automatically)
2. Add the token as an Actions repository secret named `FORK_SYNC` at <https://github.com/g-developer/fork-sync/settings/secrets/actions/new> (or via `gh secret set FORK_SYNC --repo g-developer/fork-sync`).

> **Note:** GitHub Actions automatically disables scheduled workflows on a repository after **60 days without repository activity**. Trigger `workflow_dispatch` or push a minor commit before 60 days if needed.
