# Welcome to the prysm-ansible wiki!

### What prysm-ansible is
* A collection of scripts to setup and maintain one or more Ethereum 2.0 Proof of Stake nodes easily
* Playbooks to keep your uptime as high as possible
* Create, load and manage your validator accounts
* Completely transparent to users, [ansible](https://www.ansible.com/)-scripts are easy to read

### What prysm-ansible isn't
* A secure setup. It only supports basic security.
* Supporting every OS, every hardware and every use-case

## Steps to setup a Ethereum 2.0 staking node and start staking
* Start by [setting up a node](https://github.com/stefa2k/prysm-ansible/wiki/Node-setup)
* Continue and [create a withdrawal wallet & account](https://github.com/stefa2k/prysm-ansible/wiki/Create-withdrawal-wallet)
* Then [create a validator wallet & as many accounts as you want](https://github.com/stefa2k/prysm-ansible/wiki/Create-validator-wallet)
* [Send funds to your valiator accounts](https://github.com/stefa2k/prysm-ansible/wiki/Deposit-Ether-to-your-validators) in order to activate them
* The validator also needs it's [keystoreWallet.json created and in the right place](https://github.com/stefa2k/prysm-ansible/wiki/Create-keystoreWallet.json)

See how to [start the validator](https://github.com/stefa2k/prysm-docker-compose#start-it-up), quick tip:
```
docker-compose up -d validator
```

## Advanced topics
* [High-Availability OS, ethdo, pdc Update](https://github.com/stefa2k/prysm-ansible/wiki/HA-os,-ethdo,-pdc-update)
