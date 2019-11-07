## 开发环境构建

### GOPATH
1. 在1.8版本前必须设置这个环境变量
2. 1.8以及更高版本如果没有设置，则使用默认值
在Mac上GOPATH可以通过修改 ～/.bash_profile来设置


## 程序基本结构
package main //包，表明代码所在的模块（包）和java以及dotnet 命名空间是相似的

import "fmt" //依赖关系引用 和java以及dotnet的using、import相似

//方法函数
func main(){
  fmt.Println("Hello World!")
}
