---
title: Agent Workspace Hygiene
type: reference
tags: [conventions, agents, hygiene, data-protection]
status: accepted
created: 2026-10-19
updated: 2026-10-19
---

# Agent Workspace Hygiene

Agents create files to work: dumps, rendered configs, logs, screenshots,
temporary scripts, database exports, test fixtures. This chapter defines
where those files may live and when they must disappear. It exists
because agent artifacts were repeatedly left inside production data
trees, where nobody could later tell an artifact from real data.

Companion to [`04-agent-communication-protocol.md`](04-agent-communication-protocol.md),
which governs how a task is worked. This chapter governs what a task is
allowed to leave behind.

## The three zones *(rule)*

Every file an agent creates belongs to exactly one zone:

| Zone | Contains | Agent write access |
|---|---|---|
| **Production** | live service data, databases, volumes, user files, backups, deployed config, secrets, user home directories, mount points | only through the service or through infrastructure-as-code, never as a side effect of diagnosis |
| **Workspace** | the repository working tree, plan files, docs, code | normal editing, committed when the task calls for it |
| **Diagnostic** | scratch copies, dumps, captures, throwaway scripts, logs of the investigation | free, but session-scoped and disposable |

The boundary is not advisory. A diagnostic artifact MUST NOT be created
inside a production path, and a production artifact MUST NOT be left in a
diagnostic path.

Why: mixed zones are the failure this chapter prevents. Once a `.bak`
file, a `dump.sql`, or a `nohup.out` sits next to live data, no later
reader - human or agent - can decide whether deleting it is safe. Cleanup
then becomes a judgement call on production data, which is exactly the
situation to avoid.

## Session scratch root *(rule)*

Each working session gets exactly one scratch directory, named after the
session, outside every production root:

```text
Linux:    /tmp/agent-scratch/<YYYYMMDD>-<slug>/
Windows:  %LOCALAPPDATA%\Temp\agent-scratch\<YYYYMMDD>-<slug>\
In-repo:  <repo>/<ignored-temp-dir>/<YYYYMMDD>-<slug>/
```

1. `<slug>` is short, lowercase, and names the task (`immich-mount-debug`,
   `paperless-restore-check`).
2. The directory is created once at task start and reused for the whole
   session. No second scratch location.
3. `/tmp` is used on Linux. Diagnostics are disposable by definition, so
   they MUST NOT survive a reboot; a diagnostic that needs to outlive the
   host process is promoted, not relocated.
4. A repository-local temp directory is acceptable only when the work is
   repo-scoped and the path is gitignored. Use the project's existing
   ignored name (`temp/` per
   [`../development/04-repo-standard-files.md`](../development/04-repo-standard-files.md),
   or `.tmp/` where the project already gitignores it) rather than adding a
   second convention. It MUST NOT hold the only copy of anything.
5. If a session needs more than roughly 1 GiB of scratch, that is a
   capacity decision, not a scratch decision: ask for a named location
   before writing. Never solve it by writing into a data root. On a host
   that already has a dedicated scratch mount, that mount is the correct
   answer.

## Manifest *(rule)*

Every scratch directory contains a `MANIFEST.md` written before the first
artifact:

```text
Purpose:      <one line>
Host:         <hostname>
Session:      <session or task identifier>
Started:      <ISO 8601 timestamp>
Artifacts:    <what will be written, and why>
Cleanup by:   <date, at most 7 days out>
Keep:         <anything that must be promoted before cleanup, or "none">
```

The manifest is what makes later cleanup mechanical instead of
archaeological. Without it, an abandoned directory has no owner, no
purpose, and no safe deletion path.

## Never beside production data *(rule)*

Inside a production path - data roots, service state, volumes, deployed
stack directories - an agent MUST NOT create:

- in-place config backups: `*.bak`, `*.orig`, `*.rej`, `*~`, `.old`,
  `.save`
- dumps and exports: `*.sql`, `*.dump`, `*.tar`, `*.zip`
- logs and captures: `*.log`, `nohup.out`, `core.*`, `*.pcap`
- test or probe files: `test.*`, `tmp_*`, `scratch_*`, `*.tmp`
- editor and OS litter: `.DS_Store`, `Thumbs.db`, swap files

This list constrains **files the agent creates**. It is not a claim about
the path: a service writing its own `*.log`, `*.tar`, or database dump
into its own state directory is normal and is governed by that service's
backup and retention rules, not by this chapter. The distinction is
authorship, not filename.

Config backups belong in the session scratch directory. A backup that
must outlive the session belongs in the backup root with the project's
retention rules, not next to the file it backs up.

Diagnostics also MUST NOT be produced by bind-mounting a log or scratch
directory from a production path into a container.

## Mount points and placeholder directories *(rule)*

A directory that exists where a mount is expected, but is not itself
mounted, is a production hazard, not clutter. A service that starts
against it writes into the root filesystem, and the next converge or
restore sees an empty tree that looks like data.

1. An agent MUST NOT create a directory under `/mnt`, `/media`, or
   `/run/media` as scratch space. Those namespaces belong to mount
   topology.
2. An agent MUST NOT create a mount point for a device it is not about to
   mount in the same operation, and MUST remove a mount point it created
   when the operation ends.
3. **Ansible-owned mount points are infrastructure, not litter.** They are
   defined in role vars and may legitimately exist while unmounted
   (`state: present`, `boot: false`). An agent MUST NOT delete them.
4. A directory under a mount namespace that no repository var or role
   defines is a finding: report its path, creation time, owner, and
   whether it is empty, then let the owner decide. Do not delete it.
5. When working near mounts, check the actual topology rather than the
   path: `findmnt <path>` returning nothing means "not mounted", which is
   a different state from "not needed".

Why: the boot-safety rules already require optional mounts to be
non-blocking, which means an unmounted mount point is a normal steady
state. The same shape, created by an agent instead of Ansible, is
indistinguishable by appearance but is not owned, not documented, and
will silently capture writes. Ownership, not emptiness, is the test.

## User home directories *(rule)*

The home directory is **not** workspace and **not** scratch. It holds
credentials (`.ssh`, `.gnupg`), application state (`.config`,
`.local/share`), and the user's own files.

1. An agent MUST NOT create scratch files, dumps, logs, or test output in
   `~`, `%USERPROFILE%`, Desktop, Documents, Downloads, or any other user
   content directory.
2. Reading from the home directory is allowed when the task needs it.
   Writing is allowed only to a path the task explicitly owns: a project
   checkout, a documented tool configuration directory, or a location the
   user named.
3. Dotfile and configuration edits are workspace-class changes: they are
   deliberate, minimal, and reported. They are never a side effect of
   gathering information.
4. Credential directories are production-class: no reads, copies, or
   enumeration without explicit approval.
5. A diagnostic that needs a user-level tool cache or config (a package
   manager cache, a browser profile, an agent harness state directory)
   MUST use an isolated path in the session scratch directory, not the
   user's real one.

Why: `04-repo-standard-files.md` already bans artifacts in the home
directory, but it is written for project work and says nothing about the
credential and state content that makes `~` sensitive. Mixing the two
concerns is how a "harmless" temp file ends up beside a private key.

## Cleanup contract *(rule)*

1. **A task is not done while its scratch directory still exists**, unless
   the manifest names a retention reason.
2. Default retention is end of session. Absolute maximum is 7 days. After
   that the directory is stale, but **stale is not permission**: read the
   manifest first, remove only if nothing is marked `Keep`, and report
   anything that was kept.
3. Anything worth keeping is **promoted before cleanup**: a finding
   becomes a line in the project's docs or backlog, a reusable check
   becomes a test, an artifact becomes a documented export. Promotion is
   a deliberate copy to a workspace or export location, not a rename.
4. Cleanup includes processes, not only files: anything started to
   inspect, measure, or serve is stopped when the inspection ends.
5. If the session ends abnormally, the manifest still names the directory
   and the date. The next session reads it before removing it.

## Cleanup safety *(rule)*

Deleting is more dangerous than creating. When removing scratch:

1. Delete only the current session's directory, addressed by its full
   absolute path.
2. Never build a delete target from an unset or partially expanded
   variable, and never run a recursive delete on a path that was not
   printed and read first.
3. Never delete another session's or another agent's directory.
4. Never delete a file of unknown provenance inside a production path.
   Report it with its path, owner, and timestamp instead. An unexplained
   file is an inventory question, not a cleanup task.
5. Mass cleanup of pre-existing agent litter requires an inventory first:
   list candidate paths, classify them, get approval, then delete. Do not
   start with the delete.

## Diagnostics versus backups *(rule)*

These are different products with different lifecycles:

- A **diagnostic** answers a question now and is disposable.
- A **backup** exists to restore data later and carries retention,
  integrity, and restore-path requirements
  ([`../development/02-lifecycle.md`](../development/02-lifecycle.md),
  "User data protection").

A database dump taken to inspect a problem is a diagnostic. It MUST NOT
be written into the backup root, where it would be mistaken for a managed
backup, and it MUST NOT be the only copy of anything. If the dump turns
out to be needed as a backup, that is a separate, deliberate operation
with a tested restore path.

## Secrets in diagnostics *(rule)*

Scratch is not safe storage, and diagnostic output is the most common leak
path:

1. No environment dumps, `docker inspect` output, or rendered config
   containing secrets in a scratch directory or in a transcript.
2. Redact before writing: tokens, passwords, keys, session cookies,
   personal identifiers.
3. No shell tracing (`set -x`, `-vvv` with payloads) across a command
   that handles a secret.
4. Decrypting or reading secret stores requires explicit approval and is
   never a step taken "to check something".

## Process hygiene

Leftover processes are the same failure in another medium. The rule is in
[`../development/02-lifecycle.md`](../development/02-lifecycle.md),
"Process hygiene": name what you start, stop it by that name, and never
kill a process the user started.

## Audit *(default)*

Two cheap checks find most violations. Scope them to the affected subtree;
do not run them across a whole MergerFS pool during production hours.

```bash
# files modified since a known point inside a production root
find <data-root> -newermt '<ISO timestamp>' -type f | head -50

# classic stray artifacts
find <data-root> -type f \
  \( -name '*.bak' -o -name '*.orig' -o -name '*~' -o -name '*.tmp' \
     -o -name 'nohup.out' -o -name '*.log' \) | head -50

# mount points that exist but are not mounted (inspect, do not delete)
findmnt --list --output TARGET | sed 's/^/mounted: /' > /dev/null
for d in /mnt/* /media/*; do
  [ -d "$d" ] && ! findmnt "$d" >/dev/null 2>&1 && echo "unmounted: $d"
done
```

An expected empty result is the pass condition. A non-empty result is an
inventory item, not an invitation to delete. The mount check reports
topology, so its output is expected to be non-empty on a healthy host -
the question is whether each path is defined by a role var.

## Enforcement *(default)*

This chapter stays prompt-level until repeated violations show that
guidance is insufficient. The first candidate for automation is a
pre-commit or converge-time check that fails on scratch artifacts inside
a data root - not a new agent service.
