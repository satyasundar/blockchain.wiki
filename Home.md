Welcome to the blockchain wiki!

To hard compile in solc

`$ solc --combined-json abi,bin Faucet.sol > Faucet.json`

It will create a Faucet.json. To see the raw Faucet.json


$ cat Faucet.json

Take this raw json and assign to a var in geth console.


`> faucetCompiled = {...Faucet.json...}`

Now **faucetCompiled** is a compiled contract available in geth console.


