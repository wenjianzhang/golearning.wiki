## 避免内存分配和复制
* 复杂对象尽量传递引用
  * 数组的传递
  * 结构体传递

示例代码 https://github.com/wenjianzhang/golearning/tree/master/src/ch47/gc_friendly/pass_ref

benchmark结果
```shell
$ go test -bench=.
goos: darwin
goarch: amd64
pkg: github.com/wenjianzhang/golearning/src/ch47/gc_friendly/pass_ref
BenchmarkPassingArrayWithValue-4             100          10770557 ns/op
BenchmarkPassingArrayWithRef-4          2000000000               0.53 ns/op
PASS
ok      github.com/wenjianzhang/golearning/src/ch47/gc_friendly/pass_ref        2.663s
```

两个比较相差了很多的一个数量级

## 打开 GC 日志

只要在程序执行之前加上环境变量 **GODEBUG=gctrace=1** ，

如：

GODEBUG=gctrace=1 go test -bench=.

GODEBUG=gctrace=1 go run main.go

日志详细信息参考：https://godoc.org/runtime

```shell
gc 1 @0.012s 2%: 0.025+0.50+0.025 ms clock, 0.10+0.73/0.44/0+0.10 ms cpu, 4->4->0 MB, 5 MB goal, 4 P
gc 2 @0.026s 2%: 0.046+0.59+0.025 ms clock, 0.18+0.53/0.51/0.073+0.10 ms cpu, 4->4->0 MB, 5 MB goal, 4 P
gc 3 @0.042s 1%: 0.036+0.31+0.006 ms clock, 0.14+0.16/0.20/0.56+0.024 ms cpu, 4->4->0 MB, 5 MB goal, 4 P
gc 4 @0.063s 1%: 0.023+0.78+0.003 ms clock, 0.092+0.060/0.69/0.66+0.013 ms cpu, 4->4->0 MB, 5 MB goal, 4 P

```

```
it is:
	gc # @#s #%: #+#+# ms clock, #+#/#/#+# ms cpu, #->#-># MB, # MB goal, # P
where the fields are as follows:
	gc #        the GC number, incremented at each GC
	@#s         time in seconds since program start
	#%          percentage of time spent in GC since program start
	#+...+#     wall-clock/CPU times for the phases of the GC
	#->#-># MB  heap size at GC start, at GC end, and live heap
	# MB goal   goal heap size
	# P         number of processors used
```
有了以上工具我们也可以通过gctrace来简单的分析一下两个方法的差别；
```shell
GODEBUG=gctrace=1 go test -bench=BenchmarkPassingArrayWithValue
```
输出结果
```shell
...
gc 106 @1.391s 0%: 0.004+11+0.003 ms clock, 0.016+0/0.025/11+0.014 ms cpu, 152->152->76 MB, 153 MB goal, 4 P
gc 107 @1.405s 0%: 0.004+11+0.004 ms clock, 0.019+0/0.035/10+0.017 ms cpu, 152->152->76 MB, 153 MB goal, 4 P
gc 108 @1.420s 0%: 0.005+11+0.004 ms clock, 0.021+0/0.050/11+0.017 ms cpu, 152->152->0 MB, 153 MB goal, 4 P
     100          13241949 ns/op
PASS
ok      github.com/wenjianzhang/golearning/src/ch47/gc_friendly/pass_ref        2.254s
```
可以看出程序运行了100次，GC了108次

### 引用传递的GC次数实验

```shell
 GODEBUG=gctrace=1 go test -bench=BenchmarkPassingArrayWithRef  
```
结果输出
```shell
...
gc 13 @0.096s 0%: 0.001+0.10+0.002 ms clock, 0.006+0/0.082/0+0.008 ms cpu, 76->76->0 MB, 77 MB goal, 4 P
gc 14 @0.153s 0%: 0.028+0.064+0.002 ms clock, 0.11+0/0.061/0.071+0.008 ms cpu, 0->0->0 MB, 8 MB goal, 4 P (forced)
gc 15 @0.156s 0%: 0.001+0.078+0.002 ms clock, 0.005+0/0.071/0.074+0.008 ms cpu, 76->76->0 MB, 77 MB goal, 4 P
2000000000               0.53 ns/op
PASS
ok      github.com/wenjianzhang/golearning/src/ch47/gc_friendly/pass_ref        1.759s
```
可以看出程序运行了2000000000次，才GC了15次

## go tool trace

### 普通程序输出trace信息
```go
package main
import (
  "os"
  "runtime/trace"
)

func main() {
  f, err := os.Create("trace.out")
  if err != nil {
    panic(err)
  }
  defer f.Close()

  err = trace.Start(f)
  if err != nil {
    painc(err)
  }
  defer trace.Stop()
}
```

### 测试程序输出 trace 信息
```shell
go test -trace trace.out
```

### 可视化 trace 信息
```shell
go tool trace trace.out
```

ref.out
![ref](https://github.com/wenjianzhang/golearning/blob/master/src/ch47/gc_friendly/pass_ref/ref.png)
val.out
![val](https://github.com/wenjianzhang/golearning/blob/master/src/ch47/gc_friendly/pass_ref/val.png)

两张图的GC差别很大，val的GC密集的很多ref的GC几乎没有多少；

## 避免内存分配和复制
* 初始化至合适的大小
  * 自动扩容是有代价的
* 复用内存

示例代码 https://github.com/wenjianzhang/golearning/tree/master/src/ch47/gc_friendly/auto_growing
```shell
$ go test -bench=.
goos: darwin
goarch: amd64
pkg: github.com/wenjianzhang/golearning/src/ch47/gc_friendly/auto_growing
BenchmarkAutoGrow-4                 3000            430197 ns/op
BenchmarkProperInit-4              10000            112230 ns/op
BenchmarkOverSizeInit-4             3000            448183 ns/op
PASS
ok      github.com/wenjianzhang/golearning/src/ch47/gc_friendly/auto_growing    5.434s
```
可以看出 初始化合适的大小，性能是高出很多的；