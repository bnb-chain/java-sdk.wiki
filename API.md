# BNB Beacon Chain Java SDK Usage Example

  * [Create & Post Transaction](#create---post-transaction)
    + [1. Broadcast Trade](#1-broadcast-trade)
    + [2. Broadcast Vote](#2-broadcast-vote)
  * [Synchronize Query API](#synchronize-query-api)
    + [1. Query Account](#1-query-account)
    + [2. Query Account Sequence](#2-query-account-sequence)
    + [3. Query Order Book](#3-query-order-book)
  * [Asynchronize Query API](#asynchronize-query-api)
    + [1. Query Account](#1-query-account-1)
    + [2. Query Account Sequence](#2-query-account-sequence-1)
    + [3. Query Order Book](#3-query-order-book-1)
## Create & Post Transaction
* Create Wallet From Mnemonic Code
Example: 
```java
List<String> mnemonicCodeWords = Crypto.generateMnemonicCode();
wallet = Wallet.createWalletFromMnemonicCode(mnemonicCodeWords, BinanceDexEnvironment.TEST_NET);
```

* Create Rest Server 
Example: 
``` java
BinanceDexApiRestClient client = BinanceDexApiClientFactory.newInstance().newRestClient(BinanceDexEnvironment.TEST_NET.getBaseUrl());
```

### 1. Broadcast Trade 

*  Create Order 
```java
NewOrder no = new NewOrder();
no.setTimeInForce(TimeInForce.GTE);
no.setOrderType(OrderType.LIMIT);
no.setSide(OrderSide.BUY);
no.setPrice("10.7");
no.setQuantity("100.0");
no.setSymbol(symbol);
```
* Send Order 
```java
 TransactionOption options = TransactionOption.DEFAULT_INSTANCE;
        List<TransactionMetadata> resp = client.newOrder(no, wallet, options, true);
```
### 2. Broadcast Vote 
*  Create Vote
```java
Vote vote = new Vote();
vote.setOption(1);
vote.setProposalId(347L);
```
* Send Vote 
```java
List<TransactionMetadata> resp = client.vote(vote,wallet,options,true);
```
## Synchronize Query API

*  Create Synchronize Rest Server 
``` java
BinanceDexApiRestClient client = BinanceDexApiClientFactory.newInstance().newRestClient(BinanceDexEnvironment.TEST_NET.getBaseUrl());
```
### 1. Query Account

* Query Account
```java
Account account = client.getAccount("tbnb16hywxpvvkaz6cecjz89mf2w0da3vfeg6z6yky2");
```
### 2. Query Account Sequence

* Query Account Sequence
```java
AccountSequence accountSequence =
client.getAccountSequence("tbnb16hywxpvvkaz6cecjz89mf2w0da3vfeg6z6yky2")
```
### 3. Query Order Book
```java
OrderBook orderBook = client.getOrderBook("ADA.B-B63_BNB", 5);
```
## Asynchronize Query API
*  Create Asynchronize Rest Server 
``` java
BinanceDexApiAsyncRestClient client =
BinanceDexApiClientFactory.newInstance().newAsyncRestClient(BinanceDexEnvironment.TEST_NET.getBaseUrl());
```
### 1. Query Account

* Query Account
```java
client.getAccount("tbnb16hywxpvvkaz6cecjz89mf2w0da3vfeg6z6yky2",response -> System.out.println(response));
```
### 2. Query Account Sequence

* Query Account Sequence
```java
client.getAccountSequence("tbnb16hywxpvvkaz6cecjz89mf2w0da3vfeg6z6yky2",response -> System.out.println(response));
```
### 3. Query Order Book

* Query Order Book

```java
client.getOrderBook("ADA.B-B63_BNB", 5, response -> System.out.println(response));
```