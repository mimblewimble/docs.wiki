RECENT CHANGES:

* (7 Feb 2019) Creation for Grin v1.0.x, Author: @garyyu

# Grin Wallet API Guide
- [General Information](#general-information)
    - [Configuration](#wallet-configuration)
    - [Data Directory](#data-directory)
    - [Logging Output](#logging-output)
    - [API Password](#api-password)
- [Wallet Sending via API](#wallet-send-apis)
    - [HTTP/s](#http-method)
    - [File](#file-method)
    - [Keybase](#keybase-method)
- [Wallet Query via API](#wallet-query-apis)
    - [Outputs Query](#outputs-query)
    - [Transaction Query](#txs-query)
    - [Summary Query](#summary-query)
- [How to Collaborate Sending and Query](#send-and-query)
- [Some Special Use Cases](#special-use-cases)

# General Information

This doc is for the Grin wallet API practical usage guide, not the wallet API doc. For detailed wallet APIs reference, please read doc [Wallet Owner API](https://github.com/mimblewimble/grin/blob/master/doc/api/wallet_owner_api.md) and [Wallet Foreign API](https://github.com/mimblewimble/grin/blob/master/doc/api/wallet_foreign_api.md).

## Wallet Configuration

By default, the wallet configuration file `~/.grin/main/grin-wallet.toml` will be automatically generated on the 1st run of `grin wallet`. And `main` will be replaced as `floo` if you're running in Grin Floonet.

**Note**: On all following introductions, I will only write `main` for mainnet. If you're runing Floonet, please remember to replace `main` as `floo`.

Some default configuration need to be modified according to your practical requirements:
1. Listen Interface:
```
#host IP for wallet listener, change to "0.0.0.0" to receive grins
api_listen_interface = "0.0.0.0"
```
And remember to double check the listening interface after you start wallet listening:
```
netstat -tlna | grep 3415
```
For example, my output is:
```
tcp        0      0 127.0.0.1:3415          0.0.0.0:*               LISTEN 
```
that means my wallet's listening on localhost only.

**Note**: For **send-only** wallet, it's OK to keep `api_listen_interface = "127.0.0.1"` as the default configuration for it.

2. API Secrets

On the 1st time running of grin, a random API secret will be generated into `~/.grin/main/.api_secret` file. You can use your own secret but please make sure using some kinds of password generator to ensure this secret has enough complexity.

```
#path of the secret token used by the API to authenticate the calls
#comment it to disable basic auth
#api_secret_path = "/Users/garyyu/.grin/main/.api_secret"

#location of the node api secret for basic auth on the Grin API
#node_api_secret_path = "/Users/garyyu/.grin/main/.api_secret"

#where the wallet should find a running node
check_node_api_http_addr = "http://127.0.0.1:3413"
```
These are my configurations, and yours should be different on the home directory name.

As you see, I disabled the wallet API secret, it's ONLY for the conveniency of the following demos and this API secret is **strongly** suggested on the production environment. Same for the node API secret. (`node` means a Grin server)

Regarding the `check_node_api_http_addr`, in my case I have a Grin server running on same server, so I can use `"http://127.0.0.1:3413"`. If you're using an external Grin server, you can modify this to point to your Grin server. `3413` is the default node API port.



[To Be Completed]


