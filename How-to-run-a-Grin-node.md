This page is intended to provide basic instructions on how to get started running a Grin node.

# Prerequisites

# Downloading the Software

The latest Grin release can be found on project [Release Page](https://github.com/mimblewimble/grin/releases). Binaries are currently provided for Linux and OSX.

Distribution-specific releases will likely appear over time, and will be listed here.

# Installing the Software

## Linux (all distributions)
Download the binary release onto a directory on your machine, and on the command prompt, unzip it, e.g.

```
tar xzf grin-v0.5.0-473188413-linux-amd64.tgz
```

This will unzip a single file called `grin`. For now, we'd recommend placing this somewhere in your home directory, and editing your path environment variable to include it. This can be done with the following commands (run from the directory in which you unzipped grin):

```
mkdir ~/grin
cp grin ~/grin
echo export PATH=~/grin:$PATH >> ~/.bashrc
source ~/.bashrc
```

# Running the Grin server


