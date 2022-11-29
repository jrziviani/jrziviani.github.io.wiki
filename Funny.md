# Latencies

|**Event**                           |**Nanoseconds**|**Microseconds**|**Milliseconds**|**Comparison**|
|------------------------------------|---------------|---------|-----|-----------------------------|
| L1 cache reference                 |           0.5 |       - |   - | -                           |
| Branch mispredict                  |           5.0 |       - |   - | -                           |
| L2 cache reference                 |           7.0 |       - |   - | 14x L1 cache                |
| Mutex lock/unlock                  |          25.0 |       - |   - | -                           |
| Main memory reference              |         100.0 |       - |   - | 20x L2 cache, 200x L1 cache |
| Compress 1K bytes with Zippy       |       3,000.0 |       3 |   - | -                           |
| Send 1K bytes over 1 Gbps network  |      10,000.0 |      10 |   - | -                           |
| Read 4K randomly from SSD          |     150,000.0 |     150 |   - | ~1GB/sec SSD                |
| Read 1 MB sequentially from memory |     250,000.0 |     250 |   - | -                           |
| Round trip within same datacenter  |     500,000.0 |     500 |   - | -                           |
| Read 1 MB sequentially from SSD    |   1,000,000.0 |   1,000 |   1 | ~1GB/sec SSD, 4X memory     |
| Disk seek                          |  10,000,000.0 |  10,000 |  10 | 20x datacenter roundtrip    |
| Read 1 MB sequentially from disk   |  20,000,000.0 |  20,000 |  20 | 80x memory, 20X SSD         |
| Send packet CA → Netherlands → CA  | 150,000,000.0 | 150,000 | 150 | -                           |

# Unit Reference
* 1ns = 10^-9^ seconds
* 1µs = 10^-6^ seconds = 1,000ns
* 1ms = 10^-3^ seconds = 1,000µs = 1,000,000ns

# Visual Chart
![chart](https://camo.githubusercontent.com/76ced2beb27b9053184da0cd7bf2d671f901d1521fcb35cb00d55631d22d5b85/687474703a2f2f692e696d6775722e636f6d2f6b307431652e706e67)

Scale of Computing Latencies
![scale](https://camo.githubusercontent.com/52dc629ae887d26224b4ab7bdbd320b7601e3265006155f7feea7a906a84b09d/687474703a2f2f692e696d6775722e636f6d2f384c49775634432e6a7067)

# Original
* https://gist.github.com/GLMeece/b00c9c97a06a957af7426b1be5bc8be6
