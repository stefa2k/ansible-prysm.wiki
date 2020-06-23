### Requirements
* Validator wallet and accounts [created](https://github.com/stefa2k/prysm-ansible/wiki/Create-validator-wallet)

# Create a keystoreWallet.json
To tell your validator (application) what validator accounts (of your validator wallet) you wanna use, you need to create a `keystoreWallet.json`.
## Settings
### Edit `./vars/vars.yaml`
Make sure the `valiator_*` values are correct.

### Edit `docker-compose.yaml`
In order to make the [prysm-docker-compose](https://github.com/stefa2k/prysm-docker-compose) aware of the keystore, edit the `docker-compose.yaml` in your prysm install directory:
```
# search for this line:
- ./config/validator.yaml:/config/validator.yaml:ro
# and replace it with this line:
- ./config/validator-wallet.yaml:/config/validator.yaml:ro
```
This will happen automatically when [the related issue](https://github.com/stefa2k/prysm-ansible/issues/2) is resolved.

## Run
### Create your keystore using your validator wallet's accounts
```
ansible-playbook -i inventory.eth2.yaml keystore-wallet.yaml
```
What this does:
1. Create a `keystoreWallet.json` in your prysm-user's home directory with the accounts of your validator wallet
2. Move the `keystoreWallet.json` to your validator's datadir