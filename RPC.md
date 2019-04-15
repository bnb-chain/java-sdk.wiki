# Binance Chain Java SDK RPC Usage Example
- [Binance Chain Java SDK RPC Usage Example](#binance-chain-java-sdk-rpc-usage-example)
  * [Setup](#setup)
  * [Query Info](#query-info)
    + [Get Account Info](#get-account-info)
    + [Get Node Info](#get-node-info)
    + [Query Transactions by Block](#query-transactions-by-block)



## Setup

* Create Node RPC Client
```java
binanceDexNodeApi = BinanceDexApiClientFactory.newInstance().newNodeRpcClient();
```
## Query Info
### Get Account Info
This function will query `/abci_query?path=%22/store/acc/key%22` rpc endpoint with input
```java
String address = "tbnb16hywxpvvkaz6cecjz89mf2w0da3vfeg6z6yky2";
Account account = binanceDexNodeApi.getAccount(address);
```


### Get Node Info

This function will query `/status` rpc endpoint

```java
Infos nodeInfo = binanceDexNodeApi.getNodeInfo();
```
### Query Transactions by Block 
This function will query `/tx_search` rpc endpoint with indexer of `tx.height`

```java
Long height = 7794210L;
List<Transaction> transactions = binanceDexNodeApi.getBlockTransactions(height);
```
