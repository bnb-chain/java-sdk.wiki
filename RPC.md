- [Setup](#setup)
- [Query Info](#query-info)
  * [Get Account Info](#get-account-info)
  * [Get Node Info](#get-node-info)
  * [Query Transactions by Block](#query-transactions-by-block)
- [Post Transaction](#post-transaction)
  * [Broadcast Transactions in commit manner](#broadcast-transactions-in-commit-manner)
  * [Broadcast Transactions in sync manner](#broadcast-transactions-in-sync-manner)

## Setup

* Create Default Node RPC Client
```java
binanceDexNodeApi = BinanceDexApiClientFactory.newInstance().newNodeRpcClient();
```

* Create Customized Node RPC Client
```java
binanceDexNodeApi = BinanceDexApiClientFactory.newInstance().newNodeRpcClient(baseUrl, hrp);
```
## Query Info
### Get Account Info
This function will query `/abci_query` rpc endpoint with input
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
## Post Transaction

### Broadcast Transactions in commit manner

This function will post transactions to `/broadcast_tx_commit` rpc endpoint. It will be broadcasted and returns with the response from CheckTx and DeliverTx. 

1. Transfer in a synchronized manner
```java
//prepare transaction
String symbol = "BNB";
Transfer transfer = new Transfer();
transfer.setCoin(symbol);
transfer.setFromAddress(wallet.getAddress());
transfer.setToAddress("tbnb16hywxpvvkaz6cecjz89mf2w0da3vfeg6z6yky2");
transfer.setAmount("1.1");
TransactionOption options = new TransactionOption("test1gg", 1, null);
//post transaction
List<TransactionMetadata> resp = binanceDexNodeApi.transfer(transfer, wallet, options, true);
```
2. Multi-send  in a synchronized manner
```java
//prepare transaction

List<Output> outputs = new ArrayList<>();

List<OutputToken> outputTokens1 = new ArrayList<OutputToken>();
outputTokens1.add(new OutputToken("BNB", "0.1"));
outputTokens1.add(new OutputToken("XRP.B-585", "0.1"));
Output o1 = new Output("tbnb1mrslq6lhglm3jp7pxzlk8u4549pmtp9sgvn2rc", outputTokens1);

List<OutputToken> outputTokens2 = new ArrayList<OutputToken>();
outputTokens2.add(new OutputToken("BNB", "0.1"));
Output o2 = new Output("tbnb1sadf5e0gdpg757zefd6yru086cknjyttudg532", outputTokens2);

outputs.add(o1);
outputs.add(o2);

MultiTransfer multiTransfer = new MultiTransfer(wallet.getAddress(), outputs);
TransactionOption options = new TransactionOption("test", 1, null);

//post transaction
List<TransactionMetadata> resp = binanceDexNodeApi.multiTransfer(multiTransfer, wallet, options, true);

```

### Broadcast Transactions in sync manner
This function will post transactions to `/broadcast_tx_sync` rpc endpoint. It will be broadcasted and returns with the response from CheckTx. 
1. Transfer in a synchronized manner
```java
//prepare transaction
String symbol = "BNB";
Transfer transfer = new Transfer();
transfer.setCoin(symbol);
transfer.setFromAddress(wallet.getAddress());
transfer.setToAddress("tbnb16hywxpvvkaz6cecjz89mf2w0da3vfeg6z6yky2");
transfer.setAmount("1.1");
TransactionOption options = new TransactionOption("test1gg", 1, null);
//post transaction
List<TransactionMetadata> resp = binanceDexNodeApi.transfer(transfer, wallet, options, false);
```
2. Multi-send  in a synchronized manner
```java
//prepare transaction

List<Output> outputs = new ArrayList<>();

List<OutputToken> outputTokens1 = new ArrayList<OutputToken>();
outputTokens1.add(new OutputToken("BNB", "0.1"));
outputTokens1.add(new OutputToken("XRP.B-585", "0.1"));
Output o1 = new Output("tbnb1mrslq6lhglm3jp7pxzlk8u4549pmtp9sgvn2rc", outputTokens1);

List<OutputToken> outputTokens2 = new ArrayList<OutputToken>();
outputTokens2.add(new OutputToken("BNB", "0.1"));
Output o2 = new Output("tbnb1sadf5e0gdpg757zefd6yru086cknjyttudg532", outputTokens2);

outputs.add(o1);
outputs.add(o2);

MultiTransfer multiTransfer = new MultiTransfer(wallet.getAddress(), outputs);
TransactionOption options = new TransactionOption("test", 1, null);

//post transaction
List<TransactionMetadata> resp = binanceDexNodeApi.multiTransfer(multiTransfer, wallet, options, false);

```