# Smart Contract: Hyperledger-Fabric and Ethereum 

- [Hyperledger Fabric](#hyperledger-fabric)
  - [Smart Contract](#smart-contract)
    - [Contract Class](#contract-class)
    - [Transactions](#transactions)
    - [Supporting Data Types](#supporting-data-types)
    - [Writing to Ledger](#writing-to-ledger)
  - [Application](#application)
  - [Drawbacks](drawbacks)
- [Ethereum](#ethereum)
  - [Pros](#pros])
  - [Cons](#cons)
  - [Structure](#structure)
    - [Contract as Class](#contract-as-class)
    - [State Variables](#state-variables)
    - [Functions](#functions)
    - [Function Modifiers](#function-modifiers)
    - [Events](#events)
    - [Struct Types](#struct-types)
    - [Enum Types](#enum-types)
- [DSL for Smart Contracts](#dsl-for-smart-contracts)

## Hyperledger Fabric

Hyperledger Fabric supports **Go**, **Javascript**, and **Java** languages to define smart contracts. In the following sections, I explain briefly parts of a Hyperledger's **smart contract** and what a developer should define in order to use the smart contract in an **application**. Th explain below is based on the use of Java to define the smart contract. The following is the class diagram of the [Asset Transfer demo](https://hyperledger-fabric.readthedocs.io/en/latest/write_first_app.html) of Hyperledger Fabric.

![asset_transfer](https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/master/images/asset_transfer.png)

### Smart Contract

#### Contract Class

A contract can be defined by adding `@Contract` annotation to a Java file. Within the annotation, we can supply additional information, such as name, description, license, and author. 

A `@Default` should be added to a class indicating that the class in the default contract. The annotation is also useful since some smart contracts can have multiple contracts.

A contract class also should implements `ContractIterface`. For example:

```java
@Contract(
        name = "basic",
        info = @Info(...)))
@Default
`public final class AssetTransfer implements ContractInterface {
	...
}
```

A smart contract defines the **transaction logic** that controls the lifecycle of a business object contained in the world state. A smart contract is **packaged into a chaincode which is then deployed to a blockchain network**.

#### Transactions

A method is used to define  a transaction that can be executed by a smart contract. The method should be annotated with `@Transaction`.  The transaction can be a type of `intent=Transaction.TYPE.SUBMIT` to submit data to a ledger and `intent = Transaction.TYPE.EVALUATE` to evaluate data.

The first parameter of the method should receive the context, with type `Context`, of the transaction.  The rest of the parameters are any values required for the transaction. For example:

```java
@Transaction(intent = Transaction.TYPE.SUBMIT)
    public Asset UpdateAsset(final Context ctx, final String assetID, final String color, final int size, final String owner, final int appraisedValue) {
	...
	return newAsset;
}
```

#### Supporting Data Types

For complex data types, a class can be used, but it should be annotated with `@DataType`. The class level annotation indicating this class can be returned or passed to the transaction/operation functions above. The`@Property` annotation is used to define fields inside the data type.  For example:
```java
@DataType()
public final class Asset {
	@Property()
	private final String assetID;
	@Property()
	private final String color;
	...
}
```

#### Writing to Ledger

In order for a transaction to write data to a ledger, it follows the following steps:

```java
Context context;
ChaincodeStub stub = context.getStub();
stub.putState(key, data);
```
First, the parameter context passed as the first parameter of the transaction method above is used to get the `ChaincodeStub`.  The `stub`'s`putState(key, data)` method is used to put the data into a ledger. However, it doesn't effect the ledger until the transaction is validated and successfully committed. 

### Application

In order to access a smart contract from a blockchain network, an app commonly follows these steps:
```java
Gateway.Builder builder = Gateway.createBuilder();
Wallet wallet = Wallets.newFileSystemWallet(walletPath);
builder.identity(wallet, "appUser").networkConfig(networkConfigPath).discovery(true);
Gateway gateway = builder.connect();
Network network = gateway.getNetwork(networkName);
Contract contract = network.getContract(contractName, namespace);
byte[] result1 = contract.submitTransaction("CreateAsset", other parameters, ... );
byte[] result2 = contract.evaluateTransaction("AssetExists", other parameters, ... );
```
`Gateway` is a way for an app to connect to a network. To create a `gateway`, a `gateway builder` requires `Wallet`, the identify of the user (usually a certificate issued by a Certificate Authority), and `networkConfigPath` that defines the connection profile.

Once a `gateway` is created, a `network` can be accessed using its name. We can retrieve a `contract` from the network using `getContract` method using the contract name and its namespace. 

Using the contract, we can submit a transaction using the `submitTransaction` method with the first parameter is the name of the transaction defined in the contract class with type `Transaction.TYPE.SUBMIT` .  We can also perform evaluation using the `evaluateTransaction` method with the first parameter is the name of the transaction defined with type `Transaction.TYPE.EVALUATE` . 

### Drawbacks

The drawbacks of Hyperledger Fabric Smart Contract are discussed by https://ieeexplore.ieee.org/document/8666486. Mostly are related to uncertainty (e.g. different results for different peers) due to the features of general programming languages that allow/promote it, such as random functions, threads/concurrency, accessing external files, etc.



## Ethereum 

we can use **Solidity** and **Vyper** languages to create contracts in Ethereum. Solidity defines a contract as "a collection of code (its *functions*) and data (its *state*) that **resides at a specific address on the Ethereum blockchain**". The following sections focus on Solidity. 

### Pros

1. It supports multilevel inheritance.
2. Multiple contracts can interact with each other.
3. Type-safe

### Cons

1. The language is still young:
   1. There might anti-patterns in the future. "Formal verification, assertions, etc… are all out of the window "
   2. Array and String operations are complex since there is no standard library for these yet, and some other oddities regarding these two types. For example, String[] cannot be set as the type of parameters and return.
   3. Limited expressiveness.
2. Isolated from the real world. No other information can be added without executing a transaction. Data is passed as parameters.
3. Immutability:
   1. Once deployed, contract cannot be upgraded. No additional features can be added.
   2. Developers have to make it right the first time.
   3. No patch can be applied if a contract has bugs. security flaws, or vulnerable logics.

### Structure

#### Contract as Class 

```
pragma solidity >=0.4.0 <0.8.0; // pragma (directive) is used to specify compiler 

contract ChildXAndY is ParentX, ParentY { //support multiple inheritance 
    // ...
}
```

Solidity also supports abstract contracts. 

#### **State Variables (Fields in Java)**

```
contract SimpleStorage {
	uint storedData; // State variable
```

#### Functions  (Methods in Java)

```
contract SimpleAuction {
    function bid() public payable { // Function, PAYABLE means the function can receive ether
        // ...
    }
}

// Helper function defined outside of a contract
function helper(uint x) pure returns (uint) { // pure is used if none internal state is changed
    return x * 2;
}
```

#### Function Modifiers

A modifier performs validation before a function is executed. 

```
 modifier onlyOwner {
 	require(msg.sender == owner);
    _;
 }
 
 function changePrice(uint _price) public onlyOwner {
    price = _price;
 }
```

#### Events

Events are used for logging. The `emit deposit` below logs the parameters when `function deposit` is executed.  Events can be subscribed using Javascript to monitor the execution of a smart contract. 

```
event Deposit(
        address indexed _from,
        bytes32 indexed _id,
        uint _value
    );

    function deposit(bytes32 _id) public payable {
        emit Deposit(msg.sender, _id, msg.value);
    }
```

#### Struct Types

```
contract Ballot {
    struct Voter { // Struct
        uint weight;
        bool voted;
        address delegate;
        uint vote;
    }
}
```

#### Enum Types

```
contract Purchase {
    enum State { Created, Locked, Inactive } // Enum
```



## DSL for Smart Contracts

1. Contract Modeling Language (CML). Its purpose is to bridge legal language and smart contract language. It generates Solidity code. https://ieeexplore.ieee.org/abstract/document/9089272 and https://eprints.cs.univie.ac.at/6341/1/PID6382125.pdf.



