## General

### Are coins pre-mined? 
No coins are pre-mined.

### How much are Testnet3 grins going to be worth?
The T3 grins are for testing purposes only, and have no value.

### Is there a block explorer?  
All three block explorers are updated to work with Testnet3, see them at https://grinscan.net/, https://grinexplorer.net and http://explorer.lesceller.com.

### When will Mainnet be launched?
When it’s ready.

## Wallet

### How can I get some grins? Is there a faucet?
There is no faucet for T3 yet, but there likely will be some provided by the community. Your best bet is to either mine some grins yourself or join the gitter chat and ask someone to send you some grins.

### What is “Immature Coinbase”?  
After you’ve successfully mined your block, another 1000 blocks need to be found in order for your coinbase to mature. Prior to this occurring, the outputs cannot be spent.

## Mining / Cuckoo Cycle Proof of Work

### I’m running a grin node, it seems like I’m synced, but I’m not mining anything, why is that?
You need to clone, build, and run [grin-miner](https://github.com/mimblewimble/grin-miner) separately from your [grin](https://github.com/mimblewimble/grin) node in order to mine.

### Can I just run grin-miner?
You need to run both the grin node and grin-miner. Alternatively you can point your miner to someone else’s node (if they’ve made the stratum server publicly available), but this also means that they will receive the block rewards.

### Is there a miner that works for Windows?
At the moment, [GrinGoldMiner](https://github.com/mozkomor/GrinGoldMiner) is your best bet.

### Can I mine with multiple GPUs?
Yes, configure your `grin-miner.toml` with multiple devices.

### What's best to mine Cuckoo Cycle with, CPU or GPU?
GPU will beat CPU in general.

### What's a valid Cuckoo Cycle PoW solution?
A single 42-cycle in a graph of at least 2^30 nodes, i.e. a cycle of length 42.

### What’s the difference between a finding a share and finding a block?
The network can operate at a fairly high difficulty in order for blocks to be found on average every minute. To allow miners to contribute intermediate work, mining pools accept solutions that hashes at much lower difficulty. This is called a share. On average, a certain number of shares will result in finding a block. So if the network difficulty is `D` and the mining pool difficulty is `d` with `D > d`, on average `D/d` shares will be required for the pool to find a block.

### The size of the graph?
Yes, measured as the number of nodes of the graph you find that single 42-cycle in. The lowest number of nodes that is allowed is 2^30, which we call cuckoo30. Graphs with more nodes in them require more memory and effort to solve, which is why we scale the difficulty with the size. For cuckooN the scaling factor is given by (N-1)*2^(N-30). This means cuckoo30 solutions are scaled by 29, cuckoo31 by 60, cuckoo32 by 124 etc.

### What’s the minimum graph size in order for my share to be accepted as a valid block?
The minimum size is currently 2^30, or cuckoo30. Solutions in graphs with larger nodes than the minimum threshold are also accepted. In the future this threshold might be increased via soft forks.

### grin-miner tells me “Solution Accepted”, it’s listed as accepted in the grin node, but why have I still not received any block rewards?
The miner sends any valid cuckoo solution to the grin node. A share will be accepted even if it is of higher difficulty than the network difficulty. A share is not a block.

### I don’t get it, why does grin-miner submit shares to the grin node that are below what's accepted?
Mining pools will use the amount of shares to estimate your graph rate and thus your payout. 

### What does GPS in mining mean, i.e. 1 GPS? 
 That’s 1 Graph Per Second, i.e. trying one random graph in one second to see if it’s a valid solution.

### How is total network GPS derived from network difficulty?

On average you need to search 42 graphs to find a 42-cycle.

Also on average you need to find diff/scale 42-cycles to solve a block, where
```
diff = current network difficulty, and
scale = (N-1) * 2^(N-30) for cuckooN cycles.
(e.g. 29 for cuckoo30, 60 for Cuckoo31,  and 124 for Cuckoo32)
```
Finally, graphs per second is graphs per block divided by the blocktime in seconds.

Total Network GPS is then
```
gps = 42 * (diff/scale) / 60
```
As an example, let's assume:
* Everyone is mining cuckoo30;
* Current network difficulty is 241;

Then, the network GPS is 42 * 241/29 / 60 ~5.82.