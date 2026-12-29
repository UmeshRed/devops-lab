# Linux

Linux is the operating-system foundation of most servers and container hosts. This guide begins with files, processes, users, networking, and services, then connects those parts to safe operations.

## ELI5: a building with rooms and staff

Think of a Linux computer as a building. Directories are rooms, files are items stored there, users are people with keys, and processes are workers doing tasks. Permissions decide who may enter, read, or change each item.

```mermaid
flowchart TD
  User[User and permissions] --> Shell[Shell command]
  Shell --> Kernel[Linux kernel]
  Kernel --> Process[Process]
  Process --> Files[Files and devices]
  Process --> Network[Network sockets]
```

## First safe checks

```bash
pwd
id
ls -la
ps -ef | head
df -h
```

These show the current directory, identity, directory contents, processes, and filesystem capacity. `-l` asks `ls` for details, `-a` includes dotfiles, `-e` and `-f` select process output and full format, and `-h` formats sizes for people. Inspect before changing system state.

## Core model

The kernel schedules CPU time, manages memory, exposes devices, and implements process and network interfaces. A shell reads commands and starts programs. A system service manager such as systemd supervises long-running services on many distributions.

## Common failure path

When an application fails, check its exit status and logs, then confirm process state, permissions, disk space, memory pressure, and network reachability. A `Permission denied` result can mean Unix mode bits, ownership, ACLs, or a security policy; do not reflexively run the command as root.

## Production habits

Prefer least privilege, explicit paths, reviewed changes, log rotation, time synchronization, patch management, and tested backups. Record the before and after state for risky changes. Use `sudo` only for the specific administrative command that needs it.

## Practice question

Why can a process read a file but fail to write it? Check owner, group, mode, mount options, ACLs, and the identity under which the process runs.

## References

- [Linux kernel documentation](https://docs.kernel.org/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
