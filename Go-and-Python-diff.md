<!-- vim-markdown-toc GFM -->

* [0 环境变量](#0-环境变量)
    * [1.1 Python](#11-python)
    * [1.2 Golang](#12-golang)
* [1 字符编码](#1-字符编码)
    * [1.1 Python](#11-python-1)
    * [1.2 Golang](#12-golang-1)
* [2 保留字（关键字）](#2-保留字关键字)
    * [2.1 Python](#21-python)
    * [2.2 Golang](#22-golang)
* [3 注释](#3-注释)
    * [3.1 Python](#31-python)
    * [3.2 Golang](#32-golang)
* [4 变量赋值](#4-变量赋值)
    * [4.1 Python](#41-python)
    * [4.2 Golang](#42-golang)
* [5 标准数据类型](#5-标准数据类型)
    * [5.1 Python](#51-python)
    * [5.2 Golang](#52-golang)
        * [5.2.1 map](#521-map)
            * [5.2.1.1 golang map 多层嵌套使用](#5211-golang-map-多层嵌套使用)
* [6 数据类型转换](#6-数据类型转换)
    * [6.1 Python](#61-python)
    * [6.2 Golang](#62-golang)
        * [6.2.1 切片转为字符串，字符串转切片](#621-切片转为字符串字符串转切片)
        * [6.2.2 json](#622-json)
        * [6.2.3 map 类型值是 interface{} 时获取值方法](#623-map-类型值是-interface-时获取值方法)
* [7 条件语句](#7-条件语句)
    * [7.1 Python](#71-python)
    * [7.2 Golang](#72-golang)
* [8 循环语句](#8-循环语句)
    * [8.1 Python](#81-python)
    * [8.2 Golang](#82-golang)
* [9 函数](#9-函数)
    * [9.1 Python](#91-python)
    * [9.2 Golang](#92-golang)
* [10 模块](#10-模块)
    * [10.1 Python](#101-python)
    * [10.2 Golang](#102-golang)
* [11 导入包](#11-导入包)
    * [11.1 Python](#111-python)
    * [11.2 Golang](#112-golang)
* [12 错误和异常](#12-错误和异常)
    * [12.1 Python](#121-python)
    * [12.2 Golang](#122-golang)
* [13 面向对象](#13-面向对象)
    * [13.1 Python](#131-python)
    * [13.2 Golang](#132-golang)
* [14 多线程](#14-多线程)
    * [14.1 Python](#141-python)
    * [14.2 Golang](#142-golang)
* [15 多行文本](#15-多行文本)
    * [15.1 Python](#151-python)
    * [15.2 Golang](#152-golang)
* [16 interface](#16-interface)

<!-- vim-markdown-toc -->

Golang 和 Python 都是目前在各自领域最流行的开发语言之一。

> * Golang 其高效而又友好的语法，赢得了很多后端开发人员的青睐，最适用于高并发网络编程的语言之一。
> * Python 不用说，TIOBE 排行榜的前十常驻居民，现在已经稳定在前五了。在机器学习、AI、数据分析领域成为必学语言。

两门编程语言在语法上都有各自的特点，而且都易学易用。

本文对比这两门语言目的不是争谁优谁略，只是为了对比学习，适合掌握 Python 想学 Go 或者掌握 Go 想学 Python 的同学们参考。

Go 和 Python，一个是静态语言一个是动态语言，从各个方面来看，都有根本性的差异，所以，文中很多内容不进行深入的比较了，我们只从程序员最直观的语法面做对比。

为了便于阅读，文中涉及代码都采用尽量简单的语句呈现

# 0 环境变量
## 1.1 Python
```
export PYTHONPATH=$(pwd):$PYTHONPATH
```
## 1.2 Golang

```
...
GOMOD="/xxx/go.mod"
...

```    
# 1 字符编码
## 1.1 Python
> * Python2 中默认的编码格式是 ASCII 格式，程序文件中如果包含中文字符（包括注释部分）需要在文件开头加上 # -*- coding: UTF-8 -*- 或者 #coding=utf-8 就行了
> * Python3 默认支持 Unicode
## 1.2 Golang
原生支持 Unicode

# 2 保留字（关键字）
## 2.1 Python
```
30 个关键字
and	exec	not
assert	finally	or
break	for	pass
class	from	print
continue global	raise
def	if	return
del	import	try
elif	in	while
else	is	with
except	lambda	yield
```
## 2.2 Golang
```
25 个关键字
break	default	func	interface	select
case	defer	go	map	struct
chan	else	goto	package	switch
const	fallthrough	if	range	type
continue	for	import	return	var
```
# 3 注释
## 3.1 Python
```
# 单行注释

'''
多行注释
多行注释
'''

"""
多行注释
多行注释
"""
```
## 3.2 Golang
```
//单行注释

/*
多行注释
多行注释
*/
```
# 4 变量赋值
## 4.1 Python
Python 是动态语言，所以在定义变量的时候不需要申明类型，直接使用即可。
Python 会根据值判断类型。
```
name = "Zeta" # 字符串变量
age = 38 # 整数
income = 1.23 # 浮点数
```
多变量赋值
```
a,b = 1,2 # a=1; b=2
c = d = 3 # c=3; d=3
```
## 4.2 Golang
Go 是静态语言，是强类型的，但是 Go 语言也允许在赋值变量时确定类型。
因此 Go 有多种申明变量的方式
```
// 1. 完整的申明并赋值
var a int
a = 1

// 2. 声明变量类型同时赋值
var a int = 1

// 3. 不声明类型，赋值时确定
var a = 1

// 4. 不用 var 关键字申明变量并赋值后确定类型
a := 1
注意，Go 中的 new 关键字并不是声明变量，而是返回该类型的指针
a := new(int) //这时候 a 是一个*int 指针变量
```
# 5 标准数据类型
## 5.1 Python
```
Boolean（布尔值）
Number（数字）
String（字符串）
List（列表）
Tuple（元组）
Set（集合）
Dictionary（字典）
```
## 5.2 Golang
```
boolean（布尔值）
numeric（数字）
string（字符串）
数组（数组）
slice（切片：不定长数组）
map（字典）
struct（结构体）
pointer（指针）
function（函数）
interface（接口）
channel（通道）
```
总结

> * Python 中的 List 列表对应 Go 语言中的 Slice 切片
> * Python 中的 Dictionary 字典对应 Go 语言中的 map
有一些值得注意的地方：

Go 是支持函数编程的语言，所以在 Go 语言中函数是一个类型

Go 语言不是面向对象的语言，没有定义类的关键字 Class，要实现 OOP 风格编程，是通过 struct、interface 类型实现的

Python 中的元组和集合在 Go 中都没有

channel 是 Go 里独有的类型，多线程之间的通信就靠它

### 5.2.1 map

#### 5.2.1.1 golang map 多层嵌套使用
```
package main

import (
"fmt"
)

func main() {
    //多维map的声明与实现方法
    //方法1 初始化一个空的多维映射
    mainMapA := map[string]map[string]string{}
    subMapA := map[string]string{"A_Key_1": "A_SubValue_1", "A_Key_2": "A_SubValue_2"}
    mainMapA["MapA"] = subMapA
    fmt.Println("MultityMapA")
    for keyA, valA := range mainMapA {
        for subKeyA, subValA := range valA {
            fmt.Printf("mapName=%s Key=%s Value=%s\n", keyA, subKeyA, subValA)
        }
    }

    //方法2 使用make声明一个多维映射(等同一般声明)
    //var mainMap map[string]map[string]string
    mainMapB := make(map[string]map[string]string)
    //内部容器必须再次初始化才能使用
    subMapB := make(map[string]string)
    subMapB["B_Key_1"] = "B_SubValue_1"
    subMapB["B_Key_2"] = "B_SubValue_2"
    mainMapB["MapB"] = subMapB
    fmt.Println("\nMultityMapB")

    for keyB, valB := range mainMapB {
        for subKeyB, subValB := range valB {
            fmt.Printf("mapName=%s Key=%s Value=%s\n", keyB, subKeyB, subValB)
        }
    }

    /* 方法3 使用interface{}初始化一个一维映射
    * 关键点：interface{} 可以代表任意类型
    * 原理知识点:interface{} 就是一个空接口，所有类型都实现了这个接口，所以它可以代表所有类型
    */
    //mainMapC := make(map[string]interface{})
    mainMapC := map[string]interface{}{}
    subMapC := make(map[string]string)
    subMapC["C_Key_1"] = "C_SubValue_1"
    subMapC["C_Key_2"] = "C_SubValue_2"
    mainMapC["MapC"] = subMapC
    fmt.Println("\nMultityMapC")
    for keyC, valC := range mainMapC {
        //此处必须实例化接口类型，即*.(map[string]string)
        //subMap := valC.(map[string]string)
        for subKeyC, subValC := range valC.(map[string]string) {
            fmt.Printf("mapName=%s Key=%s Value=%s\n", keyC, subKeyC, subValC)
        }
    }
}

运行结果

[ `go run multMap.go` | done: 612.6779ms ]
MultityMapA
mapName=MapA Key=A_Key_2 Value=A_SubValue_2
mapName=MapA Key=A_Key_1 Value=A_SubValue_1

MultityMapB
mapName=MapB Key=B_Key_1 Value=B_SubValue_1
mapName=MapB Key=B_Key_2 Value=B_SubValue_2

MultityMapC
mapName=MapC Key=C_Key_1 Value=C_SubValue_1
mapName=MapC Key=C_Key_2 Value=C_SubValue_2
```

我使用的第三种方法

# 6 数据类型转换
## 6.1 Python
Python 类型转换非常简单，用类型名作为函数名即可。
```
int(n)            # 将数字 n 转换为一个整数
float(n)          # 将数字 n 转换到一个浮点数
str(o)            # 将对象 obj 转换为字符串
tuple(s)          # 将序列 s 转换为一个元组
list(s)           # 将序列 s 转换为一个列表
set(s)            # 将序列 s 转换为一个集合
```
## 6.2 Golang
Go 语言的基础类型转换和 Python 差不多，也是用类型名作为函数名
```
i := 1024
f := float32(i)
i = float32(f)
```
另外，Python 中可以直接转换数字字符串和数字：
```
s = "123"
i = 456
print(int(s), str(i))
```
但是 Go 是不可以的。

Go 语言的字符串处理很不同，string()只能用于[]byte 类型转换成字符串，其他基础类型的转换需要用 strconv 包，另外，其他类型转换成为 string 类型除了用 strconv 包，还可以用 fmt.Sprintf 函数：
```
package main

import (
    "fmt"
    "strconv"
)

func main() {
    s := "123"
    i, _ := strconv.Atoi(s)
    println(i)

    s2 := fmt.Sprintf("%d", 456)
    println(s2)
}
```
Go 中的 interface 类型是不能直接转换成其他类型的，需要使用到断言
```
package main

func main() {
var itf interface{} = 1
i, ok := itf.(string)
println("值：", i, "; 断言结果", ok)

j, ok := itf.(int)
println("值：", j, "; 断言结果", ok)
}
输出为：
值：; 断言结果 false
值：1 ; 断言结果 true
```

### 6.2.1 切片转为字符串，字符串转切片

```
s := []string{"1", "2", "3"}
ss := fmt.Sprintf(strings.Join(s, ","))
fmt.Println(ss)
slice := strings.Split(ss, ",")
fmt.Println(slice)
```
### 6.2.2 json
```
import "encoding/json"

// struct --> json
func Marshal(v interface{}) ([]byte, error)

// json --> struct
func Unmarshal(data []byte, v interface{}) error
```
> Marshal
```
# src/note/json/basic.go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Name string
	Website string
	Age  uint
	Male bool
	Skills []string
}

func main()  {
	user := User{
		"meetbill",
		"https://github.com/meetbill",
		18,
		true,
		[]string{"Golang", "PHP", "C", "Java", "Python"},
	}

	u, err := json.Marshal(user)
	if err != nil {
		fmt.Printf("JSON 编码失败：%v\n", err)
		return
	}

	fmt.Printf("JSON 格式数据：%s\n", u)
    // JSON 格式数据：{"Name":"meetbill","Website":"https://github.com/meetbill","Age":18,"Male":true,"Skills":["Golang","PHP","C","Java","Python"]}
}
```
> Unmarshal
```
u2 := []byte(`{"name": "meetbill", "website": "https://github.com/meetbill", "alias": "遇见王斌"}`)
var user3 User
err = json.Unmarshal(u2, &user2)
if err != nil {
fmt.Printf("JSON 解码失败：%v\n", err)
	return
}
fmt.Printf("JSON 解码结果：%#v\n", user2)
// JSON 解码结果：main.User{Name:"meetbill", Website:"https://github.com/meetbill", Age:0x0, Male:false, Skills:[]string(nil)}
```
如果 JSON 中的字段在 Go 语言对应目标类型中不存在，json.Unmarshal() 函数在解码过程中会丢弃该字段，在上面这段示例代码中，由于 Alias 字段并没有在 User 类型中定义，所以会被忽略

对于 JSON 中没有而 User 中定义的字段，会以对应数据类型的默认值填充，比如上述 Age、Male、Skills 字段均是如此。

json.Unmarshal() 函数会根据一个约定的顺序查找目标结构中的字段，如果找到一个即发生匹配。假设某个 JSON 对象有一个名为 Foo 的索引（不区分大小写），要将 Foo 所对应的值填充到目标结构体的目标字段上，json.Unmarshal() 将会遵循如下顺序进行查找匹配：

> * 一个包含 Foo 标签的字段（不区分大小写）；
> * 一个名为 Foo 或者除了首字母其他字母不区分大小写的名为 Foo 的字段（这些字段在类型声明中必须都是以大写字母开头、可被外部访问的公开字段）。

### 6.2.3 map 类型值是 interface{} 时获取值方法

```
idcMap.(map[string]interface{})["idc"]
```

否则会报
```
type interface {} does not support indexing
```

# 7 条件语句
## 7.1 Python
Python 传统的判断语句如下
```
if name == 'zeta':          # 判断变量是否为 zeta
    print('Welcome boss')   # 并输出欢迎信息
else:
    print('Hi, ' + name)
```
Python 不支持三元表达式，但是可以用一种类似的替代办法
```
title = "boss"
name = "zeta" if title == "boss" else "chow"
print(name)
```
逻辑与用 and ，逻辑或用 or
## 7.2 Golang
Go 的 if 的语法类似 Java，但是表达式不需要使用()
```
if a > b{
    println("a > b")
} else {
    println("a <= b")
}
```
Go 同样没有三元表达式，并且也没有什么替代方法。

另外，Go 允许在 if 的表达式里定义变量，定义并赋值的表达式与判断的表达式用；隔开，常见的情况是获取函数返回 error，然后判断 error 是否为空：
```
if err := foo(); err != nil {
    println("发生一些错误")
}
```

```
if age == 25 {
    fmt.Println("true")
} else if age < 25 {
    fmt.Println("too small")
} else {
    fmt.Println("too big")
}
```
与 Python 不同，逻辑与用 &&， 逻辑或用||

# 8 循环语句
## 8.1 Python
Python 中有 while 和 for 两种循环，都可以使用 break 跳出循环和 continue 立即进入下一轮循环，另外，Python 的循环语句还可以用 else 执行循环全部完毕后的代码，break 跳出后不会执行 else 的代码

while 条件循环，
```
count = 0
while (count < 9):
    print('The count is:', count)
    count = count + 1
    if count == 5:
        break   # 可以比较以下 break 和不 break 的区别
        pass
else:
    print('loop over')
```
for 遍历循环，循环遍历所有序列对象的子项
```
names = ['zeta', 'chow',  'world']
for n in names:
    print('Hello, ' + n)
    if n == 'world':
        break
        pass
else:
    print('Good night!')
```
for 循环中也可以用 else，（注释掉代码中的 break 试试看。)
## 8.2 Golang
Go 语言只有一个循环语句 for，但是根据不同的表达式，for 有不同的表现
```
for 前置表达式；条件表达式；后置表达式 {
	//...
}
```
> * 前置表达式 在每轮循环前运行，可以用于声明变量或调用函数返回；
> * 条件表达式 满足该表达式则执行下一轮循环，否则退出循环；
> * 后置表达式 在循环完成后执行

经典的用法：
```
for i := 0; i < 10; i++ {
    println(i)
}
```
我们可以忽略掉前置和后置表达式
```
sum := 1
for sum < 10 {
	sum += sum
}
```
设置可以忽略掉全部表达式，也就是无限循环
```
for {
    print(".")
}
```
Go 的 for 循环同样可以使用 break 退出循环和 continue 立即进行下一轮循环。

for 除了配合表达式循环，同样也可以用于遍历循环，需要用到 range 关键字
```
names := []string{"zeta", "chow", "world"}
for i, n := range names {
    println(i,"Hello, " + n)
}
```
# 9 函数
## 9.1 Python
用 def 关键字定义函数，并且在 Python 中，作为脚本语言，调用函数必须在定义函数之后。
```
def foo(name):
    print("hello, "+name)
    pass

foo("zeta")
```
默认参数 Python 定义函数参数时，可以设置默认值，调用时如果没有传递该参数，函数内将使用默认值，默认值参数必须放在无默认值参数后面。
```
def foo(name="zeta"):
    print("hello, "+name)
    pass

foo()
```
关键字参数 一般函数传递参数时，必须按照参数定于的顺序传递，但是 Python 中，允许使用关键字参数，这样通过指定参数明，可以不按照函数定义参数的顺序传递参数。
```
def foo(age, name="zeta"):
    print("hello, "+name+"; age="+str(age))
    pass

foo(name="chow", age=18)
```
不定长参数，Python 支持不定长参数，用*定义参数名，调用时多个参数将作为一个元祖传递到函数内
```
def foo(*names):
    for n in names:
        print("hello, "+n)
    pass

foo("zeta", "chow", "world")
```
return 返回函数结果。
## 9.2 Golang
Go 用 func 定义函数，没有默认值参数、没有关键字参数，但是有很多其他特征。
```
func main() {
    println(foo(18, "zeta"))
}

func foo(age int, name string) (r string) {
    r = fmt.Sprintf("myname is %s , age %d", name, age)
    return
}
```
函数的定义和调用没有顺序的限制。

Go 的函数不仅可以定义函数返回值类型，还可以申明返回值变量，当定义了返回值变量时，函数内的 return 语句可以不需要带返回值，函数会默认使用返回值变量返回。
可变参数

使用…类型定义可变参数，函数内获得的参数实际是该类型的 slice 对象
```
func main() {
	println(foo(18, “zeta”, “chow”, “world”))
}

func foo(age int, names …string) (r string) {
	for _, n := range names {
		r += fmt.Sprintf(“myname is %s , age %d \n”, n, age)
	}

	return
}
```
defer 句

defer 语句后面指定一个函数，该函数会延迟到本函数 return 后再执行。

defer 语句在 Go 语言中非常有用，详细可以查阅本专栏的另一篇文章《Golang 研学：如何掌握并用好 defer（延迟执行）》
```
func foo() {
	defer fmt.Println("defer run")
	fmt.Println("Hello world")
	return
}
```
运行结果：
```
Hello world
defer run
```
另外，在 Go 语言中函数也是类型，可以作为参数传递给别的函数
```
func main() {
	n := foo(func(i int, j int) int {
		return i + j
	})
	println(n)
}

func foo(af func(int, int) int) int {
	return af(1, 2)
}
```
上面这个例子直接在参数定义时使用函数类型，看上去有点混乱

再看来看一个清晰并完整的例子，说明全在注释里。
```
package main

type math func(int, int) int //定义一个函数类型，两个 int 参数，一个 int 返回值

//定义一个函数 add，这个函数两个 int 参数一个 int 返回值，与 math 类型相符
func add(i int, j int) int {
	return i + j
}

//再定义一个 multiply，这个函数同样符合 math 类型
func multiply(i, j int) int {
	return i * j
}

//foo 函数，需要一个 math 类型的参数，用 math 类型的函数计算第 2 和第 3 个参数数字，并返回计算结果
//稍后在 main 中我们将 add 函数和 multiply 分别作为参数传递给它
func foo(m math, n1, n2 int) int {
	return m(n1, n2)
}

func main() {
	//传递 add 函数和两个数字，计算相加结果
	n := foo(add, 1, 2)
	println(n)

	//传递 multply 和两个数字，计算相乘结果
	n = foo(multiply, 1, 2)
	println(n)
}
```
结果
```
3
2
```
# 10 模块
## 10.1 Python

```
模块是一个.py 文件
模块在第一次被导入时执行
一个下划线定义保护级变量和函数，两个下划线定义私有变量和函数
导入模块习惯性在脚本顶部，但是不强制
```

## 10.2 Golang

```
与文件和文件名无关，每一个文件第一行用 package 定义包名，相同包名为一个包
包中的变量第一次引用时初始化，如果包中包含 init 函数，也会在第一次引用时执行（变量初始化后）
保重首写字母大写的函数和变量为共有，小写字母为私有，Golang 不是面向对象的，所以不存在保护级。
导入模块必须写在 package 之后，其他代码之前。
```
# 11 导入包
## 11.1 Python
在 Python 中，使用 import 导入模块。
```
#!/usr/bin/python
# -*- coding: UTF-8 -*-

# 导入模块
import support

support.print_func(“Runoob”)
```
还可以使用 from import 导入模块指定部分
```
from modname import name1[, name2[, ... nameN]]
```
为导入的包设置别名用 as 关键字
```
import datetime as dt
```
## 11.2 Golang
也是使用 import 导入包，导入包指定的是包的路径，包名默认为路径中的最后部分
```
import "net/url" //导入 url 包
```
多个包可以用()组合导入
```
import (
	"fmt"
	"net/url"
)
```
为导入的包设置别名，直接在导入包时，直接在报名前面添加别名，用空格隔开
```
import (
  f "fmt"
  u "net/url"
)
```

go.mod 文件只会出现在 module 的根目录。子目录中包的包路径具有由 module 路径和子目录路径组成。比如现在创建了一个子目录 world，不需要在目录中再次运行 go mod init。这个包会被自动设别为 example.com/hello module 的一部分，包路径是 example.com/hello/world

```
Python 是定义 package 名字，这个名字一般就是个字符串
GO 是定义的如，项目 package 的 go.mod 中定义的 module 是 github.com/ksarch-saas/cc,则 子目录 controller 下的模块的 package 定义的 controller
则使用此 package 的时候，则 import 如下信息
github.com/ksarch-saas/cc/controller
```

# 12 错误和异常
## 12.1 Python
Python 中用经典的 try/except 捕获异常
```
try:
《语句》        #运行别的代码
except 《异常名称》：
《语句》        #
except 《异常名称》，《数据》:
《语句》        #如果引发了指定名称的异常，获得附加的数据
```
还提供了 else 和 finally

如果没发生异常的执行 else 语句块，finally 块的代码无论是否捕获异常都会执行

Python 内建了很全面的异常类型名称，同时能自定义异常类型

## 12.2 Golang

Golang 里没有用经典的 try/except 捕获异常。

Golang 提供两种错误处理方式

> * 函数返回 error 类型对象判断错误
> * panic 异常

一般情况下在 Go 里只使用 error 类型判断错误，Go 官方希望开发者能够很清楚的掌控所有的异常，在每一个可能出现异常的地方都返回或判断 error 是否存在。

error 是一个内置的接口类型
```
type error interface {
	Error() string
}
```
通常，使用 error 异常处理类似这样：
```
package main

import "fmt"

func foo(i int, j int) (r int, err error) {
    if j == 0 {
        err = fmt.Errorf("参数 2 不能为 %d", j) //给 err 变量赋值一个 error 对象
        return //返回 r 和 err，因为定义了返回值变量名，所以不需要在这里写返回变量
    }

    return i / j, err //如果没有赋值 error 给 err 变量，err 是 nil
}

func main() {
    //传递 add 函数和两个数字，计算相加结果
    n, err := foo(100, 0)
    if err != nil { //判断返回的 err 变量是否为 nil，如果不是，说明函数调用出错，打印错误内容
        println(err.Error())
    } else {
        println(n)
    }
}
```
panic 可以手工调用，但是 Golang 官方建议尽量不要使用 panic，每一个异常都应该用 error 对象捕获。

Go 语言在一些情况下会触发内建的 panic，例如 0 除、数组越界等，修改一下上面的例子，我们让函数引起 0 除 panic
```
package main

func foo(i int, j int) (r int) {
	return i / j
}

func main() {
	//传递 add 函数和两个数字，计算相加结果
	n := foo(100, 0)
	println(n)
}
```
运行后会出现
```
panic: runtime error: integer divide by zero
goroutine 1 [running]:
main.foo(...)
        /lang.go:4
main.main()
        /lang.go:9 +0x12
exit status 2
```
手工 panic 可以这样：
```
func foo(i int, j int) (r int) {
	if j == 0 {
		panic("panic 说明：j 为 0")
	}
	return i / j
}
```
运行后，可以看到，错误消息的第一句：

panic: panic 说明：j 为 0

# 13 面向对象
## 13.1 Python
Python 完全支持面向对象的。
## 13.2 Golang

尽管 Go 语言允许面向对象的风格编程，但是本身并不是面向对象的

官方 FAQ 原文
```
Is Go an object-oriented language?

Yes and no. Although Go has types and methods and allows an object-oriented style of programming, there is no type hierarchy. The concept of “interface” in Go provides a different approach that we believe is easy to use and in some ways more general. There are also ways to embed types in other types to provide something analogous—but not identical—to subclassing. Moreover, methods in Go are more general than in C++ or Java: they can be defined for any sort of data, even built-in types such as plain, “unboxed” integers. They are not restricted to structs (classes).
```
struct 类似 python class
> 简单例子
```
type User struct {
    username string 
}

func (u *User) SetUsername(username string){
    u.username = username ;
}
```
> 复杂例子
```
// 1 :[接口声明] 定义了 interface I
type I interface {    
    Get() int
    Set(int)
}

// 2 :用 struct S 实现了 I 定义的两个方法
type S struct {
    Age int
}

func(s S) Get()int {
    return s.Age
}

func(s *S) Set(age int) {
    s.Age = age
}

// 3 [接口初始化]
func f(i I){
    i.Set(10)
    fmt.Println(i.Get())
}

func main() {
    // 3 [接口初始化]
    var s I
    s = S{} 

    // 4 [接口方法调用]
    f(&s)
    s.Get()
}
```
* GO 语言的接口在命名时，一般会在接口后面加 "er"
* 小写开头的方法类似 Python 的 self._xxxx 方法

# 14 多线程
## 14.1 Python

> * 使用 thread 模块中的 start_new_thread()函数
> * 使用 threading 模块创建线程

## 14.2 Golang

用关键 go 创建协程 goroutine

在 go 关键字后指定函数，将会开启一个协程运行该函数。
```
package main

import (
    "fmt"
    "time"
)

func foo() {
    for i := 0; i < 5; i++ {
        fmt.Println("loop in foo:", i)
        time.Sleep(1 * time.Second)
    }
}

func main() {
    go foo()

    for i := 0; i < 5; i++ {
        fmt.Println("loop in main:", i)
        time.Sleep(1 * time.Second)
    }
    time.Sleep(6 * time.Second)
}
```
Go 语言中，协程之间的通信是通过 channel 实现的：
```
package main

import (
    "fmt"
    "time"
)

//接受一个 chan 类型的参数 c
func foo(c chan int) {
    time.Sleep(1 * time.Second) //等待 1 秒
    c <- 1024                   //向 c 中写入数字
}

func main() {
    c := make(chan int) //创建 chan 变量 c
    go foo(c)           //在子写成中运行函数 foo，并传递变量 c
    fmt.Println("wait chan 'c' for 1 second")
    fmt.Println(<-c) //取出 chan 'c'的值（取值时，如果 c 中无值，主县城会阻塞等待）
}
```
# 15 多行文本
## 15.1 Python

```
"""
"""
```
## 15.2 Golang
"``"
# 16 interface
```
KFC 的招牌就是一个接口，挂了 KFC 的招牌，我们不用进去就知道他家卖哪些食物，就可以直接去点上校鸡块、黄金烤鸡腿堡。没有挂这个招牌，就算卖的东西和 KFC 一模一样，我们不进去看菜单就不会知道。
```