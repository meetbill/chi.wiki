
<!-- vim-markdown-toc GFM -->

* [1 一个简单例子](#1-一个简单例子)
    * [1.1 文件](#11-文件)
* [2 使用](#2-使用)
    * [2.1 执行指定测试函数](#21-执行指定测试函数)
* [3 禁用缓存](#3-禁用缓存)
* [4 单元测试工具](#4-单元测试工具)
* [5 gomock](#5-gomock)
    * [5.1 安装](#51-安装)
    * [5.2 目录](#52-目录)
        * [5.2.1 生成 mock.go](#521-生成-mockgo)
        * [5.2.2 SDK mock test](#522-sdk-mock-test)
        * [5.2.3 测试代码](#523-测试代码)
    * [5.3 gomock 限制](#53-gomock-限制)
        * [5.3.1 依赖注入例子](#531-依赖注入例子)
* [6 sql mock](#6-sql-mock)
* [7 gomonkey](#7-gomonkey)
    * [7.1 例子](#71-例子)

<!-- vim-markdown-toc -->
# 1 一个简单例子
## 1.1 文件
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
# 2 使用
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

执行 go test 添加 --count=1 参数（推荐，效率高），以上面 例子：
```
CGO_ENABLED=1 go test -v --count=1 --mod=vendor ./pkg/...
```
2. Go 官方提供 clean 工具，来删除对象文件和缓存文件， 不过这种方式相对麻烦：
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

### 5.2.2 SDK mock test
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

### 5.2.3 测试代码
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
## 5.3 gomock 限制

使用 gomock 的话，需要是依赖注入的方式

* mock 作用的是接口，因此将依赖抽象为接口，而不是直接依赖具体的类。
* 不直接依赖的实例，而是使用依赖注入降低耦合性。

```
例如上面例子中
	testComponent := &component{}
	testComponent.x1ResourceSdk = mockX1InstanceSDK

可以通过修改实例的 x1ResourceSdk 进行变更依赖
```

### 5.3.1 依赖注入例子
```
// db.go
type DB interface {
	Get(key string) (int, error)
}

func GetFromDB(db DB, key string) int {
	if value, err := db.Get(key); err == nil {
		return value
	}

	return -1
}
```
```
func GetFromDB(key string) int {
	db := NewDB()
	if value, err := db.Get(key); err == nil {
		return value
	}

	return -1
}
```
对 DB 接口的 mock 并不能作用于 GetFromDB() 内部，这样写是没办法进行测试的。那如果将接口 db DB 通过参数传递到 GetFromDB()，那么就可以轻而易举地传入 Mock 对象了。

# 6 sql mock
https://github.com/DATA-DOG/go-sqlmock

https://segmentfault.com/a/1190000022260972?sort=votes
# 7 gomonkey
与 gomock 相比，gomonkey 主要有以下特点：

gomonkey 支持任何场景的打桩，而 gomock 仅支持对 interface 的打桩
gomonkey 的使用不需要通过工具来生成桩代码
gomonkey 是通过在运行时改写可执行程序来改变调用目标的，而 gomock 则是先生成桩代码，然后直接去调用桩代码来实现 mock，也就是在编译期间

## 7.1 例子
```
package lcc_zone

import (
	"context"
	"fmt"
	"strings"
    ...
)

func IsHaveLccAzone(ctx context.Context, userID string, azDeployInfo string) (bool, error) {
	if azDeployInfo == "" {
		logger.SdkLogger.Warning(ctx, "azDeployInfo empty")
		return false, cerrs.Errorf("azDeployInfo empty")
	}
    ...

	// 2 获取 zone map
	zoneMapper, err := zone.ZoneOp().GetZoneMap(ctx, userID)
	if err != nil {
		logger.SdkLogger.Warning(ctx, "get zone map failed", logit.Error("error", err))
		return false, err
	}

    ...
	return false, nil

```

> 单测程序
```
package lcc_zone

import (
	"context"
	"testing"

	"github.com/agiledragon/gomonkey/v2"
	"github.com/stretchr/testify/assert"

    "your/package/path/zone"
)

// MockZoneOp 是一个模拟的 ZoneOp 结构体
type MockZoneOp struct{}

// GetZoneMap 模拟 GetZoneMap 方法
func (m *MockZoneOp) GetZoneMap(ctx context.Context, userID string) (zone.ZoneMapperFunc, error) {
	// 返回一个模拟的映射函数
	return func(zone string, isLogic bool) (string, bool) {
		if isLogic {
			if zone == "zoneA" {
				return "AZONE-xx", true
			}
			if zone == "zoneB" {
				return "AZONE-cdhmlcc001", true
			}
		}
		return "", false
	}, nil
}

func TestIsHaveLccAzone(t *testing.T) {
	// 准备测试数据
	ctx := context.Background()
	userID := "test-user"
	azDeployInfo := "zoneA,info1,info2,info3;zoneB,info4,info5,info6"

	// 应用 MockZoneOp
	patches := gomonkey.ApplyFunc(zone.ZoneOp, func() zone.ZoneOpIface {
		return &MockZoneOp{}
	})
	defer patches.Reset()

	// 调用被测试函数
	haveLcc, err := IsHaveLccAzone(ctx, userID, azDeployInfo)

	// 验证结果
	assert.NoError(t, err)
	assert.True(t, haveLcc)

	// 测试另一个场景：没有 LCC 区域
	azDeployInfoNoLcc := "zoneA,info4,info5,info6"
	haveLccNoLcc, err := IsHaveLccAzone(ctx, userID, azDeployInfoNoLcc)
	assert.NoError(t, err)
	assert.False(t, haveLccNoLcc)

	// 测试空 azDeployInfo
	emptyAzDeployInfo, err := IsHaveLccAzone(ctx, userID, "")
	assert.Error(t, err)
	assert.False(t, emptyAzDeployInfo)
}
```

实践：依赖接口而非具体结构体

https://github.com/meetbill/chi/wiki/%E4%BE%9D%E8%B5%96%E6%8E%A5%E5%8F%A3%E8%80%8C%E9%9D%9E%E5%85%B7%E4%BD%93%E7%BB%93%E6%9E%84%E4%BD%93