# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

**One repository, `sisyphosloughs/backup-scripts`**, holding five independent
modules, the library they share, and the wrapper that chains them:

| Path | Role |
|---|---|
| `lib/runlib/` | shared Bash library, published as `sisyphosloughs/runlib` |
| `backup-docker-db/` | dumps Docker stack databases into a staging directory |
| `backup-tar/` | one compressed tar archive per configured path |
| `backup-restic/` | backs up local directories into restic repositories, local or remote |
| `backup-rclone-sync/` | mirrors trees with rclone: pulls a remote tree into local staging (writes a marker there, reads the source's marker first) or pushes a local tree to a cloud |
| `backup-dav/` | exports Nextcloud calendars, tasks and address books over CalDAV/CardDAV into staging (`backup-dav.sh`) and mirrors that export into a Baïkal warm standby (`backup-dav-standby.sh`); `baikal/` holds the standby's image, `docs/concept-backup-dav.md` the design |
| `backup-wrapper.example.sh` | template for the scheduler's entry point; the live `backup-wrapper.sh` is host-local (gitignored, but synced by mutagen, see below) and calls that host's stages in order by absolute paths, with no error handling between stages |
| `backup-restic/repair-repo.sh` | **manual** runs as root: checks and repairs one repository from `repos.conf`, asking before each change |
| `backup-restic/backup-restic-wrapper.sh` | **manual** runs only: re-execs itself inside tmux and prompts for `RCLONE_CONFIG_PASS`; cron does not use it |
| `telegram.conf` | bot token + chat id for the whole host, `0600`, in the collection root next to the modules (from `telegram.conf.example`); gitignored like every `*.conf`, synced by the current mutagen configuration, read via `TELEGRAM_CONF` in each `global.conf` |

The first three modules (`backup-docker-db`, `backup-tar`, `backup-restic`) were separate repositories until the monorepo import; wording
that still says “this repo” in a module README means the module.

runlib is bound **once**, as the submodule `lib/runlib/`. All modules load
it from there (`$ROOT_DIR/lib/runlib/runlib.sh`, with
`ROOT_DIR="$(cd "$SCRIPT_DIR/.." && pwd)"`). It used to be a separate submodule
per module as well; that allowed diverging pointers, which would have
broken the one property the shared library exists for.

**A module directory is therefore not standalone-deployable.** It needs its
sibling `lib/`. Anything that copies a module — a throwaway test copy, a rollout
to another host — has to take `lib/` along.

## The development environment is unusual — read this first

On the development machine (macOS) there is one clone with **one git worktree
per host**, each on its own branch and each mirrored to its host by mutagen:

| Local path | Branch | Synced to | Host |
|---|---|---|---|
| `~/Git/backup-scripts` | `main` | — | shared rules; no sync |
| `~/Work/backup-scripts-milos` | `host/milos` | `milos:~/backup-scripts` (= `/home/shanty/backup-scripts`) | the live copy root's cron runs |
| `~/Work/backup-scripts-ikaria` | `host/ikaria` | `ikaria:/volume1/scripts/backup-scripts` | Synology NAS |

**Saving a file in a host worktree changes that host within seconds** — on
milos that is the code the next 01:00 cron run executes. Commit and push from
the worktree as usual; nothing on the host needs a `git pull` for the files to
arrive.

The session is defined by the worktree's own `mutagen.yml` (gitignored;
derived from the versioned `mutagen.example.yml`). Check with
`mutagen sync list` first: resume a paused session with `mutagen sync resume
<name>`, and use `mutagen project start` only when no session exists.

**The live `mutagen.yml` files deviate from the template.** The template
excludes `*.conf`, `backup-wrapper.sh` and `logs/`; both worktrees have the
`*.conf` exclusion commented out and do not list the wrapper. So live
configuration, `telegram.conf` (bot token) and `backup-wrapper.sh` are synced in
both directions: copies lie in the worktrees, and editing them there changes the
host. They remain gitignored.

| | `backup-scripts-ikaria` | `backup-scripts-milos` |
|---|---|---|
| Mode | `two-way-resolved`: on a conflict the **local** side wins silently | default (`two-way-safe`): conflicts are reported, nothing is overwritten |
| Excluded secrets | `repo.password`, `*.netrc`, `secrets/` | `repo.password` |
| Excluded run output | `backup-docker-db/logs/`, `backup-restic/logs/`, `.lock`; the other `logs/` directories arrive locally | every `logs/` |

No milos session existed on 2026-12-24. On ikaria, a stale local configuration
file can therefore overwrite a newer one on the host after a pause; compare both
sides before resuming.

Both exclude these, and the reasons matter:

- `.git` — git state stays separate per side. mutagen's `vcs: true` only ignores
  `.git` *directories*; in a worktree `.git` and `lib/runlib/.git` are *files*,
  so without the explicit pattern they conflict with the host's.
- `mutagen.yml`, `mutagen.yml.lock` — each side keeps its own; an older sync
  configuration still lies around on milos. The template is not ignored and
  reaches the host like any other versioned file.

milos also holds a real git clone (remote over SSH, but milos has **no GitHub
key**; for a pull there use
`git -c url."https://github.com/".insteadOf=git@github.com: pull --ff-only`).
ikaria's copy is sync-only, not a clone. Check `mutagen sync list` for conflicts
after anything was changed on the host side.

A fresh worktree has an empty `lib/runlib/` until `git submodule update --init`
is run in it — and mutagen then copies that empty directory to the host, where
no script can start. `shellcheck -x` cannot follow the runlib `source` without it
either.

**The data does not exist on the development machine.** Docker, the containers,
`/srv/backup` and restic live only on the hosts; the configurations in the
worktrees are synced copies of the hosts' files.
Anything you want to verify has to run there:

```bash
ssh milos '<command>'          # BatchMode key auth; user shanty; no passwordless sudo
ssh ikaria '<command>'         # BatchMode key auth; user bbruecker; no passwordless sudo
```

The hosts differ more than the code assumes:

| | milos | ikaria |
|---|---|---|
| System | Ubuntu 24.04 | Synology DS720+, DSM (kernel 4.4) |
| Scheduling | root's crontab, 01:00 → `backup-wrapper.sh` | no `crontab` binary; DSM Task Scheduler (`synoschedtask` entries in `/etc/crontab`), 01:15 → `backup-wrapper.sh` |
| Stages in the wrapper | docker-db, tar, restic | dav, dav-standby, docker-db, restic (rclone-sync commented out) |
| bash | 5.2 | 4.4 |
| Tools | `docker`, `restic`, `rclone`, `rsync` in `/usr/bin` | `docker` and `restic` (0.19, package) only at `/usr/local/bin`, not on a non-login `PATH`; `rclone` 1.74, `rsync`, `jq`, `flock` in `/usr/bin` |
| SSH | reachable from ikaria as `shanty` (ikaria's key is authorised); `shanty` is **not** in group `nape`, so it cannot read `/srv/backup/*` — a pull of those trees needs that group membership on milos | cannot SSH to itself; no `milos` alias in its ssh config (use the full hostname from `ssh -G milos` on the Mac) |
| Backup paths | `/srv/backup/...` | no `/srv`; staging is `/volume1/backup/staging` |

The template default `BACKUP_BASE="/srv/backup/tar"` is a milos path and does
not work on ikaria as is. Host-specific adaptations belong on that host's
`host/*` branch, shared changes on `main`; the wrapper itself is not versioned
at all (see the table above).

mutagen does not carry ownership and mode 1:1: files it creates get `0600`
(directories `0700`), only the executable bit is transferred. The "log file is
`chmod 644`" promise below is about files the scripts create, not the synced
tree.

Running the scripts in place on the host as `shanty` fails. The `logs/`
directories are `shanty`-owned, but they hold `root`-owned files from cron runs,
including the `.lock` that `acquire_lock` opens. On ikaria,
`backup-docker-db/logs/` and `backup-restic/logs/` are `root`-only (`0700`). On
top of that, `prepare_*_dir`
chgrps to `nape`. The working recipe is a throwaway copy with fresh `logs/` and
the group changed to `shanty` (`BACKUP_GROUP` in `backup-tar`, `STAGING_GROUP` in
`backup-docker-db`).

The copy has to keep the collection's shape — module directory *and* `lib/`
next to each other — because the script resolves runlib as `../lib/runlib`:

```bash
ssh milos 'T=$(mktemp -d); mkdir -p "$T/x"
  cp -a /home/shanty/backup-scripts/backup-tar /home/shanty/backup-scripts/lib "$T/x/"
  rm -rf "$T/x/backup-tar/logs"; mkdir -p "$T/x/backup-tar/logs"
  sed -i "s/^BACKUP_GROUP=.*/BACKUP_GROUP=\"shanty\"/" "$T/x/backup-tar/global.conf"
  "$T/x/backup-tar/backup-tar.sh" --list; rm -rf "$T"'
```

This applies to `backup-restic` as well, since its `logs/.lock` is `root`-owned too.
Because the worktree is synced, uncommitted local changes are already in the
host copy — the recipe above tests them. To compare old against new, copy the
old version out of git on the host (`git show HEAD:<path>`) rather than out of
the synced tree.

## Checks

There is no build and no test framework. `backup-dav` has offline tests of its
library; the checks are:

```bash
bash -n <script>
cd backup-docker-db   && shellcheck -x backup-docker-db.sh lib/db-dump-lib.sh
cd backup-tar         && shellcheck -x backup-tar.sh lib/tar-lib.sh
cd backup-restic && shellcheck -x backup-restic.sh backup-restic-wrapper.sh repair-repo.sh   # no lib/ of its own
cd backup-rclone-sync && shellcheck -x backup-rclone-sync.sh lib/rclone-sync-lib.sh
cd backup-dav         && shellcheck -x backup-dav.sh backup-dav-standby.sh lib/dav-lib.sh tests/run-tests.sh baikal/baikal-entrypoint.sh
cd lib/runlib         && shellcheck *.sh
shellcheck backup-wrapper.example.sh
```

`shellcheck -x` resolves `source` paths relative to the **current directory** —
running it from the parent produces false findings, and the `source=` directives
for runlib now point one level up (`../lib/runlib/runlib.sh`). `backup-restic.sh` has
2 pre-existing SC2094 infos; everything else is clean, and should stay that way.

`backup-dav/tests/run-tests.sh` runs without network or host; run it under macOS
`/bin/bash` (3.2) and on ikaria (4.4).

Dry checks that touch no data and write no completion marker:

```bash
./backup-docker-db.sh --list
./backup-tar.sh --list ; ./backup-tar.sh --dry-run
./backup-restic.sh --list
./backup-rclone-sync.sh --list ; ./backup-rclone-sync.sh --dry-run
./backup-dav.sh --dry-run             # queries the server, downloads nothing
```

For `backup-rclone-sync` the throwaway-copy recipe works on ikaria as
`bbruecker` with local sources under `/volume1/@tmp` and, for a real transfer,
an on-the-fly sftp source
`:sftp,host=<milos fqdn>,user=shanty,key_file=$HOME/.ssh/id_ed25519:/home/shanty/...`
(the `local:` remote in ikaria's `rclone.conf` serves as a "remote" destination).

To silence Telegram while testing, point `TELEGRAM_CONF` at a file holding
`xxx` values — `telegram_configured` then turns notifications off with no code
change.

## Architecture

The scripts are a pipeline of single-purpose stages, run nightly by one
`backup-wrapper.sh` per host from **root's** scheduler. On milos (verified in
syslog; `shanty`'s crontab is empty and there are no systemd timers):

```
backup-docker-db  ->  /srv/backup/db-staging  ─┐
backup-tar        ->  /srv/backup/tar         ─┴─>  backup-restic  ->  restic repos
```

On ikaria:

```
backup-dav        ->  staging/nextcloud-dav  ─┬─>  backup-dav-standby  ->  Baïkal
backup-docker-db  ->  staging/docker-dbs     ─┴─>  backup-restic       ->  restic repos
```

`backup-rclone-sync` is meant for ikaria: it pulls milos's trees over sftp into a local staging directory (checking their marker first)
so that `backup-restic` there can back them up into a local repository, and it
pushes local trees to a cloud that speaks no SSH. Either side of a mirror may
be local or remote; the direction decides whether it acts as a producer
(local destination → writes a marker) or a consumer (remote destination → no
marker). It has no retention: `sync` mirrors the producer's retention,
`MAX_DELETE` and `SOURCE_MARKER` guard against mirroring an empty or
half-written source. The decision for rclone over rsync (cloud targets, no
tool needed on the source; ownership is not preserved over sftp) is recorded
in GitHub issue #1.

Stages communicate through the filesystem plus a **completion marker**
(`write_marker` in runlib): a temp file moved into place atomically, holding
`completed_at`, `completed_epoch`, `host`, domain-specific keys, and
`generator=` (`docker-db-dump`, `tar-backup`, `rclone-sync`, `dav-export`).
`backup-restic` and `backup-dav-standby` set `RUN_USES_MARKER=0` and write none.
The readers in the repository (`marker_value`/`marker_age` in runlib) are
`backup-rclone-sync` (via `SOURCE_MARKER`) and `backup-dav-standby`, which
leaves Baïkal untouched unless the export's marker is fresh; other consumers are pull-side users outside the repo (the
reason for `STAGING_GROUP`/`BACKUP_GROUP`). Treat the keys and `generator`
value as an interface, not a label.

Each module except `backup-restic` owns a **domain library** that stays out of runlib because it is not
generic: `backup-docker-db/lib/db-dump-lib.sh` (engines, container detection,
dump rotation), `backup-tar/lib/tar-lib.sh` (compressor choice, tar call,
verification, archive rotation), `backup-rclone-sync/lib/rclone-sync-lib.sh`
(remote detection, marker fetch, JSON log filter, statistics) and
`backup-dav/lib/dav-lib.sh` (DAV requests, multistatus, iCalendar/vCard checks,
manifest).

`runlib` supplies the run skeleton: `run_init`/`run_traps`/`run_worker_loop`/
`run_finish`, the one-`*.conf`-per-object loader `instances_load`, `log_*`,
`acquire_lock`, Telegram, `write_marker`, and `cmd_run`.

### Domain wording is preserved deliberately

Generic code must not flatten the vocabulary of each script. The log says
`Stack 'vaultwarden'`, `Path 'containers'`, `Instance 'db-staging'`, `Mirror 'milos-tar'`, `Account` in
`backup-dav` — different words for the same loader. This is done through wording knobs, not
through duplicated code: `INSTANCE_LABEL` for loader messages, `RUN_WHAT` /
`RUN_UNIT` / `RUN_OK_VERB` / `RUN_ABORT_HINT` and friends for summaries and
notifications, and per-script `validate-*` callbacks that keep their own exact
error texts. Preserve this when touching runlib.

## Invariants that are easy to break

**`set -uo pipefail`, deliberately without `-e`.** Exit codes are handled
explicitly (`|| rc=$?`, `PIPESTATUS[0]`). Because of `set -u`, every array
expansion that may be empty needs the guard `"${arr[@]+"${arr[@]}"}"`.

**bash 3.2 and busybox are targets.** No `${var,,}`, no `${var@Q}`, no `{n}`
regex intervals in awk, no GNU-only `find -printf`. `printf %q` is avoided too —
its output differs between bash versions, which would make log diffs between
hosts noisy.

**Two log channels, and they must not mix.** runlib's `log_info`/`log_error`
write to stdout *and* the log file. The domain libraries bring their own bare
`log()` that writes to **stderr only**, because they return values through
stdout (`cid="$(_resolve_container …)"`). runlib deliberately defines no bare
`log()` so the two names stay apart. `cmd_run` follows the stderr rule: it
**never** writes to stdout, because callers redirect the command's stdout into a
dump file, into `/dev/null`, or into restic's `--json` pipe.

**Log file names do not follow the script names.** The prefixes are `db-dump`,
`tar-backup`, `backup` (backup-restic), `rclone-sync`, `dav-export` and
`dav-standby` (plus `repair` for `repair-repo.sh`). `log_rotate` matches old files by prefix, so renaming
one orphans the existing logs. (Renaming them is a live option — it needs a
one-time rename of the old files in the same change.)

**The log file is `chmod 644` on purpose**, on the stated promise that it holds
paths, sizes and instance names — no secrets. `runlib/cmd.sh` redacts
credential-looking `NAME=VALUE` arguments and URL user info before logging. That
filter is a safety net; the real protection is that the call sites keep secrets
off the command line. Note that `-e OVR_PW=…` is visible in `ps` on the host
whenever `DB_PASSWORD` is configured — independent of logging.

**Live configuration is gitignored.** `global.conf`, `instances/*.conf`,
`repos.conf`, `repo.password` and the netrc files have no version-control safety
net; the synced `*.conf` copies in a worktree are a mirror, not a backup. Back them up before editing, and expect templates (`*.example`) and
live files to drift — the Docker removal cleaned the templates but left the live
files carrying dead keys until they were fixed separately.

## Changing runlib

The submodule pointer cannot resolve a commit that is not on GitHub, so:

```bash
cd lib/runlib && git commit … && git push origin main && cd ../..
git submodule update --remote lib/runlib
# then commit the moved pointer together with the code that needs the new version
```

One pointer moves all scripts at once — that is the point of binding
runlib only here.

Deploying to a fresh host needs `git clone --recurse-submodules`, an existing
one `git submodule update --init`.

## Verification standard used here

The scripts are verified by **comparison, not by assertion**: run the old and the
new version against identical input on the host and diff the logs, expecting
only the deliberately changed lines. Byte-for-byte comparison of rendered
messages against the original `printf` statements is the accepted proof that a
refactor preserved wording. For anything touching credentials, test each
resolution path separately rather than only the happy one.
