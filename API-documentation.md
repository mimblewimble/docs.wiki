# TODO

See also
https://github.com/mimblewimble/grin/issues/1462#issuecomment-417974013

## Authentication

Authentication is done via HTTP Basic Authentication. The username is `grin` and the password can be found in the Grin data directory in the file called `.api_secret`. This file is generated when first running the Grin server. 
A 'cURL' example: 
```
$ curl --user grin http://127.0.0.1:13413/v1/
```

## API endpoints

### List available endpoints

To get a list of all available endpoint hit the top level path: `http://127.0.0.1:13413/v1/` (the trailing slash is important!).

### blocks

  Example: `http://127.0.0.1:13413/v1/blocks/76691`

  * Only UTXO can have block_height info
  * Only Coinbase outputs have the merkle_proof info

