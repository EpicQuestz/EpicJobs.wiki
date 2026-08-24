# Overview
**Arguments Key:**
* `<required>` - you must specify this argument when running the command
* `[optional]` - you do not need to specify this argument. a default will be used if not given.
* `--flag` - an optional switch you append to the command

Root commands are aliased: `/job` = `/jobs`, `/project` = `/projects`.

### General commands
* /jobs
* /jobs `list|ls`
* /jobs `info <job>`
* /jobs `claim|c [job]`
* /jobs `abandon [job]`
* /jobs `done|d [job] [--confirm]`
* /jobs `tp|teleport [job]`

### User commands
* /jobs `mine`
* /jobs `list|ls mine`
* /jobs `list|ls near [radius]`
* /jobs `stats [player]`

### Reviewer commands
* /jobs `list|ls all`
* /jobs `list|ls done`
* /jobs `list|ls player <player> [status]`
* /jobs `complete <job> [--confirm]`
* /jobs `reopen <job>`
* /jobs `create <project> <category> <description>`
* /jobs `assign <job> <player>`
* /jobs `unassign <job>`
* /jobs `remove|delete <job>`

### Job edit commands
* /jobs `edit claimant <job> <claimant>`
* /jobs `edit description <job> <description>`
* /jobs `edit project <job> <project>`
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
* /projects `pause <project>`
* /projects `resume|unpause <project>`
* /projects `complete <project>`

### Project deputy commands
* /projects `deputy|deputies list <project>`
* /projects `deputy|deputies add <project> <player>`
* /projects `deputy|deputies remove <project> <player>`

### Project edit commands
* /projects `edit|e name <project> <name>`
* /projects `edit|e leader <project> <leader>`
* /projects `edit|e location <project>`
* /projects `edit|e status <project> <status>`