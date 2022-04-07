# `RPCBindFunctions`

### `logRPCResult`

**Signature**: `Result<Root,Web3Error> -> Result<Root,Web3Error>`

Emits a console `printfn` from a `Result<RPCResponse.Root, Web3Error>` with either the value of a `RPCResponse.Result` or an RPC error, expressed as a Web3Error type. Intended to be used with `makeEthRPCCall`, as the other call functions incorporate their own logging or have their own pipeline connectors.

```fsharp
makeEthRPCCall web3c EthMethod.GetBlockByNumber ["0x9F6B7A"; "false"] 
|> logRPCResult
|> ignore
```
might yield
```
RPC returned:
{
  "baseFeePerGas": "0xa",
  "difficulty": "0x1",
  "extraData": "0xd883010a11846765746888676f312e31372e38856c696e7578000000000000008d2317d026f6171d5fa082088ec30dd627082a778db8279384cd35727518c37c6444fc67a3847189ad
6e455367a3a8bc91fc38a72d66d31f5a47da634670d46d00",
  "gasLimit": "0x1c9c380",
  "gasUsed": "0x54db00",
  "hash": "0x60e060b652c167fa72a82657348410b52749d318b0f5f5687a8d20dc8c36f6f0",
  "logsBloom": "0x0622c810080001000000500086000001204010004410100000010040004081120002010040202812011019c80022001098002000103a00008800010104242000240800208a02040808
0a00484000002a93000284020c032000000208a2c08a080020016003410000a021580080c04802880100018f2c0210c3980010c20000000400201400800864024a0c00001020000100800104000009028009
4000400c30020400002042008000018500100000f0008050061404108000400002000002000000201240000100004000b080520301e810000040080050021010011000600100100010812084110014000050
0000200010a100418002419801080081000048",
  "miner": "0x0000000000000000000000000000000000000000",
  "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "nonce": "0x0000000000000000",
  "number": "0x9f6b7a",
  "parentHash": "0xe468b8012dd54177fe7ec79044a21c8083dd8bedeae424b997064617b13c5c03",
  "receiptsRoot": "0xf819ddd60316ac5ff7ff0fb03d1ca0f9d329a7fb5f511808b87380b75cca2387",
  "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  "size": "0x4321",
  "stateRoot": "0x971385521c30b5002198342456dc527c885ff1c1624eee4ac3974d0655850877",
  "timestamp": "0x624b5f9d",
  "totalDifficulty": "0x10897d2",
  "transactions": [
    "0x55311e6fcc3533e2b755788fce6db0bf5539653240124f9e4766c4a4a4c5cbed",
    "0x11fe78230aa4823110de29d4d3aa88e1b9ab0dc75eeb3055c48722b3ee862d7d",
    "0x98bf76fd7bf46a5420ddff5c485e99adb77a287d446a54973f8de8465db4eea0",
    "0xc81155b9b63b147a08768cd24712498dfa147e146cd526c76d24dc48beed17f7",
    "0x399dbf6339d19f6fd644081a08869e822f6420b5c4c88fdc326e6cc2ba4e9d88",
    "0x00f9172105a16998911535e48d4b85eafeab88a731cf26ad0282c6eb86b86036",
    "0x83926584d95b05aaba261653ad25b0f1c3f183798ba6b37dccb3779859de2781",
    "0x6b9a180f1cfbec44edddef8468ee811afb584fbd2f273b2a8dcc6cf775be7cf7",
    "0xa73787fe5b69287fd03f5666a014cc8536f26d39c2f888efd517991102be660f",
    "0xa6ca167bb162a2d0987053ed2c9fb06f9844fc2f8fb4921b60717c884c33ca44",
    "0x1e69d15b434aff01f1c304d04b76565067d10b1452d387790c6ec1c7408eba83",
    "0x96d5d9d1ba5cc73888bd160767dce3be2c4984bf16d09b1c94c60fe143019854",
    "0x63319a3f2af8d4f038782d2eca71fad908fff8e15d9c00658e83c5bd60d6f2cb",
    "0x8329814a3089afd1a5a24b2b6b89948d6bb60ec55c28268b60d58805dac165ea",
    "0x7da4e2a0b89806ea3d38dd015f7ab9881e1f714af1e8525a0e2faf521eafd19a",
    "0x6668cb28cc00ef9c7aa94b8186030e5163969c89ef435b6076f1d80698577130",
    "0x8631b282baff92da32cf737e73ea874c8f5f278adeb2a2412a62ecc4c358ac51",
    "0xc81aee5ba9256e4f3741d0e690c36303602d70fcb28848051fe61a52acca7891",
    "0x4a267776eb20bc912b657006cdd5b03e07537de01fdd80befb8cd8833f5de2dd",
    "0xccb3440c622e59feb40d5493e139200b07baf9510c9b9ea8c5faf43425a8e35f",
    "0xf0571910318a0f6bd7d7f93f798fe8dc32ad9d7b49444a442352698ee571aa47",
    "0x224897e92817b365c27b74902073d3ce2f0a0953c32e82fe63b9c57f53c80f1e",
    "0xdb94fa90e981d82a8710745449b2df5e132bdaa71858053a2516903183e1b101",
    "0x5207581de0504921ec0a978dd33534472721b245c07b5d6850377f52e54e4c3f",
    "0x67269fc7a3de82ea5851252a5bf0b1e252e62cb0bfb94aeaedeb08213ad15263",
    "0x629b006864bfe18ad37bb4a0570759ba42a22077b148327637e2f058b225fed5",
    "0xba7f2262f114cd2315e131573165012df76aa37c086d0cfc89c22d66c1cca6f1",
    "0x812d537f7d7caa57e46d0eb84942a0e57bbb7c4c4485de4def96d3452f01331e",
    "0xf47206d01fa76733cc6571715ff6b009615197c0fdaf18ccd4a3b047e43a4399",
    "0x3bde6c15952dea7f12d8faa7a3adb0aecf08a3b685d9674b471ae08bd8fadb50"
  ],
  "transactionsRoot": "0x4f0d41863df9c840edd1545af1189c80a6d32652ede16abbc4f32ed4035dee3b",
  "uncles": []
```
or
```
RPC Error:
HttpClientError
  "One or more errors occurred. (No connection could be made because the target machine actively refused it. (127.0.0.1:1248))"

```

### `monitorTransaction`

**Signature:** `Monitor -> Result<EthTransactionHash,Web3Error> -> Result<CallResponses,Web3Error>`

Uses a `Monitor` (`EthTransactionHash -> Result<CallResponses,Web3Error>`) to emit a Result. Intended to be piped from `makeEthTxn` to both log the status of a pending transaction and convert from the `RPCResponse` type to the user-oriented `CallResponses` type. 

The monitor will continue to silently poll the RPC every 15 seconds by default until the transaction succeeds, fails, or the program is terminated. The timing can only be modified by changing the value of `Async.Sleep` in `callLoop` in `ReceiptManager.fs`.

```fsharp
// create a monitor
let monitor: Monitor = createReceiptMonitor web3c

makeEthTxn web3c constants deployedContract "someFunction" [] "0"
|> monitorTransaction monitor
|> ignore
```
yields

```
Beginning monitoring of transaction "0x765bff94b73cd6eb0d676662b86d80b5f8caef1abc678f8380dacb7020259939"
Transaction receipt: { blockHash =
   "0xb8a33e7e116346b173853411eda2521f2cb11d3bbbd3ed726be6c333950b02fb"
  blockNumber = "0x9ee7da"
  contractAddress = Some "0x1a4bbe1d61b88c883a110d78105d98d683871c74"
  cumulativeGasUsed = "0xa8838a"
  effectiveGasPrice = "0x3b9aca09"
  from = "0x2268b96e204379ee8366505c344ebe5cc34d3a46"
  gasUsed = "0x119239"
  logs = []
  logsBloom =
   "0x00000000000000000000000000000000000000000000000000000000000000000000000000000<SNIP>"
  status = "0x1"
  toAddr = "null"
  transactionHash =
   "0x765bff94b73cd6eb0d676662b86d80b5f8caef1abc678f8380dacb7020259939"
  transactionIndex = "0x35"
  tType = "0x2"
  isNull = false }
```

# ContractFunctions

### `wrapFunctionHash` `wrapFunctionInputs` `wrapFunctionMutability`

**Signature:** `string -> FunctionSearchTerm` and `StateMutability -> FunctionSearchTerm`

Intended as convenience functions for wrapping items used in `findFunction`. `findFunction` depends on typed arguments to work, and these ease the creation of those typed search inputs.

```fsharp
"(uint256,address[])" |> wrapFunctionInputs
"0x5f68bbc1" |> wrapFunctionHash
Pure |> wrapFunctionMutability
```

### `loadDeployedContract`

**Signature:** `Keccak -> string -> string -> ABI -> Result<DeployedContract,Web3Error>`

Creates a representation of a deployed Solidity/Vyper contract for use with Web3.fs. The call functions depend on referencing a deployed contract in order to determine what address to interact with, what function, and what arguments. The contract also contains references to Events and Errors. Please see the Types entry for `DeployedContract` for more details.

This function is best paired with `bindDeployedContract`, which returns a list of successfully imported/parsed contracts. Most invocations will also include a `List.head` in order to grab the assumed existing only result.

**At this time, Web3.fs doesn't support websocket connections to RPCs, and so interacting with Events is not supported.**

```fsharp
// Create a keccak digest object
let digest = newKeccakDigest

let testContractAddress = "0x1a4bbe1d61b88c883a110d78105d98d683871c74"
let deployed = loadDeployedContract digest testContractAddress RINKEBY testContractABI 
|> bindDeployedContract 
|> List.head
```

### `prepareUndeployedContract`

**Signature:** `Keccak -> RawContractBytecode -> EVMDatatype list option -> string -> ABI -> Result<UndeployedContract,Web3Error>`

Creates an `UndeployedContract` record, representing a Solidity/Vyper contract ready to be deployed to Ethereum. This record is used with `deployEthContract` to perform the deployment transaction.

```fsharp
// ABI, may be a string as shown here, or it can be pulled from a file on disk
let testContractABI =
  """[{"inputs":[{"internalType":"address","name":"aa","type":"address"}] ... """ |> ABI

// Retrieve the bytecode, here from a file. This is the normal json output of `solc` or remix, etc.
let testContractBytecode =
  returnBytecodeFromFile """C:\Users\user\Contract.json"""

// RINKEBY and ETH constants are already defined. Otherwise, use a hexadecimal chainId, "0x02" or similar. Constructor
// arguments if present should be [EVMDatatype] |> Some
let contract = prepareUndeployedContract keccakDigest testContractBytecode None RINKEBY testContractABI
```

# RPCConnector

### `createWeb3Connection`  
                                                  
**Signature:** `string -> string -> Web3Connection`

`type Web3Connection = HttpRPCMessage -> Result<RPCResponse.Root, Web3Error>`

A partial application used to set up a connection to an Ethereum RPC node. No Http connection is created immediately upon invocation; instead, a MailboxProcessor is initialized with a `PostAndReply` channel and waits for an `HttpRPCMessage` to arrive in its mailbox. The message is then used to build the Http request, which is then sent to the RPC.

It is convenient to use the web3 connection application as part of a larger partial application with `makeEthCall` or `makeEthTxn` etc.

```fsharp
// RPC and JSON-RPC version, typically '2.0'
let web3c = createWeb3Connection "http://127.0.0.1:1248" "2.0"
```

### `makeEthRPCCall`

**Signature:** `Web3Connection -> EthMethod -> string list -> Result<Root,Web3Error>`

This function is used to handle most of the `eth_` JSON-RPC callspace. While the filter and subscription functions are not yet supported, most others are. Functions that will be deprecated on the merge of Ethereum 1.0 and 2.0 have been dropped, though they can be manually constructed by crafting HttpRPCMessage records and using with with a Web3Connection. Please see Types.fs in the "Eth Method Types" and "Eth Parameter Types" sections for a list of the supported `eth_` calls. 

`EthMethod` is used to signal which call to perform, and the `string list` is passed in as the set of arguments required from some calls. Constants are supplied for "latest", "earliest" and "pending".

It is convenient to partially apply this function with the `Web3Connection`, or even along with a specific call, if it is frequently used.

```fsharp
makeEthRPCCall web3c EthMethod.GasPrice [] 
|> logRPCResult
|> ignore

makeEthRPCCall web3c EthMethod.GetBalance ["0x2268b96e204379ee8366505c344ebe5cc34d3a46"; LATEST]
|> logRPCResult
|> ignore

let callRPC = makeEthRPCCall web3c
let getAddresses = callRPC EthMethod.Accounts[]
```

### `makeEthTxn`

**Signature:** `Web3Connection -> ContractConstants -> DeployedContract -> FunctionIndicator -> EVMDatatype list -> string -> Result<EthTransactionHash,Web3Error>`

This function performs the `eth_sendTransaction` call on the RPC node. As a result, a transaction hash will be returned from the Ethereum network, which will evolve into a receipt once the transaction has been included in a block. This process can be monitored using `monitorTransaction`.

This function uses the `ContractConstants` record to provide defaults for several common arguments to Ethereum calls, such as the `from` address, gas parameters, etc. Please see the `ContractConstants` entry for more information.

A `FunctionIndicator` is used to perform a lookup at the time the call is assembled to determine the function to be called on the deployed contract. `findFunction` will return such an indicator, or it can be supplied in-place with the cast `ByString`.

Unlike `makeEthRPCCall`, the argument list does not require a Option, and so can be freely created with no additional casts.

The trailing string is the Ethereum 'value' argument, used in `Payable` functions to transmit Eth to a function. Non-0 values should be specified in hexadecimal, and are denominated in **wei**. 

A check is performed during call construction and will return `ValueToNonPayableFunctionError` if a non-0 value is passed to a function whose state mutability is `Nonpayable`. Similarly, a warning will be emitted when a 0 value is sent to a `Payable` function, but it will be sent anyway, as this may be intended.

```fsharp
// load a deployed contract from the blockchain
let constants = createDefaultConstants "0x2268b96e204379ee8366505c344ebe5cc34d3a46" 
let deployed = loadDeployedContract keccakDigest testContractAddress RINKEBY testContractABI |> bindDeployedContract |> List.head

makeEthCall web3c constants deployed ("mintToken" |> ByString) [] "0"
|> monitorTransaction monitor
|> ignore
```
might yield

```
Transaction receipt: { blockHash =
   "0x9701b56960d5b002fba16e7b30e8fe8f37fbbbd5daa76c4ee36e70f5d8dae1e6"
  blockNumber = "0x9ee7e2"
  contractAddress = Some "null"
  cumulativeGasUsed = "0xabcd34"
  effectiveGasPrice = "0x3b9aca0a"
  from = "0x2268b96e204379ee8366505c344ebe5cc34d3a46"
  gasUsed = "0xac59"
  logs = []
  logsBloom =
   "0x000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000<SNIP>"
  status = "0x1"
  toAddr = ""0x1a4bbe1d61b88c883a110d78105d98d683871c74""
  transactionHash =
   "0xb2b50ef8208928dafedc83afef0c9fe2a6a4cf5805db64f073671ab4cb7fee45"
  transactionIndex = "0x33"
  tType = "0x2" }
```

### `makeEthCall`

**Signature:** `Web3Connection -> ContractConstants -> DeployedContract -> FunctionIndicator -> EVMDatatype list -> Result<CallResponses,Web3Error>`

This function is nearly identical to `makeEthTxn`, differing only in signature (no 'value' passed, as EVM functions with `Pure` or `View` state mutability cannot be `Payable`) and the actual RPC call made (`eth_call`)

```fsharp
// Demonstrating referencing a function other than ByString
let byFunctionHash = ("0x035dee5e" |> wrapFunctionHash)
let seeNothing0 = findFunction deployed byfunctionHash |> List.head

makeEthCall web3c constants deployed seeNothing0 []
|> ignore
```

might yield

```
Call successful, got: "0x0000000000000000000000002268b96e204379ee8366505c344ebe5cc34d3a46"
```

### 'deployEthContract`

**Signature:** `Web3Connection -> ContractConstants -> UndeployedContract -> Result<EthTransactionHash,Web3Error>`

This function performs a customized `eth_sendTransaction` used to deploy a contract's bytecode to Ethereum. As the `UndeployedContract` contains nearly all of the information required, only the Web3Connection and any constants applied are necessary to complete the transaction.

If multiple contracts are to be deployed to the same network, a sensible partial application could be

`let deployer = deployEthContract web3c constants`

```fsharp
// Demonstrated as a piped flow from `prepareUndeployedContract`
prepareUndeployedContract keccakDigest testContractBytecode None RINKEBY testContractABI
|> Result.bind deployer
|> monitorTransaction monitor
|> ignore
```

# ReceiptManager

### `createReceiptMonitor`

**Signature:** (HttpRPCMessage -> Result<RPCResult.Root,Web3Error>) -> EthTransactionHash -> Result<CallResponses,Web3Error>

Much like the `createWeb3Connection` function, this returns a partially applied function ready to receive an `EthTransactionHash` and return a Result<>. The `Monitor` will set up a polling Http RPC call to the node, firing every 15 seconds, checking to see if a submitted Ethereum transaction has been included in a block. Once it returns it will log the contents of the included transaction to the console.

As can be inferred from the signature and preceding examples, this function is intended to be pipelined with other functions using the `monitorTransaction` Result binder.

```fsharp
contractTransaction doNothing0 [Address "0x2268b96e204379ee8366505c344ebe5cc34d3a46"] "0"
|> monitorTransaction monitor
|> ignore
```

# ABIFunctions

### `boundsCheck`

**Signature:** `EVMTypeSignaling -> string -> bool`

In order to keep Web3.fs simple in construction, it avoids the use of reflection. An unfortunate result of this is that properly typed representations of the EVM's numeric datatypes aren't easily constructed. Technically, the EVM supports any signed/unsigned integer whose size is `sz % 8 = 0`. This would quickly inflate to a preposterous quantity of types, bloating the library. As a result, a selection of numeric sizes has been selected, and this function allows an input to be tested to see if it is in-bounds of the signaled type. If the result is `true`, then the value can be included in the arguments to a function that is bounded by that type without worry of an overflow/underflow.

For example, if the canonical representation of the EVM function is `someFunction(uint8,address,int256[])`, the user can use `boundsCheck EVMUint8 "123"` and see that the result was `true`. 

This is of limited utility when the library user is directly constructing arguments. However, it can be more useful if the inputs to the `boundsCheck` are coming from outside the domain, such as with console input, HTML form data, POST body, etc.

```fsharp
let someInput = getSomeInput form1
// someInput eval: "68442"
match boundsCheck EVMUint16 someInput with
| false -> returnUIError "Quantity too large or less than 0" |> Error
| true -> doSomethingElse |> Ok
//false
```

### `unwrapEVMValue`

**Signature:** `EVMDatatype -> string`

This function is a convenience for unwrapping EVMDatatype values from Web3.fs' internal representation into a string that can be used elsewhere. All array types come back as a single string concatenated by commas. This could be used as the input to a Json serializer, split into new Lists, etc.

```fsharp
Address "0xe5c511f44de51360941ec26eaa6f137aa214d837" |> unwrapEVMValue
// "0xe5c511f44de51360941ec26eaa6f137aa214d837"
```

### `returnOutputAsEVMDatatypes`

**Signature:** `DeployedContract -> FunctionIndicator -> string -> EVMDatatype list`

The EVM returns data in the form of a long hexadecimal string. While the skilled can read this, it is more useful to decompose the hex string back into Web3.fs' type system for further use. This function performs this task, using the contract the call was made against and the function that was called, along with the raw hexadecimal string response. The result conforms to the **Web3.fs** representation of the output for the given function. 

This is an important distinction; because of the concessions made to numeric types, **all of those outputs will be typed to 256 bits (32 bytes) wide, even if the canonical representation is smaller.** The `DeployedContract` retains the canonical representation of all inputs and outputs, and that can be consulted when the real width of the numerics needs to be used.

```fsharp
returnOutputAsEVMDatatypes contract someFunction1 "0x0000000000000000000000005B38Da6a701c568545dCfcB03FcB875f56beddC40000000000000000000000005B38Da6a701c568545dCfcB03FcB875f56beddC4"
// AddressArraySz ["0x5B38Da6a701c568545dCfcB03FcB875f56beddC4"; "0x5B38Da6a701c568545dCfcB03FcB875f56beddC4"]
```

### `createDefaultConstants`

**Signature:** `string -> ContractConstants`

This function is a shorthand way to generate a `ContractConstants` record, requiring only the address used as the 'from' in many Ethereum calls. The rest of the `ContractConstants` fields can be modified normally using `with`. Please see the `ContractConstants` type entry for more information on the other fields.

```fsharp 
let constants = createDefaultConstants "0x2268b96e204379ee8366505c344ebe5cc34d3a46"
```

# Helpers

### `findFunction`

**Signature:** `DeployedContract -> FunctionSearchTerm -> FunctionIndicator list`

This function is used internally by the library during call/txn construction to reference a specific EVM function out of a `DeployedContract.` That function's properties are then used to build the call.

This function can also be useful for library consumers to partially apply or bind values to specific contract functions. To interrogate a project, one could map over the functions from a set of contracts while also mapping over a set of desired terms or signatures, pulling out specific matching EVMFunctions, state mutability, etc. 

**A matching `findEvent` will be added to the library once the underlying functionality has been patched in.**

```fsharp
let doNothing0 = findFunction (Name "doNothing0") deployed |> List.head
let seeNothing0 = findFunction ("0x035dee5e" |> wrapFunctionHash) deployed |> List.head
```

### `bindDeployedcontract`

**Signature:** `Result<'a,'b> -> 'a list`

Technically a generic, it is intended to be used after calling `loadDeployedContract` to retrieve a list of the imported contracts, or return an empty list. If there is some doubt about the successful import of a contract's ABI, this list should be tested for contents (or `List.tryHead` used) before blindly calling `List.head`.

### `prepend0x` `strip0x`

**Signature:** `string -> string`

Mostly used internally by the library, these are exposed for convenience to consumers. `prepend0x` will prepend `0x` to a string **that lacks it**. Otherwise, the string is returned unmodified.

Similarly, `strip0x` will remove the hexadecimal indentifier **if present**. 

### `bigintToHex`

**Signature:** `string -> string`

A somewhat misleading name, this function takes a large integer **in string form** and parses it into a `BigInteger`, and then uses the `ToString()` formatter to emit it as a hexadecimal string. Contains no error checking, so don't feed it weird representations of numbers. Call it manually if you must use those formattings.

### `hextoBigInt`

**Signature:** `string -> BigInteger`

Takes a hexadecimal representation of an integer and returns the corresponding `BigInteger`. Contains no error checking, so have a care for what you feed into it. Specifically, the EVM uses two's compliment values, so note when leading 0's may be needed, or else you might get an very unexpected value.

### `convertWeiToEth`

**Signature:** `BigInteger -> string`

Returns an amount of wei as represented in Eth units, as a string. Since the EVM doesn't deal in 'Eth' units, this is mostly for printing/display purposes to users, and not for manipulating values for contracts. Typically would be paired with `hexToBigInt` to get the quantities right out of return values.

### `convertEthToWei`

**Signature:** `string -> BigInteger`

Returns the quantity of wei represented by the string of Eth units. Commonly paired with `bigintToHex` to create a wei value from user input (which isn't typically in wei). 

### `newKeccakDigest`

**Signature:** `Keccak`

Simple alias for `Keccak(KeccakBittype.K256)` from the Sha3Core library.

### `returnBytecodeFromFile`

Signature: `string -> RawContractBytecode`

Takes in a file path as a string, and does the work of extracting the bytecode from a typical 'solc' .json file. This is done using a Type Provider trained on a sample of such a .json file. 
