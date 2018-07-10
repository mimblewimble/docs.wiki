## General

### Are coins pre-mined? 
No coins are pre-mined.

### How much are Testnet3 grins going to be worth?
The T3 grins are for testing purposes only, and have no value.

### Is there a block explorer?  
Both https://grinscan.net/ and http://explorer.lesceller.com are updated to work with Testnet3.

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
Not yet, but you can always run multiple instances. :)

### What's best to mine Cuckoo Cycle with, CPU or GPU?
GPU will beat CPU in general.

### What's a valid Cuckoo Cycle PoW solution?
A single 42-cycle in a graph, i.e. a cycle of length 42. This is called a share.

### What’s the difference between a finding a share and finding a block?
If you have found a share it just means that you're contributing to finding a block. To find an actual block your share also has to be of a certain minimum graph size.

### A certain graph size?
Yes, measured as the number of nodes of the graph you find that single 42-cycle in. Think of it as a way to assess how much work was put into finding your solution.

### What’s the minimum size threshold in order for my share to be accepted as a valid block?
The size threshold is dynamic, and depends on the size of the shares submitted by other miners. When Testnet3 launched, the minimum size level was set to Cuckoo30. Solutions in graphs with larger nodes than the minimum threshold are also accepted.

### "Cuckoo30"?
Defined as a 42-cycle graph solution in a graph the size of 2^30-nodes. 

### grin-miner tells me “Solution Accepted”, it’s listed as accepted in the grin node, but why have I still not received any block rewards?
The miner sends any valid cuckoo solution to the grin node. A share will be accepted even if it is of lower size than the current network minimum. A share is not a block.

### I don’t get it, why does grin-miner submit shares to the grin node that are below what's accepted?
Mining pools will use the amount of shares to estimate your graph rate and thus your payout. 

### What does GPS in mining mean, i.e. 1 GPS? 
 That’s 1 Graph Per Second, i.e. trying one random graph in one second to see if it’s a valid solution.

### How is total network GPS derived from network difficulty?
Let's assume:
* Current network minimum accepted graph size is Cuckoo30;
* Current network difficulty is 241;
* Every miner on the network is searching for solutions on graphs of the minimum size;

On average you need to search 42 graphs to find a 42-cycle.

Total Network GPS is then
```
gps = 42 * (diff/scale) / 60

where
diff = current network difficulty;
scale = (N-1) * 2^(N-30) for cuckooN cycles.

scale=29 for Cuckoo30, N=30.
scale=60 for Cuckoo31, N=31.
scale=256 for Cuckoo32, N=32.
```
In our example then, with Cuckoo30 at network difficulty 241, the total GPS of the network is ~5.82.