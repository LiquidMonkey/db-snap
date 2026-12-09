---
name: db-snap
description: How to run the `db-snap` CLI correctly from Claude Code — non-interactively, with the right site arg, flags and exit-code handling. Use this skill whenever you are about to save, restore, roll back, refresh or reset a local Drupal database in a Wodby/docker project, take a "backup" or "snapshot" of the DB before a risky step (drush updb, cim, migrations, module uninstall, upgrade), import a fresh production dump, or when the user mentions db-snap, snapshots, autosaves, `~/dumps`, or "put the DB back". Prefer it over hand-written `docker compose exec mariadb mysqldump|mysql` commands.
---

# Using db-snap from Claude Code

`db-snap` (`~/.local/bin/db-snap`) saves, restores and refreshes labeled MariaDB snapshots for local Wodby Drupal stacks, single-site or multisite. It wraps `docker compose exec mariadb mysqldump|mysql` and `drush`, validates every input, and autosaves the live DB before anything overwrites it. Use it instead of raw mysqldump/mysql: it has the safety rails already.

This file is about *running* the tool. To *change* the script, read `~/.local/share/db-snap/CLAUDE.md` instead.

## The one thing to know: your shell has no terminal

The Bash tool's stdin is not a tty. db-snap treats that as "no" for every prompt, prints `Aborted.` and exits 1. So a bare `db-snap restore before-upgrade` from Claude **never does anything**: it just aborts.

db-snap has two kinds of prompt, and they work differently without a terminal:

| Prompt | Shown for | Skipped by `-y` / `DB_SNAP_YES=1`? |
|---|---|---|
| **confirm** ("are you sure?") | restore, refresh, overwriting a snapshot on save, delete, clear | **Yes** |
| **ask** (the data itself may be wrong) | refresh falling back to `~/dumps/` (or, on multisite, `docker/database/`); dump missing the `-- Dump completed` trailer | **No, never** |

How to handle them:

- **confirm prompts:** add `-y` (allowed anywhere on the line). Only do this for an action the user asked for or clearly approved. `-y` replaces the user's "are you sure", so you are now the one who has to be sure.
- **ask prompts:** these exist because the dump may belong to another project or site, or may be cut off. Do **not** get round them with `yes |`, `echo y |`, `printf 'y\n' |` or similar. Stop, tell the user what db-snap warned about (the file name and why it is suspect), and let them decide. If they want to go ahead, they can run it themselves with `! db-snap refresh <site>` and answer the prompt, or put the right dump in the project's own dump dir so the fallback isn't needed.

Declined or missing `-y` looks like `Aborted. DB untouched.` (or plain `Aborted.`) with exit 1.

Output is plain text without a tty, so no color codes will show up. db-snap's own lines start with markers (`==>` steps, `ERROR:`, `WARNING:` and so on) that set them apart from drush/mysql output. Docker compose `level=warning` lines (unset env vars, obsolete `version`) are normal noise in many projects, not db-snap problems.

## Before running anything

1. **Run from the project root**, the dir that holds `.env` and `docker-compose.yml`/`compose.yml`. db-snap walks up from cwd to find it, so a subdir works too. Outside a project only `info`, `list`/`ls` (no arg, or `all`) and `delete` work.
2. **Find out whether it's multisite.** `db-snap __sites` prints one site key per line, or nothing on a single-site project (exit 0 both ways). It already leaves out `IGNORE_SITES` and non-site dirs, so use it rather than `ls web/sites`.
   - Multisite: every save/restore/refresh **needs** the site key as the last arg. Without it db-snap lists the sites and exits 1.
   - Single-site: **never** pass a site arg. It is rejected.
   - One line of output still means multisite, just with one site. Pass that key.
3. **Docker must be up.** db-snap calls `docker compose exec mariadb …` (and `php` for drush). If the stack is down, say so instead of retrying.

## Commands

```
db-snap save|snap   <label> [site] [-y]          Dump current DB → snapshot (-y overwrites an existing label)
db-snap restore     <label> [site] -y            Replace DB with snapshot (autosaves first)
db-snap refresh            [site|all] -y         Newest project dump → DB, then drush deploy (autosaves first)
db-snap list|ls            [site|all]            List snapshots; `all` = every project
db-snap info                                     Paths, project, config layers
db-snap delete|rm   <project> [site] [label] -y  Delete a snapshot, a site's snapshots, or a whole project's
db-snap clear              [site|all] [--rm] -y  Move docker/database dump files to ~/dumps/bin/ (--rm = delete)
```

Labels are given without `.sql.gz`, everywhere. Allowed characters: `[A-Za-z0-9._-]`, not starting with `.` or `-`, no `..`. Pick a descriptive one: `before-updb`, `pre-d11-upgrade`, `ticket-1234-start`. Don't start a label with `_autosave-`, because that prefix is pruned automatically.

### Typical non-interactive calls

```bash
# Safety net before a risky step (save doesn't prompt unless the label already exists)
db-snap save before-updb                  # single-site
db-snap save before-updb vw_base          # multisite

# Roll back (user asked for it)
db-snap restore before-updb vw_base -y

# Undo a restore/refresh: every DB replace autosaves first
db-snap ls vw_base                         # find _autosave-YYYYmmdd-HHMMSS
db-snap restore _autosave-20261209-141500 vw_base -y

# Fresh prod dump + drush deploy
db-snap refresh vw_base -y
db-snap refresh all -y                     # every subsite, one process each

# Delete one snapshot (check `db-snap ls` first)
db-snap info                               # "Project:" line = <project> arg
db-snap delete barkeuropa-202402 barkeuropa before-updb -y   # multisite: <project> <site> <label>
db-snap delete my-project before-updb -y                     # single-site: <project> <label>
```

### `delete` arguments

`delete` doesn't use cwd. It works on the snapshot store directly, so it takes the project explicitly. `<project>` is the project root's directory name, which `db-snap info` prints as `Project:`. What the rest means:

- `delete <project>`: every snapshot of the project
- `delete <project> <site>`: every snapshot of that site
- `delete <project> <site> <label>`: one multisite snapshot
- `delete <project> <label>`: one single-site snapshot. db-snap works out whether the second arg is a site dir or a snapshot, so here (unlike save/restore) a second arg is fine on single-site.

## Exit codes

| Code | Meaning | What to do |
|---|---|---|
| 0 | Done | Carry on |
| 1 | Nothing changed: aborted, bad arg, missing snapshot/dump, validation error | Read the message. `Aborted.` without a tty means `-y` is missing or an *ask* prompt was declined (see above) |
| 2 | **`refresh` only:** the DB *was* replaced, but `drush deploy` failed | Don't treat it as "nothing happened". The site has the new data but updb/cim did not fully apply. Show the drush error and fix forward (`drush -l <site> updb -y`, `cim -y`), or restore the autosave |

`refresh all` exits with the worst result over all sites (1 beats 2). Read the per-site output to see which site failed.

## What happens behind the scenes (so you don't do it twice)

- **Autosave:** `restore` and `refresh` dump the live DB to `_autosave-<timestamp>` before dropping it. The newest 3 per site are kept. There's no need to `save` right before a `restore` just to be safe. Do still save under a *meaningful* label before a risky non-db-snap step (updb, migration, uninstall), because autosaves rotate out. `DB_SNAP_NO_AUTOSAVE=1` turns it off: only use that if the user asks for it.
- **`restore` and `refresh` already run `drush cr`.** Don't clear caches again afterwards.
- **`refresh` already runs `drush deploy`** (updb + cim + cr + deploy hooks). Don't run `drush updb`/`cim` again afterwards unless exit code 2 tells you to.
- **Where refresh looks for dumps,** first non-empty dir wins and the newest file in it is used: `docker/database/databases/<db_name>/` → `docker/database/` → `~/dumps/`. A missing dump gives exit 1 with that list. Ask the user to download one; don't go looking for dumps elsewhere on disk.
- **`clear` moves project dump files**, not snapshots, to `~/dumps/bin/<project>[/<site>]/`. Only run it when asked.

## Destructive scope: check with the user first

Even with `-y` available, confirm with the user before you run:

- `delete`, especially `delete <project>` or `delete <project> <site>`, which removes every snapshot below it. Run `db-snap ls` first and say what will go.
- `refresh all` or `clear all` when they only mentioned one site.
- `clear --rm`, which deletes outright instead of moving to the bin.
- Any restore/refresh the user didn't ask for. Saving a snapshot proactively is fine and cheap. Replacing their DB is not.
