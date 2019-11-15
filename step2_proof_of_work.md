# 工作量证明

## 背景

上面的简易版区块链实现了区块，链状结构的写入。
虽然容易理解，但有个问题，即写入区块的成本很低，任何人都可以向其中写入任意信息。

区块的宗旨，希望既能保证所有人都可以写入信息，又希望所有写入的信息都是真实有效的。

所以，这里提出一个"工作证明（proof of work）"的概念，希望写入时需要付出一些工作量，

## SHA-256算法

SHA265是一个加密算法，是一种hash算法，是SHA-2下细分出的一种算法
SHA-2，名称来自于安全散列算法2（英语：Secure Hash Algorithm 2）的缩写，一种密码散列函数算法标准，由美国国家安全局研发，属于SHA算法之一，是SHA-1的后继者。

SHA-2下又可再分为六个不同的算法标准

包括了：SHA-224、SHA-256、SHA-384、SHA-512、SHA-512/224、SHA-512/256。

这些变体除了生成摘要的长度 、循环运行的次数等一些微小差异外，算法的基本结构是一致的。

SHA256算法能够将任意长度，任意字符组成的字符串，映射到固定（256bit）长度的一个byte字节组上。
具体算法细节不做赘述。

![IMG](https://github.com/xuelang-algo/blockchain_go/wiki/hashing-example.png)


## Hash算法特性

SHA-256本质也是一个hash算法，但sha频繁使用在加密、安全领域，核心原因在于其存在极大无序性。
即：

> 1、对完全相同的key，hash的结果一定相同
>
> 2、对不相同的key，hash的结果大概率不同，概率取决于hash函数的**碰撞率**
>> 碰撞率，则是hash函数是否有效的重要指标，碰撞率越低，hash函数的质量越高。
> > 
> 3、对于差别很小的key，hash的结果会有很大差异
>> 例如下面的案例

> > this is test data,	6b5a04fdbb8b98db76db1ffdec6936f8d7c46a6d
> >
> > this is test data。	333e9667643afd2f5784cefd42a65cb3aa7c773d

## Hashcash

hashcash是一种基于hash算法的工作证明的算法，其思想是，对于任意一组字符串data，通过添加一个counter，让data+counter组合后的字符串，hash后的结果（二进制），前N位都是0。

![IMG](https://github.com/xuelang-algo/blockchain_go/wiki/hashcash-example.png)

如上图，"I like donuts" 的hash值并不符合要求，可以找到一个counter=ca07ca，
使得"I like donutsca07ca"的hash值，前24位都为0

这里N=24，但是，随着N的增大，得到这样的counter的难度也随之增大。

其原理就是使用了hash算法的第三个特性，差别及时很小，结果差距也会很大。

## 算法流程

因为hash算法的无序性，计算这个counter的方式几乎只能通过穷举法，所以我们可以从1开始枚举，直到找到这个合适的key未知重复尝试。

## 实现

对block进行修改，添加nonce

```proto
message Block {
  int64 timestamp = 1;
  bytes data = 2;
  bytes prev_block_hash = 3;
  bytes hash = 4;

//  step2 proofofwork添加
  bytes nonce = 5;

}
```

```go
type Block struct {
	Timestamp     int64  `protobuf:"varint,1,opt,name=timestamp" json:"timestamp,omitempty"`
	Data          []byte `protobuf:"bytes,2,opt,name=data,proto3" json:"data,omitempty"`
	PrevBlockHash []byte `protobuf:"bytes,3,opt,name=prev_block_hash,json=prevBlockHash,proto3" json:"prev_block_hash,omitempty"`
	Hash          []byte `protobuf:"bytes,4,opt,name=hash,proto3" json:"hash,omitempty"`
	//  step2 proofofwork添加
	Nonce []byte `protobuf:"bytes,5,opt,name=nonce,proto3" json:"nonce,omitempty"`
}
```

在定义签名指纹前的原文，将targetBit和nonce加入进去：

```go
func (pow *ProofOfWork) prepareData(nonce []byte) []byte {
	data := bytes.Join(
		[][]byte{
			pow.block.PrevBlockHash,
			pow.block.Data,
			utils.IntToHex(pow.block.Timestamp),
			utils.IntToHex(int64(targetBits)),
			nonce,
		},
		[]byte{},
	)
	return data
}
```

生成nonce的算法，通过枚举得到：

```go
func (pow *ProofOfWork) Run() ([]byte, []byte) {
	var done *big.Int
	var hash [32]byte
	done = nil
	nonce := big.NewInt(0)
	fmt.Printf("Mining the block containing \"%s\"\n", pow.block.Data)

	for done == nil {
		for i := 0; i < threads; i++ {
			testNonce := new(big.Int)
			testNonce.Add(nonce, testNonce)
			var hashInt big.Int
			data := pow.prepareData(testNonce.Bytes())
			hash = sha256.Sum256(data)
			hashInt.SetBytes(hash[:])

			if hashInt.Cmp(pow.target) == -1 {
				done = testNonce
			}
			//time.Sleep(1*time.Second)
			nonce.Add(nonce, intOne)
		}
	}
	data := pow.prepareData(done.Bytes())
	hash = sha256.Sum256(data)
	nonce = done
	fmt.Print("\n\n")
	return nonce.Bytes(), hash[:]
}
```

真正的生成，使用goroutine做了加速，详见具体函数。

```bash
=== RUN   TestProofOfWork_Run
47656e6573697320426c6f636b000000005dce464b0000000000000018
47656e6573697320426c6f636b000000005dce464b00000000000000183039
47656e6573697320426c6f636b000000005dce464b00000000000000180000000000003039
2019/11/15 14:31:39 starting mining
Mining the block containing "Genesis Block"


2019/11/15 14:31:40 finished
47656e6573697320426c6f636b000000005dce464b00000000000000181dd797
00000046285233b6ce56861e1564ab3168eb2330d4987aa71ebb3ecddbe0f019
```