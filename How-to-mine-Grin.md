## Compatibility

To mine, you need:

- a recent CPU (with AVX2)
- preferably also a good graphics card (a GPU) with at least 5.5GB of fast RAM 
- some skills with linux. Windows support is upcoming - look for GrinGoldMiner which has both an open source and a Pro version.

## Preparations

1. Install `grin` and `grin-miner`.

   - Easiest is to [use a binary release](https://github.com/mimblewimble/grin/releases). Pick the one on top of Mainnet (after it's launched) or to test and learn pick Floonet.

   - Release doesn't work? Or unsure? Come to the [support chat](https://gitter.im/grin_community/support) for the freshest information about known bugs.

   - If the latest (or second to latest) [release](https://github.com/mimblewimble/grin/releases) has some known bugs that affect you, then you can [build grin](https://github.com/mimblewimble/grin/blob/master/doc/build.md) and [grin-miner](https://github.com/mimblewimble/grin-miner) yourself from latest master. 

   - Build errors? See [grin's help page for build error troubleshooting](https://github.com/mimblewimble/docs/wiki/Troubleshooting#build-errors).

2. Create an account on some pool:
   - [mwgrinpool](https://medium.com/@blade.doyle/mwgrinpool-com-a-grin-mining-pool-345d67cb8e98)
   - [Grin Mint](https://www.grinmint.com/)

   It is probably both easier and safer to mine via a pool. If you have some more mining experience and time, even better is if you can [set up your own grin node and keep it updated and synced](https://github.com/mimblewimble/docs/wiki/How-to-run-a-Grin-node). It's takes just a few minutes!

## Questions?

See the [forum post](https://www.grin-forum.org/t/grin-mining-faq-all-of-the-answers-to-your-mining-questions/71) and then maybe come to the [mining support chat](https://gitter.im/grin_community/support)

## Daily maintenance

- on grin you can mine using two algorithms. [To decide which to mine, see this guide](https://www.grin-forum.org/t/choice-of-asic-resistant-pow-for-gpu-miners/1017) and [this article from Tromp, the creator of grin's PoW](https://www.grin-forum.org/t/what-to-mine-choosing-between-cuckatoo31-and-cuckaroo29/1732/6)

## Mined grins?

1. wait about 24 hours (1440 blocks) for the mined grins to mature
2. then you can send them to someone

   - Floonet? Please send some to the [Floonet faucet](http://gringod.info/)
   - try out the various [grin wallets](https://github.com/mimblewimble/docs/wiki/Wallets)