# WORK IN PROGRESS

----

## Introduction
This document outlines changes and improvements in [/grin](https://github.com/mimblewimble/grin/) and [/grin-wallet](https://github.com/mimblewimble/grin-wallet) as part of the forthcoming v3.0.0, occurring at block height 524,160 (expected Jan 15 2020). 

## Actions required

If you're a... |...please ensure that you...|
|:---|:---|
**Mining software developer** | add compatibility for the new Cuckaroom29 Proof of Work. |
**Miner mining the ASIC resistant proof of work** | have a Cuckaroom29 miner installed and a mechanism to switch over at hard fork height.
**Exchange** | 
**Wallet software developer** | Update to use 3.0.0 versions of grin and grin-wallet |
**End user** |


## Description of changes

### Breaking changes
Title|Description|
|:---|:---|
[**New GPU-targeted proof of work**](https://github.com/mimblewimble/grin/pull/3136) | Cuckaroom, details [here](https://www.grin-forum.org/t/next-pow-cuckaroom-unveiled-at-grincon1/).
[Enable faster sync]() | 

## Node improvements
Title|Description|
|:---|:---|
Cuckaroom | 
Node API v2 |
Read header_head and sync_head from header MMRs directly |
Refactor transaction building combinators |
[TUI Logs view](https://github.com/mimblewimble/grin/pull/3064) | Display logs from within the node TUI
fix: split state validation status into kernel and rproof updates |



## Wallet improvements
Title|Description|
|:---|:---|
[TOR support](https://github.com/mimblewimble/grin-rfcs/pull/24) | Sending and receiving transaction slates using Hidden Services via the TOR network. 
[Payment proofs](https://github.com/mimblewimble/grin-rfcs/pull/31) | Ability to prove to a recipient that a transaction was made. | 
[Transaction update rework](https://github.com/mimblewimble/grin-wallet/issues/244) | 
"data_dir" option has been broken | 

## FAQ

### Do I need to do something with my grins?

No, they are unaffected.

### Will I get additional grins as part of this hard fork?

No, it's a network upgrade, and the network is not expected to split.


## Additional Resources

Title|URL|
|:---|:---|
Communication timelines | https://www.grin-forum.org/t/grin-v3-0-0-hard-fork-upgrade-jan-2020/6036
Planning issue | https://github.com/mimblewimble/grin-pm/issues/204
Node Milestone | https://github.com/mimblewimble/grin/milestone/15
Wallet Milsetone | https://github.com/mimblewimble/grin-wallet/milestone/6
