# Overview
**Arguments Key:**
* `<required>` - you must specify this argument when running the command
* `[optional]` - you do not need to specify this argument. a default will be used if not given.
* `--flag` - an optional switch you append to the command

Root commands are aliased: `/job` = `/jobs`, `/project` = `/projects`.

**Project scope:** commands marked 🔒 only work on projects you lead or are a deputy of.
The `epicjobs.command.bypass` permission lifts that restriction. Tab completion is
filtered to match, so you are only offered projects you may act on.

### General commands
* /jobs
* /jobs `list|ls`
* /jobs `info <job>`
* /jobs `claim|c [job]`
* /jobs `abandon [job]`
* /jobs `done|d [job] [--confirm]`
* /jobs `tp|teleport [job]`

`--confirm` marks another player's job as done. It needs `epicjobs.command.job.done.bypass`.

### User commands
* /jobs `mine`
* /jobs `list|ls mine`
* /jobs `list|ls near [radius]`
* /jobs `stats [player]`

### Reviewer commands
* /jobs `list|ls all`
* /jobs `list|ls player <player> [status]`
* /jobs `list|ls done [--all]` 🔒
* /jobs `complete <job> [--confirm]` 🔒
* /jobs `reopen <job>` 🔒
* /jobs `create <project> <category> <description>` 🔒
* /jobs `assign <job> <player>` 🔒
* /jobs `unassign <job>` 🔒
* /jobs `remove|delete <job>` 🔒

`list done` shows jobs from your own projects. `--all` lists every done job on the
server and needs `epicjobs.command.bypass`.
`--confirm` completes a job for a project you do not lead. It needs
`epicjobs.command.job.complete.bypass`.

### Job edit commands
All of these are 🔒 on the job's project.
* /jobs `edit claimant <job> <claimant>`
* /jobs `edit description <job> <description>`
* /jobs `edit project <job> <project>` - needs rights on **both** projects
* /jobs `edit location <job>`
* /jobs `edit status <job> <status>`
* /jobs `edit category <job> <category>`

### Project commands
* /projects
* /projects `list|ls [all]`
* /projects `info <project>`
* /projects `tp|teleport <project>`
* /projects `stats [project]`
* /projects `create <name> [leader]`
* /projects `pause <project>` 🔒
* /projects `resume|unpause <project>` 🔒
* /projects `complete <project>` 🔒

### Project deputy commands
* /projects `deputy|deputies list <project>`
* /projects `deputy|deputies add <project> <player>` - leader only
* /projects `deputy|deputies remove <project> <player>` - leader only

Deputy management is restricted to the project leader.
`epicjobs.command.project.modify.deputies.bypass` lifts that.

### Project edit commands
* /projects `edit|e name <project> <name>` 🔒
* /projects `edit|e leader <project> <leader>` - leader only
* /projects `edit|e location <project>` 🔒
* /projects `edit|e status <project> <status>` 🔒