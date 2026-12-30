# [Ansible role docker_install_fedora](#docker_install_fedora)

This Ansible role installs and configures Docker Engine on Fedora hosts. It ensures any previous Docker installations and data are safely removed, sets up the official Docker repository, installs the required packages, and manages user group membership for Docker access.

|Molecule test|Downloads|
|------|---------|
|[![Ansible Molecule](https://github.com/tomhn0808/ansible-role-docker_install_fedora/actions/workflows/molecule.yml/badge.svg)](https://github.com/tomhn0808/ansible-role-docker_install_fedora/actions/workflows/molecule.yml)|[![Downloads](https://img.shields.io/ansible/role/d/tomhn0808/docker_install_fedora)](https://galaxy.ansible.com/tomhn0808/docker_install_fedora)|


Requirements
------------

- Target host must be running Fedora 40 to 45 (see [Tested versions](#tested-versions)).
- `ansible-core` >= 2.17 on the control node (using a python environment).
- For Fedora 45 (Python 3.15) targets, use `ansible-core` >= 2.22 (`ansible` >= 15). Versions 2.19 to 2.21 crash on Python 3.15 while gathering facts, before the role runs (`module 'dataclasses' has no attribute '_is_type'`).

Tested versions
---------------

Results of the Molecule tests with `ansible-core` 2.22.1 on 2026-12-30:

|Fedora|Result|Docker Engine|Docker Compose|
|------|------|-------------|--------------|
|40|Pass|28.1.1|2.35.1|
|41|Pass|29.3.0|5.1.0|
|42|Pass|29.5.3|5.1.4|
|43|Pass|29.10.2|5.8.1|
|44|Pass|29.10.2|5.8.1|
|45|Pass|29.10.2|5.8.1|
|latest|Pass|29.10.2|5.8.1|

The role installs the newest version available in Docker's repository for each Fedora release. Fedora 40 to 42 get older versions than Fedora 43 and later.

Role Variables
--------------

Variables can be set in [`defaults/main.yml`](https://github.com/tomhn0808/ansible-role-docker_install_fedora/blob/main/defaults/main.yml), [`vars/main.yml`](https://github.com/tomhn0808/ansible-role-docker_install_fedora/blob/main/vars/main.yml), or passed as parameters.

- [`docker_users`](https://github.com/tomhn0808/ansible-role-docker_install_fedora/blob/main/defaults/main.yml): List of users to be added to the `docker` group. Default value is `user`

Example:
```yaml
docker_users:
  - user1
  - user2
```

Dependencies
------------

No external role dependencies.

Warning
------------

The task responsible for starting the Docker service (`systemctl enable docker`) is not automatically tested within the Molecule environment. In production environments, you might need to manually enable and start the Docker service using `systemctl enable docker` and `systemctl start docker` to ensure it starts on boot.


Tags
----------------

- `cleanup_docker`:  
  Use this tag to safely remove old Docker data (`/var/lib/docker`).  
  Example usage:
  ```sh
  ansible-playbook playbook.yml --tags cleanup_docker
  ```
  By default, this block is skipped unless explicitly tagged.

Example Playbook
----------------


```yaml
- hosts: fedora_hosts
  roles:
    - role: docker_install_fedora
      docker_users:
        - alice
        - bob
```

License
-------

[Apache License](https://github.com/tomhn0808/ansible-role-docker_install_fedora/blob/main/LICENSE)

Author Information
------------------

Role maintained by [tomhn0808](https://github.com/tomhn0808/)
