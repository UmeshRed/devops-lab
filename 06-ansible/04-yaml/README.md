# YAML: Ansible

This section teaches yaml for Ansible. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
- hosts: web
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present
```

Playbooks use YAML; indentation defines tasks and variable structure. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
