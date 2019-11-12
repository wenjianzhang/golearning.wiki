## channel 的关闭
* 向关闭的 channel 发送数据，会导致 painc
* v,<-ok; ok 为 bool 值，true 表示正常接收，false 表示通道关闭
* 所有的 channel 接收者都会在 channel 关闭时，立刻从阻塞等待中返回且上述 ok 值为 false。这个广播机制常被利用，进行上多个订阅者同时发送信号。如：退出