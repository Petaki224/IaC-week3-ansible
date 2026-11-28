# IaC week 3 - Ansible

## Opdracht 1

De module ansible.builtin.ping is beter dan ad-hoc met -a, omdat de module idempotent is en duidelijke feedback geeft (ok, changed, failed). Met -a weet Ansible niet wat het commando doet en meldt het altijd changed.

## Opdracht 3

ansible-playbook playbooks/03_multi_group.yml
