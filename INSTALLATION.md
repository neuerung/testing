# PWG 4.0 — Restore on a new laptop and a new platform

Backup taken 2026-12-10 on laptop CBLLAP2296. On the new laptop there is **no access** to the old
GitLab (`code.celebaltech.com`, project 1825), the old ADLS (`schwabdldevsa`) or the old
Databricks workspaces. Everything is rebuilt in **new locations that you give at restore time**
(table in Part B). The zips are self-contained: no `git pull` or `checkout` from the old GitLab.

Every zip is at most 19 MB.

| Zip | Unzip into | Holds |
|---|---|---|
| `pwg_v1_2026-12-10.zip` | `C:\` | `C:\pwg_v1` — command center `v17-py` (code, CLAUDE.md, assets, grading notes) |
| `pwg4.0_2026-12-10.zip` | `C:\` | `C:\pwg4.0` — git repo with full history; `develop` checked out |
| `claude_2026-12-10_part1of2.zip` | `C:\Users\<you>\` | Claude memory, settings, skills, `pwg-tools\`, `machine-config\`, this file, part of the session history |
| `claude_2026-12-10_part2of2.zip` | `C:\Users\<you>\` (same place) | the rest of the Claude session history |

The repo's 4 environment branches in the zip: `develop 81abee8` (holds MRs !333–!347, not yet
promoted), `test d236694`, `uat efc8e24`, `main a76c73c`. `v17-py` = `develop` file for file.

> **Keep the zips private** — they hold the old GitLab PAT and old Databricks `dapi` tokens
> (both useless on the new platform, but still secrets).

> **Not in any zip: the raw data.** The source files live only in the old ADLS containers
> `raw-3`, `raw-10`, `raw-100`, `raw-1000` (Batch1–3 files, `*_audit.csv`,
> `expected_gold_counts.csv`, `BatchN_checksum_fast.sha256`). Without them the pipeline cannot
> run on the new platform. Copy them out **while the old laptop still has access**, or get them
> from whoever owns `schwabdldevsa`.

Left out on purpose: `pwg_v1\archive` (May Claude history), `pwg_v1\.venv`, `.databricks` deploy
caches, `__pycache__`, logs, `grading\tmp`, `pwg4.0\tmp` + `output` (personal files), Claude's
login token and caches.

---

# Part A — Laptop (tools, folders, Claude)

## A1. Python 3.12.10 (machine-wide, `C:\Python`)
1. Install `python-3.12.10-amd64.exe` (python.org) → *Customize* → *Install for all users*, *Add to PATH*, location `C:\Python`.
2. `python --version` → `Python 3.12.10` (no `python3` command).
3. Packages (177, incl. pytest, PyYAML, requests, pandas):
   ```
   python -m pip install --upgrade pip
   python -m pip install -r "%USERPROFILE%\pwg-tools\requirements-machine-python.txt"
   ```
   Never `pip install databricks-cli` (old package, shadows the real CLI) or `pyspark` next to databricks-connect.

## A2. Git (machine-wide, `C:\Git`)
1. Git for Windows 2.56+ to `C:\Git` (Git Credential Manager on).
2. `git config --system --add safe.directory C:/pwg4.0`
3. Identity: `git config --global user.name "..."`, `git config --global user.email "..."`.
   (`machine-config\.gitconfig` is the old file — it only has a credential block for the old GitLab.)

## A3. Node.js 24 + Claude Code
1. Node.js 24 LTS. Optional old layout: machine env `NPM_CONFIG_PREFIX=C:\npm`, `C:\npm` on machine PATH.
2. `npm install -g @anthropic-ai/claude-code` → `claude --version` (old laptop: 2.1.336).

## A4. Databricks CLI v1.28.0 + Azure CLI
1. Databricks CLI **v1.28.0** `windows_amd64` from https://github.com/databricks/cli/releases → unzip to `C:\Tools\databricks_cli_128\` (path used by CLAUDE.md, `deploy.sh`, `.gitlab-ci.yml`). Put it on the **machine** PATH (the CI runner needs it).
2. Azure CLI → `az login` (new tenant/subscription).
3. `%USERPROFILE%\.databrickscfg` — after Part B2 create the 4 profiles (`machine-config\.databrickscfg` shows the old layout):
   ```
   [dev]
   host      = https://<NEW_DEV_HOST>
   auth_type = azure-cli
   ```
   (same for `test`, `uat`, `prod`). Check with `databricks current-user me -p dev`.
   Run CLI commands from `C:\pwg4.0` or `C:\pwg_v1\v17-py`, never from `C:\pwg_v1` (its old `databricks.yml` overrides the host).

## A5. Restore the folders (no pull, no checkout)
1. Unzip `pwg_v1_…zip` and `pwg4.0_…zip` into `C:\`.
2. `cd C:\pwg4.0 && git status` → *On branch develop, nothing to commit*; `git log -1 --oneline` → `81abee8`.
3. Remove the old remote (its URL carries the old PAT): `git remote remove origin`.
4. Optional, Databricks Connect locally: `python -m venv C:\pwg_v1\.venv` then
   `C:\pwg_v1\.venv\Scripts\python -m pip install -r "%USERPROFILE%\pwg-tools\requirements-pwg_v1-venv.txt"`.

## A6. Restore Claude Code
1. Unzip **both** `claude_…_part1of2.zip` and `claude_…_part2of2.zip` into `C:\Users\<you>\` → `.claude\`, `pwg-tools\`, `machine-config\` (each part is a normal zip; no file is in both).
   Memory is keyed by folder path — it loads only with the project at `C:\pwg_v1\v17-py`.
2. `claude` → log in. Re-install plugins (already enabled in settings.json):
   ```
   claude plugin marketplace add blader/humanizer
   claude plugin install databricks@claude-plugins-official
   claude plugin install playwright@claude-plugins-official
   claude plugin install mattpocock-skills@claude-plugins-official
   claude plugin install superpowers@claude-plugins-official
   claude plugin install humanizer@humanizer
   ```
   `impeccable` comes back via `.claude\skills\impeccable`.
3. **Always start Claude from `C:\pwg_v1\v17-py`.** Old sessions: `claude --resume`.

---

# Part B — New platform

## B1. The new locations (fill in, then give this table to Claude)

| Item | Old value (for reference) | New value |
|---|---|---|
| GitLab server | `https://code.celebaltech.com` | |
| GitLab project path + ID | `celebal-lne-individual/sylvester.fernandes_celebaltech.com/pwg`, ID 1825 | |
| GitLab PAT (`api`, `read/write_repository`) | in `config.yaml > environment.gitlab.pat` | |
| Azure subscription / resource group | `CelebalTech-Sponsorship-17_1` / `data-schwab-retailbrokerage-dev-rg` | |
| ADLS storage account | `schwabdldevsa` | |
| Raw containers (SF 3/10/100/1000) | `raw-3`, `raw-10`, `raw-100`, `raw-1000` | |
| DEV workspace host | `adb-7405607796979502.2.azuredatabricks.net` | |
| TEST workspace host | `adb-7405605402483335.15.azuredatabricks.net` | |
| UAT workspace host | `adb-7405613544574974.14.azuredatabricks.net` | |
| PROD workspace host | `adb-7405612925595587.7.azuredatabricks.net` | |
| Catalogs dev/test/uat/prod | `charles_schwab_retailbrokerage_{dev,test,uat,prod}` | keep or new |
| Workspace user (Git Folder path `/Repos/<user>/pwg`) | `sylvester.fernandes@celebaltech.com` | |
| DEV all-purpose cluster ID | `1201-101253-iqwu86fv` (pwg-dev) | |
| DEV SQL warehouse ID | `0897b0e94f2f8156` | |
| Secret scope name | `charles-schwab-secret-scope` | |
| Alert / stakeholder e-mails | env vars `PWG_ALERT_EMAIL`, `PWG_STAKEHOLDER_EMAILS` | |

POC-only sources (owned by others; new copies or access needed, else those POCs stay blocked):
Azure SQL `charlesschwabbserver.database.windows.net` / `charlesschwabdb` (POC 02/05/07),
Event Hub `eventhub-charles-schwab` (POC 04/07/09), SFTP (POC 03), the CustomerMgmt API (POC 08),
Azure Data Factory (POC 07).

## B2. Azure + Databricks (build in this order)
1. **ADLS Gen2** storage account (hierarchical namespace on) + one container per scale factor; upload the raw data with the same folder layout (`Batch1/`, `Batch2/`, `Batch3/` + audit/checksum/CSV files at the container root, exactly as copied — never add files to a Batch folder: the integrity check compares file count, size and MD5).
2. **4 Databricks workspaces** (Premium; DEV/TEST/UAT/PROD). Old layout: all 4 on **one Unity Catalog metastore**, every workspace sees all catalogs (`config.yaml` relies on this for cross-env checks).
3. **Unity Catalog**: Access Connector (managed identity) with *Storage Blob Data Contributor* on the storage account → storage credential → external location(s) for the raw containers → the 4 catalogs. The pipeline creates its own schemas (`landing`, `bronze`, `staging`, `silver`, `gold`, `semantics`, `operations`, `checkpoint`, `quarantine`, `published`) and the landing Volume.
4. **Groups**: your user in `admins` in every workspace (row filters and PII masks admit `admins`; the pipeline runs as you).
5. **DEV cluster** `pwg-dev`: all-purpose, D4as_v5, 1 worker, DBR 18.x (scala 2.13), single-user, auto-terminate 30 min. TEST/UAT/PROD use job clusters from `databricks.yml` (TEST 18.x, UAT/PROD 18.x-photon).
6. **SQL warehouse** in DEV (old: PRO 2X-Small, autostop 10) — used by dashboards/apps.
7. **Secret scope** (POCs only) with keys `jdbc-user`, `jdbc-password`, `consumer-connection-string`; scope `pwg` key `gitlab_pat` (auto_promote fallback).
8. **Git integration** per workspace: *Settings → Linked accounts* → GitLab (or GitLab Enterprise Edition) + new PAT.
9. PATs for CI: one `dapi` token per workspace.

## B3. New GitLab project
1. Create an **empty** project `pwg`; default branch `develop`; protect `develop`, `test`, `uat`, `main` (push: No one, merge: Maintainers).
2. Push the history:
   ```
   cd C:\pwg4.0
   git remote add origin https://<NEW_GITLAB>/<group>/pwg.git
   git push -u origin develop test uat main
   ```
   (credential manager asks once: user + PAT as password). The other 171 local branches are merged feature branches; push them only if wanted (`git push origin --all`).
3. CI/CD variables (masked): `DEV_DATABRICKS_HOST`, `DEV_DATABRICKS_TOKEN`, and the same for `TEST_`, `UAT_`, `PROD_` (hosts as `https://…`).
4. **Runner** (this laptop, shell executor): project → *Settings → CI/CD → Runners → New project runner*, Windows, **Run untagged jobs** on. Elevated:
   ```
   mkdir C:\GitLab-Runner; cd C:\GitLab-Runner      # save gitlab-runner-windows-amd64.exe as gitlab-runner.exe
   .\gitlab-runner.exe register --non-interactive --url https://<NEW_GITLAB> --token glrt-XXXX --executor shell --shell powershell --name pwg-laptop-runner
   ```
   Add to `[[runners]]` in `config.toml` (reference: `machine-config\gitlab-runner\config.toml`):
   ```
   pre_clone_script = "git config --global core.longpaths true"
   pre_build_script = "$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine')"
   ```
   then `.\gitlab-runner.exe install` and `.\gitlab-runner.exe start`.

## B4. Point the code at the new platform (Claude does this, one MR)
Start Claude in `C:\pwg_v1\v17-py` and say:
> *"Read CLAUDE.md and your memory. We are on a new laptop and a new platform. New locations: (paste the B1 table). Replace every old value in v17-py, copy to C:\pwg4.0, and open one MR to develop on the new GitLab. Then update CLAUDE.md and your memory."*

What has to change — counted in the repo on 2026-12-10 (so nothing is missed):

| Old value | Refs | Main files |
|---|---:|---|
| catalogs `charles_schwab_retailbrokerage_*` | 193 | `databricks.yml` (116), `resources/genie/pwg_dev.geniespace.json` (29), `config.yaml` |
| user `sylvester.fernandes@celebaltech.com` (`/Repos/<user>/pwg`) | 159 | `databricks.yml` (148), `config.yaml > workspace.path` |
| raw containers `raw-3/10/100/1000` | 108 | `CLAUDE.md`, `databricks.yml`, stages, tests |
| cluster IDs (`1201-101253-iqwu86fv` + 4 deleted ones) | 89 | `databricks.yml` (80), `config.yaml`, `ci/rollback.py` |
| workspace hosts `adb-…` | 33 | `.gitlab-ci.yml`, `.mcp.json`, `config.yaml`, `ci/repair.py`, `ci/rollback.py`, `CLAUDE.md` |
| storage account `schwabdldevsa` | 22 | `databricks.yml`, `config.yaml`, `tests/conftest.py`, `tests/unit/test_env_parity.py`, POC 01 |
| secret scope `charles-schwab-secret-scope` | 22 | POC configs, `databricks.yml`, `POC_EXERCISES.md` |
| Databricks `dapi` tokens | 12 | `.mcp.json`, `ci/repair.py`, `ci/rollback.py` |
| old GitLab / project 1825 | 10 | `config.yaml`, `ci/promote.py`, `frameworks/post/auto_promote.py`, `.mcp.json`, `tests/unit/test_ci_promote.py` |
| SQL warehouse `0897b0e94f2f8156` | 2 | `config.yaml`, `databricks.yml` |
| job / Git Folder / run IDs | ~69 | mostly `CLAUDE.md` (history) — new IDs after the first deploy |

The helper scripts in `pwg-tools` read the GitLab API URL, project ID and PAT from
`C:\pwg4.0\config.yaml > environment.gitlab`, so they work once that MR's values are on disk.

## B5. Deploy and first run
1. **Git Folders** (each workspace, same path as before so jobs find their notebooks):
   ```
   databricks repos create https://<NEW_GITLAB>/<group>/pwg.git gitLabEnterpriseEdition --path /Repos/<NEW_USER>/pwg -p dev
   databricks repos update <id> --branch develop -p dev
   ```
   (`gitLab` instead of `gitLabEnterpriseEdition` for gitlab.com; `test`/`uat`/`main` for the other envs.) Put the 4 IDs into `CLAUDE.md` and `config.yaml > git_folder_repo_id`.
2. **Bundle**: `C:\Tools\databricks_cli_128\databricks.exe bundle deploy --target dev -p dev` (from `C:\pwg4.0`), or merge to develop and let CI `deploy_dev` do it. First deploy on a new workspace creates every job; note the new job IDs.
3. **First DEV run** — Claude must ask you for the mode (CLAUDE.md rule 15): `force_fresh=true`, `framework_mode`, `run_phases`. Pass: `validate_gold_audit` 16/16 exact against `expected_gold_counts.csv` (raw-3).
4. Then TEST → UAT → PROD the usual way (promotion MRs by hand, `deploy_uat`/`deploy_prod` and every `run_*` played manually).

## B6. Verify
```
cd C:\pwg_v1\v17-py
set PYTHONUTF8=1
python -m pytest tests/unit -q -p no:cacheprovider
C:\Tools\databricks_cli_128\databricks.exe bundle validate --target dev -p dev
```
Before the platform change (2026-12-10): `504 passed, 11 skipped, 349 errors` (the errors are
local Spark-session fixtures — known). Some unit tests assert old names (e.g. catalog, storage
account, project 1825); the B4 MR must update them too.

---

## Helper scripts (`%USERPROFILE%\pwg-tools\`)

| File | Use |
|---|---|
| `mr_create_merge.py <branch> <msgfile> [--no-merge]` | open the MR to develop and merge it |
| `wait_deploy.py <merge_sha>` | wait for CI `deploy_dev` of that commit (prints the log on failure) |
| `poll_run.py <run_id>` | poll a one-time Databricks run (profile `dev`) until it ends |
| `probe_submit_template.json` | `jobs submit` template — set the new DEV cluster ID |
| `requirements-*.txt` | package lists for A1 and A5.4 |

## Where things stood (2026-12-10, old platform)
- `develop`: MRs !333–!347 (rename cleanup, DLT→SDP, POC 01–11 fixes), deployed on old DEV; TEST/UAT/PROD not promoted.
- Validated on the old platform: DEV SF=3, TEST SF=10, UAT SF=100 — 0/81 gold count mismatches; PROD SF=1000 deployed, never run.
- POCs fixed, none run. Details: Claude memory (`.claude\projects\C--pwg-v1-v17-py\memory\MEMORY.md`) and `v17-py\CLAUDE.md`.
