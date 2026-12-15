## Rolling deployment

This example applies the role to one host at a time. The inventory uses reserved
documentation IP addresses; replace them with hosts you control before running
the playbook. Set `ansible_user` in the inventory to the SSH account for your
hosts.

Do not commit real host addresses, credentials, or private keys. Pass your key
at runtime with `--private-key` or configure it in a local, untracked Ansible
configuration file.

## Run playbook

```bash
ansible-playbook --inventory inventory/ansible-deployment-strategy/hosts --private-key ~/.ssh/id_ed25519 ansible-deployment-strategy.yml
```

To deploy only to the blue group, add `--limit blue`:

```bash
ansible-playbook --inventory inventory/ansible-deployment-strategy/hosts --private-key ~/.ssh/id_ed25519 --limit blue ansible-deployment-strategy.yml
```
