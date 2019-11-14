# 区块链Golang实战

## 目录

1. [Basic Prototype](https://jeiwan.cc/posts/building-blockchain-in-go-part-1/) 
[WIKI](https://github.com/xuelang-algo/blockchain_go/wiki/step1_basic)
2. [Proof-of-Work](https://jeiwan.cc/posts/building-blockchain-in-go-part-2/)
[WIKI](https://github.com/xuelang-algo/blockchain_go/wiki/step2_proof_of_work)
3. [Persistence and CLI](https://jeiwan.cc/posts/building-blockchain-in-go-part-3/)
[WIKI](https://github.com/xuelang-algo/blockchain_go/wiki/step3_persistence)
4. [Transactions 1](https://jeiwan.cc/posts/building-blockchain-in-go-part-4/)
[WIKI](https://github.com/xuelang-algo/blockchain_go/wiki/step4_transactions)
5. [Addresses](https://jeiwan.cc/posts/building-blockchain-in-go-part-5/)
[WIKI](https://github.com/xuelang-algo/blockchain_go/wiki/step5_addresses)
6. [Transactions 2](https://jeiwan.cc/posts/building-blockchain-in-go-part-6/)
[WIKI](https://github.com/xuelang-algo/blockchain_go/wiki/step6_transactions)

7. [Network](https://jeiwan.cc/posts/building-blockchain-in-go-part-7/)
[WIKI](https://github.com/xuelang-algo/blockchain_go/wiki/step7_network)



## 相关Proto定义

### block

```proto
message Block {
  int64 timestamp = 1;
  repeated Transaction transactions = 2;
  bytes prev_block_hash = 3;
  bytes hash = 4;
  int32 nonce = 5;
  int32 height = 6;
}
```

### transaction

```proto
message Transaction  {
  bytes ID = 1;
  repeated TXInput vin = 2;
  repeated TXOutput vout = 3;
}
```
## txinput

```proto
message TXInput {
  bytes txid = 1;
  int32 vout = 2;
  bytes signature = 3;
  bytes pub_key = 4;
}
```

## txoutput

```proto
message TXOutput {
  int32 value = 1;
  bytes pub_key_hash = 2;
}
```