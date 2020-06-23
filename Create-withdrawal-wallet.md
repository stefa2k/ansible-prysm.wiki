### Requirements
* [Node setup](https://github.com/stefa2k/prysm-ansible/wiki/Node-setup) done

# Create your withdrawal wallet
## Settings
### Edit `./vars/vars.yaml`
Set the fields `withdrawal_*` to your desired outcome. You don't need to modify it necessarily, for mainnet it's recommended to at least change the passwords.
## Run
### Create your withdrawal wallet & account
```
ansible-playbook -i inventory.eth2.yaml withdrawal-wallet.retry
```
