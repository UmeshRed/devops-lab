# Ansible

Ansible configures systems through human-readable playbooks. It is commonly used for packages, files, services, users, and repeatable operating-system setup.

## ELI5: a checklist sent to every room

A playbook is a checklist for making a room match a standard. Ansible connects to selected machines, checks each task, and applies only the changes needed to reach the requested state.

```mermaid
flowchart LR
  Inventory[Hosts and groups] --> Playbook[Plays and tasks]
  Playbook --> Controller[Ansible controller]
  Controller --> SSH[SSH or local connection]
  SSH --> Hosts[Managed hosts]
  Hosts --> Result[Task results and recap]
```

## Safe first check

```bash
ansible --version
ansible localhost -i localhost, -c local -m ping
```

The comma makes `localhost,` an inline inventory list. `-c local` avoids SSH for this local check. The ping module tests Ansible connectivity; it is not an ICMP network ping.

## Important concepts

Inventory names hosts and groups. A play targets hosts and runs ordered tasks. Modules perform work; variables customize it; handlers run when notified; roles package reusable structure. Idempotence means a second run should leave already-correct resources unchanged.

## Common errors

`UNREACHABLE` usually points to connection, DNS, SSH, or privilege problems. A YAML parse error often comes from indentation or a missing colon. A task that changes every run may not describe state idempotently.

## Production guidance

Use least-privilege credentials, inventory boundaries, encrypted secret storage, pinned collections, reviewed diffs, and staged rollouts. Test changes on a small group before broad execution. Keep secrets out of inventory and logs.

## Practice question

How is an Ansible module different from an ad-hoc shell command? A module understands the resource it manages and can often report whether state changed; shell commands require the author to handle idempotence.

## References

- [Ansible documentation](https://docs.ansible.com/ansible/latest/)
- [Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)
- [Inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)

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
