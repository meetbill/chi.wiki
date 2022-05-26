# 一个简单例子
## 1 文件
```
example/
   |--calc.go
   |--calc_test.go
```

> calc.go
```
package main

func Add(a int, b int) int {
    return a + b
}

func Mul(a int, b int) int {
    return a * b
}
```

> calc_test.go
```
package main

import "testing"

func TestAdd(t *testing.T) {
	if ans := Add(1, 2); ans != 3 {
		t.Errorf("1 + 2 expected be 3, but %d got", ans)
	}

	if ans := Add(-10, -20); ans != -30 {
		t.Errorf("-10 + -20 expected be -30, but %d got", ans)
	}
}
```
## 2 使用
```
$ go test
ok      example 0.009s
```
go test -v，-v 参数会显示每个用例的测试结果（也会将 fmt 输出）
```
$ go test -v
=== RUN   TestAdd
--- PASS: TestAdd (0.00s)
=== RUN   TestMul
--- PASS: TestMul (0.00s)
PASS
ok      example 0.007s
```
