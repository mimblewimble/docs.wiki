[WIP]

# Prerequisites

This instructions assume you've downloaded and installed the Grin software, and are running a synced node. Instructions on how to do this can be found on the [How to Run a Grin Node page](How-to-run-a-Grin-node). 

# Initialize the Wallet

Before you can use the Grin wallet, it must be initialized. This process will initialize your wallet's database and create your secret master seed file.

To do this, run:

```
grin wallet init
```
You will then be prompted to enter a password. This password will be used to encrypt your master seed file, and you will need to provide this password every time you want to use your wallet.

```
File /home/yeastplume/.grin/grin-wallet.toml configured and created
Please enter a password for your new wallet
Password: 
Confirm Password: 
```
Once this is done, your wallet seed file will be generated, and you will be given a 24 word recovery phrase which you can use to recover your wallet if you lose your seed file or forget the password. Write this phrase down using a pen and paper and keep it somewhere safe, since anyone who has this phrase can control all of your funds:
```
20190105 17:36:35.814 WARN grin_wallet::types - Generating wallet seed file at: /home/yeastplume/.grin/wallet_data/wallet.seed
Your recovery phrase is:
foster approve pen ancient engage bomb fantasy life short stuff mesh bus design truck oyster ankle shallow torch double melody town century nice report
Please back-up these words in a non-digital format.
Command 'init' completed successfully
```
Your wallet seed file is located at `.grin/wallet_data/wallet.seed`. Be sure to back up this file somewhere safe and ensure it remains private.

# Checking your Wallet Balance

To check your contents of your wallet, use the `info` command:
```
# grin wallet info

____ Wallet Summary Info - Account 'default' as of height 6759 ____

 Total                            | 94.999000000 
 Immature Coinbase (< 1440)       | 60.000000000
 Awaiting Confirmation (< 10)     | 24.999000000 
 Locked by previous transaction   | 25.000000000 
 -------------------------------- | ------------- 
 Currently Spendable              | 10.000000000 
```
* ****Total**** is the