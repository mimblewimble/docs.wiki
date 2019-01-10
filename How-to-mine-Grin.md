[WIP]

# Prerequisites

* Linux or MacOS (Windows is not currently supported by grin-miner, though there are some possible [alternatives](Community-projects#miners))
* A relatively recent CPU
* For mainnet mining, a Recent GPU with 6GB minimum for Cuckaroo29. Nvidia 1080/2080/ti series are known to work well. Support for AMD cards via OpenCL exists but is a recent development. 

These instructions also assume you've downloaded and installed the Grin software, are running a synced node, and have initialized and are comfortable with running a wallet
* [How to Run a Grin Node](How-to-run-a-Grin-node)
* [How to use the Grin wallet](How-to-use-the-grin-wallet)

# Grin POW Basics

Grin accepts 2 Proofs-of-Work. Both are variants of a concept called 'Cuckoo Cycle'.

* **CuckARoo** (or ASIC Resistant) is intended to be mined by GPUs. It can be mined using a 6GB+ GPU.
* **CuckAToo** (or ASIC Tuned) is intended to be mined by ASICs in the future. It can also be mined using 11GB+ GPUs.

Cuckoo family solvers use something called Graph Size as a parameter. This determines how much memory is needed to mine. CuckARoo uses a graph size of 29, while CucAToo uses a graph size of 31+, hence the different memory requirements.

Cuckoo uses number of graphs searched per second, or GPS, to determine how fast someone is mining. You will generally see the term GPS as opposed to Hashrate when using Grin. The terms are used somewhat interchangeably, but GPS is more correct.

At launch, Grin will adjust to target 90% of blocks be GPU mined, and 10% ASIC mined. Under current plans, this will gradually change to 0% GPU and 100% ASIC over 2 years.

# Downloading the grin-miner Software

The latest Grin-miner release can be found on the project [Release Page](https://github.com/mimblewimble/grin-miner/releases). Binaries are currently provided for Linux and OSX.

Distribution-specific releases will likely appear over time, and will be listed here.

# Installation

## Linux (all distributions)
Download the zipped binary to your machine, and unzip it using the terminal. This will unzip into a directory called `grin-miner` which contains the `grin-miner` binary, GPU and CPU mining plugins, and the main configuration file, `grin-miner.toml`. 

For now, we'd recommend placing this somewhere relative to your home directory, and editing your path environment variable to ensure the `grin-miner` executable is available from wherever you run it. All of this can be done by running the following commands in the directory to which you downloaded grin-miner.

```
tar -C ~/ xzf grin-miner-v0.5.1-473188413-linux-amd64.tgz
echo export PATH=~/grin-miner:$PATH >> ~/.bashrc
source ~/.bashrc
```

# Running Grin in Mining Mode

## Configure Grin's stratum (mining) server

In the file `~/.grin/grin-server.toml`, change:

```
enable_stratum_server = false
```

to

```
enable_stratum_server = true
```

## Run Grin wallet listener and Node

In one terminal window, run the wallet listener (entering your wallet password when prompted)

```
grin wallet listen
```

In another, run your Grin node:

```
grin
```

# Configure grin-miner