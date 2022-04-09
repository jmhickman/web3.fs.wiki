# Types in Web3.fs

This page will touch on the Types defined in Web3.fs that a library consumer would encounter during its use.

### RPCResponse

**Type:** `JsonProvider<nullable, SampleIsList=true>`  
where `nullable` is a string representing a list of potential RPC responses in json format. It is 'nullable' because a valid response from the RPC includes: 

`{"id":1,"jsonrpc":"2.0","result":null}`

This type is paired with a `Web3Error` in a `Result` in nearly all cases. It's visibility is restricted to the Http portion of the response pipeline, and after being bound or logged, is typically transformed into a `CallResponses` that contain a record.

### ContractBytecode

**Type:** `JsonProvider<sampleBytecode>`  
where `sampleBytecode` is, as the name suggests, a sample from a .json output from `solc`.

This type is consumed during preparing an undeployed contract for deployment.

### EARLIEST LATEST PENDING

"earliest" "latest" "pending"

Aliases used during creation of arguments sent to the RPC.

### ETHEREUM_MAINNET RINKEBY

Aliases for "0x01" and "0x04" respectively. More will be added.

### EVMDatatype

**Type:** A Discriminated Union of the following types:  
```
Tuple
TupleArray
TupleArraySz
Address
AddressArraySz
AddressArray
Uint256ofstring
Uint256ArraySz
Uint256Array
Int256ofstring
Int256ArraySz
Int256Array
Boolofbool
BoolArraySz
BoolArray
BytesSz
BytesSzArraySz
BytesSzArray
Bytesofstring
BytesArraySz
BytesArray
Function
FunctionArray
FunctionArraySz
Stringofstring
StringArraySz
StringArray
Blob
```

Obviously, not every numeric type is represented here. For various reasons (mostly around complexity) Web3.fs does not directly deal in the smaller integer types, and all of the ints are thus sized to the largest representation. 

Further, multidimensional arrays aren't supported/represented either. The 'function' types are present here, but their code handlers in the library aren't hooked up fully. This is because I encountered difficulty setting up testing in Remix (where I first mocked out how all the types were encoded) for functions used as arguments. When I get instruction on how Remix wants functions-as-arguments encoded in the input to deployed contracts, I will be able to fully support this type. 

Other than than, the types themselves are largely strings, with some exceptions. The 'tuple' 'bytes' and 'string' types require different mechanisms to be encoded and decoded, so creating arguments with them is more verbose.

'Blob' is not to be specified by the user, and is an internal mechanism used when building the hexadecimal representation of the EVM arguments.

```fsharp
// Always present in a list when used in arguments
[Address "0x2268b96e204379ee8366505c344ebe5cc34d3a46"]
// longer ( > 32 bytes) dynamic bytes members are automatically handled
[BytesArray[Bytes "0x41414141414141414141414141414141414141414141414141414141414141414242424242424242"; Bytes "0x65646362616059585756555453525150"]
[String "UTF-8 string 😂😂😂"]
// Sized arrays don't have an explicit size declaration; Just use as many members as required by the function signature
// Use integer representation, not hexadecimal
// uint256[3]
[Uint256ArraySz["1234567891234567890"; "9999999999999999999999999"; "1"]]
// For simple tuples, a one-line declaration is usually fine
// (address, uint8, uint256[])
[Tuple[Address "0x2268b96e204379ee8366505c344ebe5cc34d3a46", Uint256 "50"; Uint256Array[]]]
// more complex tuples can be broken out onto their own lines
// ((address, uint8, uint256[])[], string)
[TupleArray[
    Tuple[Address "0x2268b96e204379ee8366505c344ebe5cc34d3a46", Uint256 "50"; Uint256Array[]];
    Tuple[Address "0x2268b96e204379ee8366505c344ebe5cc34d3a46", Uint256 "10"; Uint256Array["5";"10"]];
    Tuple[Address "0x2268b96e204379ee8366505c344ebe5cc34d3a46", Uint256 "250"; Uint256Array["500000000000000"]];
    ];
    String "Whoa, complex";
]
// bools use actual boolean values
[Bool true]
```

### EVMTypeSignaling

**Type:** Discriminated Union of cases used with the `boundsCheck` function.

### EthAddress

A simple string alias. The EVM `address` indicated is tested for validity later in the pipeline, but not here at the type.

### EthTransactionHash

A simple string alias. The EVM returns this value when a transaction has been submitted to the blockchain, and is pending. It is a permanent reference to the transaction, even after inclusion into a block.

### EthMethod

**Type:** Discriminated Union of cases used to signal a desired `eth_` call to make against the RPC.

When using `makeEthRPCCall`, cases from this union are used to indicate the desired call. 

While Filter cases are present, they are not currently 'hooked up' in the library and will fail. Web3.fs must support WebSocket RPC connections for these calls to make sense.

Web3.fs does not handle 'accounts' functionality, believing instead this is best left to external signers like [Truffle Dashboard](https://trufflesuite.com/blog/introducing-truffle-dashboard/) or [Frame](https://frame.sh). As such, 'Sign' and 'SignTransaction' are not handled internally and are passed through to the signer in use. _As of this writing, Frame also does not support `eth_signTransaction`. It is hoped this will be rectified at a later date._

Because of naming conflicts, `EthMethod` cases require qualified access. 

```fsharp
EthMethod.GetBalance
EthMethod.GetTransactionReceipt
```

### Web3Error

**Type:** Mixed Discriminated Union of cases and strings

```
// Indicates malformed ABI json, or non-compliant ABI representation.
ContractParseFailure 
// Failure of the library to connect with the RPC
ConnectionError
// The inputs to RPC calls go through basic checks for correctness. In this case, 
// the 'data' field's inputs fell outside of the regex and the call is aborted.
DataValidatorError
// An error kicked up from the FsHttp library, for a variety of potential reasons. Try again.
HttpClientError
// Malformed or unexpected response from the RPC
RPCResponseError
// Not an error the user should usually see, used to indicate a need to wait and re-poll the RPC when
// waiting for a transaction to be included in the chain. May come back from other RPC calls however.
RPCNullResponse
// The user attempted to send value to a function whose state mutability isn't Payable
ValueToNonPayableFunctionError
// The address supplied doesn't meet the criteria for a valid Eth address. Note, this is not a 
// CRC check, but a basic length/character check.
EthAddressError
```

