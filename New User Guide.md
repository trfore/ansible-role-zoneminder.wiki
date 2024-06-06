# New User Guide

TODO: Ansible

TODO: target node and control node

These instructions work on MacOS (when targeting a server) or Linux; and assumes you have already setup one of the
following with a privileged user:

- a linux server
- a linux desktop

## Basics

### Setup Ansible

1. Install Ansible

   ```sh
   pip install ansible
   ```

2. Install the role

   ```sh
   ansible-galaxy install role trfore.zoneminder
   ```

### Create Essential Files

0. Folder Layout:

   ```sh example folder structure
   zm-playbook/
   ├── inventory
   └── playbook.yml
   ```

1. Create a folder and blank files:

   ```sh
   mkdir zm-playbook
   touch zm-playbook/{inventory,playbook.yml}
   ```

2. Add your zoneminder host to `inventory`

   1. If targeting a remote linux server, add the IP address to `ansible_host` and user with `sudo` permissions to
      `ansible_user`:

      ```
      [zoneminder]
      zm ansible_host=192.168.1.10 ansible_user=ubuntu
      ```

   2. If targeting a local linux desktop, set `ansible_host=localhost`:

      ```
      [zoneminder]
      zm ansible_host=localhost ansible_user=ubuntu
      ```

3. Create `playbook.yml` and define variables

   ```yml playbook.yml
   - hosts: zoneminder
     become: true
     pre-task:
       - name: Set Server Timezone
         community.general.timezone:
         name: America/New_York

     roles:
       - name: Install ZM
         role: trfore.zoneminder
         vars:
           zoneminder_db_user: "zm_server"
           zoneminder_db_pass: "MyPassword"
   ```

### Run the Playbook

- If the linux user

```sh
$ cd zm-playbook
$ ansible-playbook -i inventory playbook.yml --ask-become-pass
```

### Quick Overview of Ansible

- Ansible collections and roles are stored under `~/.ansible/`.
- Install Ansible collections and roles using:

  ```sh
  $ ansible-galaxy install collection NAMESPACE.collection_name
  $ ansible-galaxy install role NAMESPACE.role_name

  # update by adding the flag --force
  $ ansible-galaxy install role trfore.zoneminder --force
  ```

- Remove a role or collection by deleting the directory:

  ```sh
  $ rm -r ~/.ansible/roles/trfore.zoneminder
  ```

## Beyond the Basics: Securing Sensitive Values

0. Folder Layout:

   ```sh example folder structure
   zm-playbook/
   ├── ansible.cfg
   ├── group_vars
   │   └── zoneminder
   │       ├── vars
   │       │   └── zm.yml
   │       └── vault
   │           └── vault.yml
   ├── inventory
   └── playbook.yml
   ```

1. Create a folder and blank files:

   ```sh
   mkdir -p zm-playbook/group_vars/zoneminder/{vars,vault}
   touch zm-playbook/{ansible.cfg,inventory,playbook.yml}
   touch zm-playbook/group_vars/zoneminder/vars/zm.yml
   touch zm-playbook/group_vars/zoneminder/vault/vault.yml
   ```

### Secure Variables Using ansible-vault

2. Create a password file `~/.ansible_vault_key`

   ```bash
   touch ~/.ansible_vault_key
   chmod 0600 ~/.ansible_vault_key
   # add password using an editor
   # or enter it into the CLI
   read -s > ~/.ansible_vault_key
   ```

3. Add variables to the `zm.yml` file

   ```yml
   ---
   zoneminder_db_user: "zm_server"
   zoneminder_db_pass: "{{ vault_zoneminder_db_pass }}"
   zoneminder_db: mysql
   zoneminder_secure_db: true
   zoneminder_smtp: true
   ```

4. Add sensitive values & encrypt `vault.yml` file

   1. Add sensitive values

      ```yml
      vault_zoneminder_db_pass: "MySecretPassword"
      ```

   2. Encrypt

      ```sh
      # encrypt the file
      ansible-vault encrypt --vault-password-file ~/.ansible_vault_key vault.yml
      # decrypt the file
      ansible-vault decrypt --vault-password-file ~/.ansible_vault_key vault.yml
      ```

5. Create `ansible.cfg`

   ```cfg
   [defaults]
   inventory = inventory
   vault_password_file = ~/.ansible_vault_key
   ```

6. Update the playbook

   ```yml playbook.yml
   - hosts: zoneminder
     become: true
     pre-task:
       - name: Set Server Timezone
         community.general.timezone:
         name: America/New_York

     roles:
       - name: Install ZM
         role: trfore.zoneminder
   ```

### Run the playbook

```sh
$ cd zm-playbook
$ ansible-playbook playbook.yml
```

## References

- [Ansible Docs: Installing Ansible]

[Ansible Docs: Installing Ansible]: https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html
