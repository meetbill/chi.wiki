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
## 2.1 执行指定测试函数
```
go test -v  -run  测试函数名字
```
# 3 禁用缓存
有以下三种方式， 在测试中禁用缓存：

执行 go test添加 --count=1 参数（推荐，效率高），以上面 例子：
```
CGO_ENABLED=1 go test -v --count=1 --mod=vendor ./pkg/...
```
2. Go 官方提供 clean工具，来删除对象文件和缓存文件， 不过这种方式相对麻烦：
```
go clean -testcache // Delete all cached test results
```
3. 设置 GOCACHE 环境变量。GOCACHE 指定了 go 命令执行时缓存的路径，以便之后被复用。 设置 GOCACHE=off 即可禁用缓存。

# 4 单元测试工具
Golang Mock”三剑客“ gomock、monkey、sqlmock
# 5 gomock
## 5.1 安装
```
$ go get -u github.com/golang/mock/gomock
$ go install github.com/golang/mock/mockgen
```
## 5.2 目录
```
├── component
│   └── x1_instance
│       ├── interface.go
│       ├── x1_instance.go
│       └── x1_instance_test.go
├── sdk
│   └── x1_resource
│       ├── const.go
│       ├── interface.go
│       └── x1_resouce_sdk.go
├── utils
│   └── unittest
│       ├── compmock
│       │   └── x1_instance_mock.go
│       └── sdkmock
│           ├── x1_instance_mock_test.go
│           └── x1_instance_mock.go
└── x1-base.go
```
### 5.2.1 生成 mock.go
```
mockgen -source=interface.go -destination=./x1_instance_mock.go
```
### 5.2.2 测试代码
> component/x1_instance/x1_instance_test.go
```
func TestCreateInstance(t *testing.T) {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	ctrl := gomock.NewController(t)
	defer ctrl.Finish()

	mockX1InstanceSDK := sdkmock.NewMockX1ResourceService(ctrl)
	mockX1InstanceSDK.EXPECT().CreateInstance(ctx, gomock.Any()).AnyTimes().DoAndReturn(
		func(ctx context.Context, req *x1ResourceSDK.CreateInstanceReq) (rsp *x1ResourceSDK.CreateInstanceResponse, err error) {
			if req.Items[0].Spec.MemoryCapacityInMB != 256 {
				return nil, errors.New("Create tiny reqeust failed")
			}

			rsp = &x1ResourceSDK.CreateInstanceResponse{
				Message:   "",
				Code:      0,
				Requestid: "",
				OrderId:   TestOrderID,
				Status:    "",
				ErrMsg:    "",
			}
			return rsp, nil
		})

	testComponent := &component{}
	testComponent.x1ResourceSdk = mockX1InstanceSDK
	x1Request := CreateInstanceParams{
		AppID:        TestAppID,
		UserID:       TestIamUserID,
		Product:      TestProduct,
		ImageID:      TestImageID,
		VpcID:        TestVpcID,
		LogicalZone:  TestLogicalZone,
		Azone:        TestAzone,
		StoreType:    TestStoreType,
		ResouceType:  TestResouceType,
		Priority:     TestPriority,
		X1TaskID:     "",
		CustomLabels: nil,
		NodeType:     TestNodeType,
	}

	item := &CreateInstanceParamsItem{
		Spec: specification.Specification{
			AvailableVolume:      1,
			Name:                 "",
			CPUCount:             1,
			MemoryCapacityInGB:   1,
			RootDiskCapacityInGB: 20,
			DataDiskCapacityInGB: 20,
		},
		Engine:          "redis",
		Count:           1,
		DeploySetID:     TestDeploySetID,
		SecurityGroupID: TestSecurityGroupID,
		EntityIDs:       nil,
	}
	x1Request.Items = append(x1Request.Items, *item)
	orderID, err := testComponent.CreateInstance(ctx, &x1Request)
	if orderID != TestOrderID {
		t.Errorf("Unexpected error: %v", err)
	}

}
```

> utils/unittest/sdkmock/x1_instance_mock_test.go
```
package sdkmock

import (
	"context"
	"testing"

	"github.com/golang/mock/gomock"
	"sdk/x1_resource"
)

func TestMockX1ResourceServiceCreateInstance(t *testing.T) {
	ctrl := gomock.NewController(t)
	defer ctrl.Finish()

	mock := NewMockX1ResourceService(ctrl)
        // 预期行为
	mock.EXPECT().CreateInstance(gomock.Any(), gomock.Any()).Return(&x1_resource.CreateInstanceResponse{}, nil)

        // 调用 mock 方法
	ctx := context.Background()
	req := &x1_resource.CreateInstanceReq{}
	resp, err := mock.CreateInstance(ctx, req)

        // 验证结果  
	if err != nil {
		t.Fatalf("CreateInstance() error: %v", err)
	}
	if resp == nil {
		t.Fatalf("CreateInstance() resp is nil")
	}
}
```
模板
```
func TestMockDbrsService<FUNC>(t *testing.T) {
	// Set up mocks.
	ctrl := gomock.NewController(t)
	defer ctrl.Finish()
	mockDbrsService := NewMockDbrsService(ctrl)
	mockDbrsService.EXPECT().<FUNC>(gomock.Any(), gomock.Any()).Return(&dbrs.<RSP>{}, nil)

	// Set up calls.
	ctx := context.Background()
	req := &dbrs.<REQ>{}
	resp, err := mockDbrsService.<FUNC>(ctx, req)

	// Verify results.
	if err != nil {
		t.Fatalf("<FUNC>() error: %v", err)
	}
	if resp == nil {
		t.Fatalf("<FUNC>() resp is nil")
	}
}
```

# sql mock
https://github.com/DATA-DOG/go-sqlmock

https://segmentfault.com/a/1190000022260972?sort=votes