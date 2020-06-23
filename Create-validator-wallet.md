### Requirements
* [Node setup](https://github.com/stefa2k/prysm-ansible/wiki/Node-setup) done
* [Create withdrawal wallet](https://github.com/stefa2k/prysm-ansible/wiki/Create-withdrawal-wallet) done or use your own wallet

# Create your valiator wallet
## Settings
### Edit `./vars/vars.yaml`
Set the fields `validator_*` if you want to use your own names and passwords. Think of how many validators you want to set up and set `validator_accounts` accordingly.
## Run
### Create your valiator wallet & account
```
ansible-playbook -i inventory.eth2.yaml validator-wallets.yaml
```
This will do a couple of things:
1. Create your valiator wallet if it doesn't exist
2. Set up as much validator accounts as you specified in `validator_accounts`
3. Write a file named `depositdata` in your prysm-user's home directory
4. Copies the validator wallet with its accounts to your validator's datadir