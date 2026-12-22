# Setup

1. Create the ansible user.

```bash
sudo useradd -m -s /bin/bash ansible
```

2. Set up SSH key auth.

```bash
sudo mkdir -p /home/ansible/.ssh
sudo cp ~/.ssh/authorized_keys /home/ansible/.ssh/authorized_keys # or paste your public key
sudo chown -R ansible:ansible /home/ansible/.ssh
sudo chmod 700 /home/ansible/.ssh
sudo chmod 600 /home/ansible/.ssh/authorized_keys
```

3. Set up passwordless sudo.

```bash
echo 'ansible ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ansible
sudo chmod 440 /etc/sudoers.d/ansible
```

4. Disable password login for this user.

```bash
sudo passwd -l ansible
```

5. Install the required Ansible collections (from the ansible directory).

```bash
ansible-galaxy collection install -r requirements.yml
```

6. Create the inventory and variables from the examples, then edit both (replace every `CHANGE_ME`).

```bash
cp inventory/hosts.yml.example inventory/hosts.yml
cp group_vars/all/main.yml.example group_vars/all/main.yml
```

7. Run the playbook from the ansible directory.

```bash
ansible-playbook main.yml
```

## Podman storage

The `podman_storage` role bind-mounts `/mnt/nvme/podman/storage` at
`/var/lib/containers/storage`. Run it after mounting the NVMe and before
`podman_network`. System Quadlets wait for the mount, and rootless Podman
keeps its own storage under the user's home directory.

On an existing host, the role stops if it would hide a populated store.
Stop rootful containers and migrate the store offline before enabling the
role. Preserve numeric ownership, hard links, ACLs and extended attributes.
Keep the original copy until you have verified the mount and running services.

Check the backing filesystem with `findmnt -T /var/lib/containers/storage`.
Podman still reports its original storage path after migration.
