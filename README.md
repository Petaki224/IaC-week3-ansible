# IaC week 3 - Ansible

## Opdracht 1 - Repo & bereikbaarheid

Ad-hoc met `-a`:

```bash
ansible all -a "ping -c 1 8.8.8.8"
```

Output:

```text
$ ansible all -a "ping -c 1 8.8.8.8"
webserver-2 | CHANGED | rc=0 >>
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=4.83 ms

--- 8.8.8.8 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 4.826/4.826/4.826/0.000 ms
databaseserver | CHANGED | rc=0 >>
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=5.00 ms

--- 8.8.8.8 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 4.995/4.995/4.995/0.000 ms
webserver-1 | CHANGED | rc=0 >>
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=5.01 ms

--- 8.8.8.8 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 5.014/5.014/5.014/0.000 ms
```

Module-aanpak met `ansible.builtin.ping` (voorkeur):

```bash
ansible all -m ansible.builtin.ping
```

Output gelukte ping:

```text
$ ansible all -m ansible.builtin.ping
webserver-2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
webserver-1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
databaseserver | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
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
