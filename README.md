# IaC week 3 - Ansible

## Opdracht 1 - Repo & bereikbaarheid

Ad-hoc met `-a`:

```bash
ansible all -a "ping -c 1 8.8.8.8"
```

Module-aanpak met `ansible.builtin.ping` (voorkeur):

```bash
ansible all -m ansible.builtin.ping
```

Waarom de module te verkiezen is: een commando met `-a` is niet idempotent. Ansible weet niet wat het commando doet en meldt het altijd als `changed`. De module is idempotent en geeft gestructureerde feedback (`ok`, `changed`, `failed`) over of Ansible echt op de host kan werken.

## Opdracht 2 - Packages & services

```bash
ansible-playbook playbooks/02_packages_services.yml
ansible-playbook playbooks/02_packages_services.yml --tags packages
ansible-playbook playbooks/02_packages_services.yml --check --diff
```

## Opdracht 3 - Meerdere groepen in één draaiboek

```bash
ansible-playbook playbooks/03_multi_group.yml
```

## Opdracht 4 - Herhalende opdrachten

```bash
ansible-playbook playbooks/04_loops.yml
```
