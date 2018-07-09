### Are coins pre-mined? 
No coins are pre-mined.

### How can I get some grins? Is there a faucet?
There is no faucet for T3 yet, but there likely will be some provided by the community. Your best bet is to either mine some grins yourself or join the gitter chat and ask someone to send you some grins.

### How much are Testnet3 grins going to be worth?
The T3 grins are for testing purposes only, and have no value.

### Is there a block explorer?  
https://grinscan.net/ is updated to work with Testnet3.

### I’m running a grin node, it seems like I’m synced, but I’m not mining anything, why is that?
You need to clone, build, and run [grin-miner](https://github.com/mimblewimble/grin-miner) separately from your [grin](https://github.com/mimblewimble/grin) node in order to mine.

### Can I just run grin-miner?
You need to run both the grin node and grin-miner. Alternatively you can point your miner to someone else’s node (if they’ve made the stratum server publicly available), but this also means that they will receive the block rewards.

### What's a valid Cuckoo Cycle PoW solution?
A single 42-cycle, i.e. a cycle of length 42, in a graph. This is called a share.

### What’s the difference between a finding a share and finding a block?
If you have found a share it just means that you're contributing to finding a block. To find an actual block your solution also has to have the right difficulty.


### grin-miner tells me “Solution Accepted”, it’s listed as accepted in the grin node, but why have I still not received any block rewards?
The miner sends any valid cuckoo solution to the grin node. A share will be accepted even if it is of lower difficulty than the current minimum. A share is not a block.


### I don’t get it, why does grin-miner submit shares to the grin node that are below network difficulty?
Mining pools will use the amount of shares to estimate your graph rate and thus your payout. 

### What does GPS in mining mean, i.e. 1 GPS? 
 That’s 1 Graph Per Second, i.e. trying one random graph in one second to see if it’s a valid solution.

### What is “Immature Coinbase”?  
After you’ve successfully mined your block, another 1000 blocks need to be found in order for your coinbase to mature. Prior to this occurring, the outputs cannot be spent.

### When will Mainnet be launched?
When it’s ready.
