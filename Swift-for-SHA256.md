像SHA256之类的算法在 ***CommonCrypto*** 框架里面都有API，但是我们今天就来学习加密算法，自己实现SHA256！

## 理论支持

首先要了解SHA256算法在数学上的实现，也就是用手算咋个算。

![shaa](http://oqedp1ccg.bkt.clouddn.com/shaa.png)

SHA-2，名称来自于安全散列算法2（英语：Secure Hash Algorithm 2）的缩写，一种密码散列函数算法标准，由美国国家安全局研发，由美国国家标准与技术研究院（NIST）在2001年发布。属于SHA算法之一，是SHA-1的后继者。其下又可再分为六个不同的算法标准，包括了：SHA-224、SHA-256、SHA-384、SHA-512、SHA-512/224、SHA-512/256。

NIST发布了三个额外的SHA变体，这三个函数都将消息对应到更长的消息摘要。以它们的摘要长度（以比特计算）加在原名后面来命名：SHA-256，SHA-384和SHA-512。

SHA-256和SHA-512是很新的散列函数，前者以定义一个word为32位，后者则定义一个word为64位。它们分别使用了不同的偏移量，或用不同的常量，然而，实际上二者结构是相同的，只在循环运行的次数上有所差异。

SHA256计算出来的摘要为256字节。

![sha256](http://oqedp1ccg.bkt.clouddn.com/800px-SHA-2.png)

SHA-2的第t个加密循环。图中的深蓝色方块是事先定义好的非线性函数。ABCDEFGH一开始分别是八个初始值，Kt是第t个密钥，Wt是本区块产生第t个word。原消息被切成固定长度的区块，对每一个区块，产生n个word（n视算法而定），透过重复运作循环n次对ABCDEFGH这八个工作区块循环加密。最后一次循环所产生的八段字符串合起来即是此区块对应到的散列字符串。若原消息包含数个区块，则最后还要将这些区块产生的散列字符串加以混合才能产生最后的散列字符串。

## 算法实现

理论的东西确实看着十分复杂，知道为什么，但就是不知道怎么用，实际写的时候是按工程的思想做的，不知道为什么，但是就是好用。

那么我们就用Swift实现吧！

### 逻辑函数和计算常量

SHA算法这类散列算法的计算过程都需要用到逻辑函数和计算常量。但由于具体算法的不同所使用的具体的函数和常数略有差别。

在SHA2的一系列算法中都采用了6个逻辑函数，每个函数均基于32位字运算，这些输入的32位字我们记为x、y、z，同样的这些函数的计算结果也是一个32位字。这些逻辑函数表示如下：

```
CH( x, y, z) = (x AND y) XOR ( (NOT x) AND z)

MAJ( x, y, z) = (x AND y) XOR (x AND z) XOR (y AND z)

BSIG0(x) = ROTR^2(x) XOR ROTR^13(x) XOR ROTR^22(x)

BSIG1(x) = ROTR^6(x) XOR ROTR^11(x) XOR ROTR^25(x)

SSIG0(x) = ROTR^7(x) XOR ROTR^18(x) XOR SHR^3(x)

SSIG1(x) = ROTR^17(x) XOR ROTR^19(x) XOR SHR^10(x)
```

我们使用扩展把计算方法绑定在UInt32上：
```
extension UInt32 {
    func shiftRight(byBits bits: Int) -> UInt8 {
        return UInt8((self >> (bits & 31)) & UInt32(0x000000ff))
    }
    
    func roundLeftShift(offset: Int) -> UInt32 {
        return (self << offset) | (self >> (32 - offset))
    }
    
    func roundRightShift(offset: Int) -> UInt32 {
        return (self >> offset) | (self << (32 - offset))
    }
    
    var s0 : UInt32 {
        return self.roundRightShift(offset: 2) ^ self.roundRightShift(offset: 13) ^ self.roundRightShift(offset: 22)
    }
    
    var s1 : UInt32 {
        return self.roundRightShift(offset: 6) ^ self.roundRightShift(offset: 11) ^ self.roundRightShift(offset: 25)
    }
    
    var g0 : UInt32 {
        return self.roundRightShift(offset: 7) ^ self.roundRightShift(offset: 18) ^ (self >> 3)
    }
    
    var g1 : UInt32 {
        return self.roundRightShift(offset: 17) ^ self.roundRightShift(offset: 19) ^ (self >> 10)
    }
    
    static func ch(x: uint32, y: UInt32, z: UInt32) -> UInt32 {
        return (x & y) ^ ((~x) & z)
    }
    
    static func ma(x: uint32, y: UInt32, z: UInt32) -> UInt32 {
        return (x & y) ^ (x & z) ^ (y & z)
    }
}
```

SHA-256采用64个32位的常数序列。通常记为：K0、K1、……、K63，这些常数的取值是前64个质数的立方根的小数部分的前32位。这些数以16进制表示如下：

```
0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5,
0x3956c25b, 0x59f111f1, 0x923f82a4, 0xab1c5ed5,
0xd807aa98, 0x12835b01, 0x243185be, 0x550c7dc3,
0x72be5d74, 0x80deb1fe, 0x9bdc06a7, 0xc19bf174,
0xe49b69c1, 0xefbe4786, 0x0fc19dc6, 0x240ca1cc,
0x2de92c6f, 0x4a7484aa, 0x5cb0a9dc, 0x76f988da,
0x983e5152, 0xa831c66d, 0xb00327c8, 0xbf597fc7,
0xc6e00bf3, 0xd5a79147, 0x06ca6351, 0x14292967,
0x27b70a85, 0x2e1b2138, 0x4d2c6dfc, 0x53380d13,
0x650a7354, 0x766a0abb, 0x81c2c92e, 0x92722c85,
0xa2bfe8a1, 0xa81a664b, 0xc24b8b70, 0xc76c51a3,
0xd192e819, 0xd6990624, 0xf40e3585, 0x106aa070,
0x19a4c116, 0x1e376c08, 0x2748774c, 0x34b0bcb5,
0x391c0cb3, 0x4ed8aa4a, 0x5b9cca4f, 0x682e6ff3,
0x748f82ee, 0x78a5636f, 0x84c87814, 0x8cc70208,
0x90befffa, 0xa4506ceb, 0xbef9a3f7, 0xc67178f2
```

我们用静态常量保存这个常熟序列：

```
class SHA256 {
    static let K = [0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5,
                    0x3956c25b, 0x59f111f1, 0x923f82a4, 0xab1c5ed5,
                    0xd807aa98, 0x12835b01, 0x243185be, 0x550c7dc3,
                    0x72be5d74, 0x80deb1fe, 0x9bdc06a7, 0xc19bf174,
                    0xe49b69c1, 0xefbe4786, 0x0fc19dc6, 0x240ca1cc,
                    0x2de92c6f, 0x4a7484aa, 0x5cb0a9dc, 0x76f988da,
                    0x983e5152, 0xa831c66d, 0xb00327c8, 0xbf597fc7,
                    0xc6e00bf3, 0xd5a79147, 0x06ca6351, 0x14292967,
                    0x27b70a85, 0x2e1b2138, 0x4d2c6dfc, 0x53380d13,
                    0x650a7354, 0x766a0abb, 0x81c2c92e, 0x92722c85,
                    0xa2bfe8a1, 0xa81a664b, 0xc24b8b70, 0xc76c51a3,
                    0xd192e819, 0xd6990624, 0xf40e3585, 0x106aa070,
                    0x19a4c116, 0x1e376c08, 0x2748774c, 0x34b0bcb5,
                    0x391c0cb3, 0x4ed8aa4a, 0x5b9cca4f, 0x682e6ff3,
                    0x748f82ee, 0x78a5636f, 0x84c87814, 0x8cc70208,
                    0x90befffa, 0xa4506ceb, 0xbef9a3f7, 0xc67178f2] as [UInt32]
}
```

### 输入数据长度

需要计算的数据长度必须是512的整数倍。也就是64字节的倍数，不满足64字节和非其整数倍的要做预处理，利用如下方法填充数据长度：

总的来说就是，先添加一个“1”，再后跟多个“0”，然后再追加一个64位的消息长度信息，使得填充完成后的消息长度正好是512位的整数倍。追加的64位的消息长度信息是原始消息的位长，填充完成的消息会被分成512位的消息分组。

首先，在原始信息之后填充一个“1”，例如：如果原始信息是"01010000",完成这一填充之后就是 "010100001"。

接下来，在完成上一步填充后，在其后面需天充一定数量的“0”，数量记为K，则K的取值必须是满足下述表达式的最小非负整数值。

```
( L + 1 + K ) mod 512 = 448
```

最后，在填充完必的消息后，追加64位的原始消息长度，因为消息的长度不会超过264位，所以其长度数据的值不会超过64位。填充完毕后，所有的消息分组都将是一个512位。

首先定义一个用于缓存和计算的结构体：

```
class SHA256 {

	struct Context {
        var buffer: [UInt8] = [UInt8](repeating: 0, count: 64)
        var hash: [UInt32] = [0x6a09e667, 0xbb67ae85,
                              0x3c6ef372, 0xa54ff53a,
                              0x510e527f, 0x9b05688c,
                              0x1f83d9ab, 0x5be0cd19]
        var length = 0
        init() {
            
        }
    }
    
}
```

下面是补充长度的预处理方法：

```
/// 对原始数组进行填充
///
/// - Parameters:
///   - data: 原始数组
///   - ctx: 缓存上下文
private func padding(data: inout [UInt8], ctx: Context) {
    // 原始报文长度，这里单位是bit
    let originDataCount = data.count * 8
    
    // 原始数据后面补1，1000_0000
    data.append(0x80)
    
    // 对512求模，这里buffer是已Bytes为单位（8位），所以是对64求模(512 / 8)
    let modBytesCount = data.count % ctx.buffer.count
    
    // 计算最后64字节剩余的字节数
    let zeroBytesCount = ctx.buffer.count - modBytesCount
    
    // 补零
    let zeroData = [UInt8](repeating: 0x00, count: zeroBytesCount)
    data += zeroData
    
    // 最后8字节为原始报文长度，使用64位大端存储
    let int64Bytes = data.withUnsafeMutableBufferPointer({ $0.baseAddress!.withMemoryRebound(to: UInt64.self, capacity: 1, { $0 }) })
    int64Bytes.advanced(by: data.count / 8 - 1).pointee = UInt64(originDataCount).bigEndian
    
    var str = ""
    data.enumerated().forEach({ str += String.init(format: "%02x%@", $0.element, $0.offset % 4 == 3 ? " ":"") })
    print(str)
    
    print("Buffer length: \(ctx.buffer.count) bytes")
    print("Origin length: \(originDataCount / 8) bytes, mod: \(modBytesCount) bytes, zero: \(zeroBytesCount), final: \(data.count) bytes")
}
```

### 哈希操作，核心计算

实现上面图二的哈希运算(Context 的 hash 就是每次计算64字节得到的哈希值，buffer下次哈希的初始值)：

```
/// 哈希操作, 核心运算，处理512位hash操作
///
/// - Parameter ctx: 缓存上下文
private func _hash(ctx: inout Context) {
    var a: UInt32!
    var b: UInt32!
    var c: UInt32!
    var d: UInt32!
    var e: UInt32!
    var f: UInt32!
    var g: UInt32!
    var h: UInt32!
    var t = [UInt32](repeating: 0, count: 2)
    var W = [UInt32](repeating: 0, count: 64)
    
    let buffer = UnsafeBufferPointer<UInt8>(start: ctx.buffer, count: ctx.buffer.count)
    
    a = ctx.hash[0]
    b = ctx.hash[1]
    c = ctx.hash[2]
    d = ctx.hash[3]
    e = ctx.hash[4]
    f = ctx.hash[5]
    g = ctx.hash[6]
    h = ctx.hash[7]
    
    for i in 0..<64 {
        if i < 16 {
            W[i] = _word(c: buffer, index: i.shiftLeft(byBits: 2))
        }   else    {
            W[i] = W[i - 2].g1 +++ W[i - 7] +++ W[i - 15].g0 +++ W[i - 16]
        }
        
        t[0] = h +++ e.s1 +++ UInt32.ch(x: e, y: f, z: g) +++ SHA256.K[i] +++ W[i]
        t[1] = a.s0 +++ UInt32.ma(x: a, y: b, z: c)
        
        h = g
        g = f
        f = e
        e = d +++ t[0]
        d = c
        c = b
        b = a
        a = t[0] +++ t[1]
    }
    
    ctx.hash[0] = ctx.hash[0] +++ a
    ctx.hash[1] = ctx.hash[1] +++ b
    ctx.hash[2] = ctx.hash[2] +++ c
    ctx.hash[3] = ctx.hash[3] +++ d
    ctx.hash[4] = ctx.hash[4] +++ e
    ctx.hash[5] = ctx.hash[5] +++ f
    ctx.hash[6] = ctx.hash[6] +++ g
    ctx.hash[7] = ctx.hash[7] +++ h
}
```

这里有一个方法 `_word(c: UnsafeBufferPointer<UInt8>, index: Int) -> UInt32` 是为了从char数组取两个字节组成int：

```
/// 8位整形数组取出制定位置32位整形值
///
/// - Parameters:
///   - c: 8位整形数组
///   - index: 位置
/// - Returns: 32位整形
private func _word(c: UnsafeBufferPointer<UInt8>, index: Int) -> UInt32 {
    let bigEndian = c.baseAddress!.advanced(by: index).withMemoryRebound(to: UInt32.self, capacity: 1, { $0 })
    return bigEndian.pointee.bigEndian
}
```

`+++`并不是特殊的运算，而是一般的加法，而Swift的UInt32加法是有问题的，因为会存在溢出，所以要使用`addingReportingOverflow`方法，溢出的高位会丢弃否则影响计算结果，这里使用操作符重载来实现自定义计算方法：

```
extension UInt32 {

static func +++(lhs: UInt32, rhs: UInt32) -> UInt32 {
    return lhs.addingReportingOverflow(rhs).partialValue
}

}
```

### SHA256

上面是子运算，整个SHA256运算如下：

```
/// 对数据进行 SHA256 计算
///
/// - Parameters:
///   - ctx: 缓存上下文，主要用于存储512位的buffer
///   - data: 原始数据
func sha256_hash(ctx: inout Context, data: Data) {
    // 转化成字节数组
    var bytes = [UInt8](data)
    
    // 预处理数据，获得n组512位的数据
    padding(data: &bytes, ctx: ctx)
    
    // 每512位计算一次hash
    for i in 0..<bytes.count {
        ctx.buffer[ctx.length] = bytes[i]
        ctx.length += 1
        if ctx.length == ctx.buffer.count {
            _hash(ctx: &ctx)
            ctx.length = 0
        }
    }
}
```

计算完，最后的Context里面的hash数组就是最后的摘要值。

但是计算出来的数据是UInt8类型(整形转字节)，所有要做转换处理：

```
/// 获取8字节Hash数据
///
/// - Parameters:
///   - ctx: 缓存上下文
///   - hash: 8位hash值数组
func sha256_done(ctx: inout Context, hash: inout [UInt8]) {
    let int64Bytes = hash.withUnsafeMutableBufferPointer({ $0.baseAddress!.withMemoryRebound(to: UInt32.self, capacity: 1, { $0 }) })
    for i in 0..<(hash.count / 4) {
        int64Bytes.advanced(by: i).pointee = ctx.hash[i].bigEndian
    }
}
```

至此我们的算法就完成了！

## 测试结果

我们通过如下代码执行后可得出我们算法的时间比框架提供的加速算法慢多少：

```
let buffer = [
// 原始报文
"abc", 
// abc对应sha256摘要
"ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad", 
// 原始报文
"jdfklajfklajfk;dajfklajdjafk;djasklfjdklafjdklsa;jfkd;lsajfkdjfkasfjdkdsa;fjkls;fjkd;ajfdsjaf;kdfjskd;lhfskjcncszm,vhauiwhwstyuwreuieowr[wpqr8493754989031284390284", 
// 对应sha256摘要
"77c32ec5 d5db9032 d8d7bc67 5e8bc76f dc55aaf7 3ad900d1 720b4e84 1db749d5"
]

var j = 0
    
while j < buffer.count / 2 {
    var start, end : UInt64!
    var ctx = SHA256.Context()
    var hv = [UInt8](repeating: 0, count: 32)
    let sha = SHA256()
    start = mach_absolute_time()
    sha.sha256_hash(ctx: &ctx, data: buffer[j].data(using: .utf8)!)
    sha.sha256_done(ctx: &ctx, hash: &hv)
    end = mach_absolute_time()
    print("input = \(buffer[j])\ndigest:\n\(buffer[j + 1])\nresult: ")
    var result = ""
    for i in 0 ..< 32 {
        result += String(format: "%02x%@", hv[i], (i % 4) == 3 ? " ":"")
    }
    print(result)
    
    print("CPU using time: \(Double(end - start) / Double(NSEC_PER_SEC)) \n")
    
    var data = [UInt8](buffer[j].data(using: .utf8)!)
    hv = [UInt8](repeating: 0, count: 32)
    
    start = mach_absolute_time()
    CC_SHA256(&data, CC_LONG(data.count), &hv)
    end = mach_absolute_time()
    result = ""
    for i in 0 ..< 32 {
        result += String(format: "%02x%@", hv[i], (i % 4) == 3 ? " ":"")
    }
    print(result)
    
    print("CPU using time: \(Double(end - start) / Double(NSEC_PER_SEC)) \n")
    j += 2
}
```

控制台输出结果：

```
// Swift实现算法
ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad 
CPU using time: 0.004837031 s

// 框架提供算法
ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad 
CPU using time: 0.000074502 s
```

可见我们的算法比系统提供的算法多64倍的时间，因为苹果使用了加速硬件和C算法，没有ARC内存管理的介入，所以速度非常快。
这个例子是为了理解加密算法的实现，在面对CUDA和Metal等加速计算时，就得自行实现加密算法，因为系统的加密算法API是CPU实现的，并行计算需要再GPU等设备上独立实现算法。
