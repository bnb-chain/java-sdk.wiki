## Release 

<https://github.com/binance-chain/java-sdk/tree/bsc_support>

## Create and Post Transaction

### Create Validator

Broadcast a `create validator` transaction in sync manner

```java
List<TransactionMetadata> transactionMetadatas = nodeClient.createSideChainValidator(createSideChainValidator, wallet, options, true);

```