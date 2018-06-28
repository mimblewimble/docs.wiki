# Beginnings

The Mimblewimble protocol or idea was dropped in an IRC chat as a text document served from an anonymous server.

# Grin releases

## Devnet (2017)
[Completed](https://github.com/mimblewimble/grin/milestone/1?closed=1)

## Testnet1 (2017)
[Completed](https://github.com/mimblewimble/grin/milestone/2?closed=1)

## Testnet2 (2018)
[Development completed](https://github.com/mimblewimble/grin/milestone/3?closed=1)
Testnet2 is the [current release](https://github.com/mimblewimble/grin/releases).
Big and/or user-visible changes in Testnet3 are:
 - Bulletproofs
 - Block explorers
 - Compact blocks
 - Cumulative difficulty from required difficulty rather than block PoW difficulty, to avoid deep reorgs
 - Dandelion protocol, improving transaction privacy
 - Difficulty adjustment, to ensure Testnet2 launches with a high difficulty to avoid creating a multiple empty blocks instantly at launch
 - Fast/abridged sync with zipped txhashsets
 - Header-first sync
 - Merkle proofs
 - Peer banning
 - Rate limiting improved, hardening against DoS attacks
 - Schnorr aggregated signatures
 - Text-based user interface

Testnet2 testing will soon be closed.

## Testnet3 (2018)
Big and/or user-visible changes in Testnet3 are:
 - mining pools
 - Use PoW hash as block ID
 - UTXO bitmaps, an optimization that saves both space and time
 - wallet: API and browser based wallet
 - (and what more?)
[Waiting to be implemented](https://github.com/mimblewimble/grin/milestone/5):
 - PoW: allow various Cuckoo sizes
 - sync: show progress more clearly
 - Wallet: improved robustness and cleanliness
 - optimizations

## Future directions

_Will grin get/make use of..._

Instead of using any of these:

 - DLC (Discreet Log Contracts)?
 - MAST (Merkleized Abstract Syntax Trees?

...we'll use Scripless Scripts on top of Schnorr aggregated signatures which is the faster and more compatible choice for a MimbleWimble protocol/chain.

 - Vaults?
   - Presumably yes. This would make grin wallets less attractive to steal, since if the theft is detected, the stolen coins can be "destroyed".
