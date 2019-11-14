# 基础概念

## 区块链

顾名思义，就是由一些区块构成的链状数据结构，我们可以使用如下proto定义我们的简易区块

### 区块

```proto
message Block {
  int64 timestamp = 1;
  bytes data = 2;
  bytes prev_block_hash = 3;
  bytes hash = 4;
}
```
其中timestamp是当前区块生成的时间戳，data为保存的数据，一般为string，后面一个是前一个区块的hash，后面是本区块的hash


生成后的文件为：

```go
type Block struct {
	Timestamp     int64  `protobuf:"varint,1,opt,name=timestamp" json:"timestamp,omitempty"`
	Data          []byte `protobuf:"bytes,2,opt,name=data,proto3" json:"data,omitempty"`
	PrevBlockHash []byte `protobuf:"bytes,3,opt,name=prev_block_hash,json=prevBlockHash,proto3" json:"prev_block_hash,omitempty"`
	Hash          []byte `protobuf:"bytes,4,opt,name=hash,proto3" json:"hash,omitempty"`
}
```

区块的hash，一般使用sha-256算法，对timestamp，data，prev_hash进行hash得到。确保hash是当前区块的唯一指纹。
hash算法的详细介绍，见[HASH算法介绍](https://github.com/xuelang-algo/blockchain_go/wiki/step1_hash)

```golang
func (b *Block) SetHash() {
	timestamp := []byte(strconv.FormatInt(b.Timestamp, 10))
	headers := bytes.Join([][]byte{b.PrevBlockHash, b.Data, timestamp}, []byte{})
	hash := sha256.Sum256(headers)

	b.Hash = hash[:]
}
```

生成区块：

```go
func NewBlock(data string, prevBlockHash []byte) *Block {
	block := &Block{time.Now().Unix(), []byte(data), prevBlockHash, []byte{}}
	block.SetHash()
	return block
}
```

### 链

区块链，则是由上述区块构成的链状结构，如下：

```proto
message Blockchain {
  repeated Block blocks = 1;
}
```

生成的代码如下：

```go
type Blockchain struct {
	Blocks []*Block `protobuf:"bytes,1,rep,name=blocks" json:"blocks,omitempty"`
}
```

加入新的区块进入区块链，则有两个情况，第一是空的区块，添加第一块：

```go
func NewGenesisBlock() *Block {
	return NewBlock("Genesis Block", []byte{})
}
```

第二是，向已经有区块的链中添加新的区块：

```go
func (bc *Blockchain) AddBlock(data string) {
	prevBlock := bc.Blocks[len(bc.Blocks)-1]
	newBlock := NewBlock(data, prevBlock.Hash)
	bc.Blocks = append(bc.Blocks, newBlock)
}
```
创建一个区块链，默认会创建第一块，再创建其他的块：

```go
func NewBlockchain() *Blockchain {
	return &Blockchain{[]*Block{NewGenesisBlock()}}
}
```

### 测试

综上，我们已经拥有了一个简单的区块链。可以进行测试一下，看下效果：

```go
bc := NewBlockchain()

bc.AddBlock("Send 1 BTC to Ivan")
bc.AddBlock("Send 2 more BTC to Ivan")

for _, block := range bc.Blocks {
    fmt.Printf("Prev. hash: %x\n", block.PrevBlockHash)
    fmt.Printf("Data: %s\n", block.Data)
    fmt.Printf("Hash: %x\n", block.Hash)
    fmt.Println()
}
```

```bash
Prev. hash: 
Data: Genesis Block
Hash: b103c5cec0dc43a0940a211bda0eeb3beb7b905372d73e38a6918b08ed0a0d24

Prev. hash: b103c5cec0dc43a0940a211bda0eeb3beb7b905372d73e38a6918b08ed0a0d24
Data: Send 1 BTC to Ivan
Hash: 225e6ba78b52864625ea9ae52e22654e1e67c0c774246adf869a685ee437221b

Prev. hash: 225e6ba78b52864625ea9ae52e22654e1e67c0c774246adf869a685ee437221b
Data: Send 2 more BTC to Ivan
Hash: b445ac436790f34c143e97a8f582ade4b736540f50f8d68d87b5769f102fc77a
```

