# Go 工程化：module、测试与性能分析

Go 的语法很轻，工程能力主要落在 `go.mod`、标准测试框架和 `pprof` 上。这一篇把模块、目录、测试、基准和性能分析串起来。

## 一、go.mod 与 module

一个仓库一个 module，根目录放 `go.mod`：

```bash
go mod init github.com/example/task-center
```

```go
module github.com/example/task-center

go 1.22

require (
    github.com/google/uuid v1.6.0
)
```

- `module` 是导入路径前缀，不是必须和仓库地址完全一致，但建议一致
- `go` 行声明语言版本，影响部分语法和标准库行为
- 依赖用 `go get` 添加，`go mod tidy` 清理

```bash
go get github.com/google/uuid@v1.6.0
go mod tidy        # 删除未使用依赖，补齐缺失依赖
go mod download    # 预下载到模块缓存
```

`go.sum` 记录校验和，必须提交。不要手改 `go.mod` 里的 `require`，交给 `go get` / `go mod tidy`。

## 二、目录结构

小项目可以平铺，稍大一点按职责分：

```
task-center/
├─ go.mod
├─ cmd/
│  └─ server/main.go          # 只做参数解析和装配
├─ internal/
│  ├─ task/service.go         # 业务逻辑，外部不可导入
│  └─ store/memory.go
├─ pkg/
│  └─ httpx/response.go       # 明确要给别人用的包
└─ api/openapi.yaml
```

- `cmd/<binary>`：每个可执行程序一个目录，`main.go` 尽量薄
- `internal/`：Go 编译器强制限制，只有本 module 能导入，适合放业务实现
- `pkg/`：可选，只有确实要被外部复用时才建，不要为了「看起来规范」而建

## 三、包的设计

- 包名短、小写、无下划线：`store` 而不是 `task_store`
- 避免 `util`、`common` 这种无法判断职责的包
- 接口尽量由使用方定义，而不是实现方提前抽象
- 返回具体类型，接收接口；不要一上来就 `interface{}`

```go
// store 包只依赖自己需要的能力
type TaskStore interface {
    Get(ctx context.Context, id string) (*Task, error)
    Put(ctx context.Context, t *Task) error
}
```

## 四、测试：表驱动是默认写法

```go
func Add(a, b int) int { return a + b }
```

```go
func TestAdd(t *testing.T) {
    cases := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 1, 2, 3},
        {"zero", 0, 0, 0},
        {"negative", -1, 1, 0},
    }
    for _, c := range cases {
        t.Run(c.name, func(t *testing.T) {
            if got := Add(c.a, c.b); got != c.want {
                t.Fatalf("Add(%d,%d)=%d, want %d", c.a, c.b, got, c.want)
            }
        })
    }
}
```

`t.Run` 会生成子测试，失败时能直接看到是哪组输入。

### 4.1 并行与清理

```go
func TestService(t *testing.T) {
    t.Parallel()
    svc := NewService()
    t.Cleanup(func() { svc.Close() })
    // ...
}
```

### 4.2 HTTP 测试

标准库 `httptest` 足够测 handler：

```go
func TestHealth(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/health", nil)
    rec := httptest.NewRecorder()
    Health(rec, req)
    if rec.Code != http.StatusOK {
        t.Fatalf("code=%d", rec.Code)
    }
}
```

### 4.3 覆盖率

```bash
go test ./... -cover
go test ./... -coverprofile=cover.out
go tool cover -html=cover.out
```

覆盖率是线索，不是目标；把边界条件和错误分支覆盖到，比追求 100% 更有意义。

## 五、基准测试与性能分析

### 5.1 Benchmark

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(1, 2)
    }
}
```

```bash
go test -bench=. -benchmem
```

`-benchmem` 会显示每次操作的分配次数和字节数，优化时先看分配。

### 5.2 pprof

在服务里挂上标准库的 profile 接口：

```go
import _ "net/http/pprof"

go func() {
    log.Println(http.ListenAndServe("localhost:6060", nil))
}()
```

```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30   # CPU
go tool pprof http://localhost:6060/debug/pprof/heap                # 内存
```

进入交互后常用 `top`、`list <函数名>`、`web`。先确认热点，再改代码，不要凭感觉优化。

## 六、构建与交叉编译

```bash
go build -o bin/server ./cmd/server
go build -ldflags "-s -w" -o bin/server ./cmd/server   # 去掉符号表，体积更小
```

交叉编译只需要设置 `GOOS` / `GOARCH`：

```bash
GOOS=linux GOARCH=amd64 go build -o bin/server-linux ./cmd/server
```

CGO 默认关闭时是静态链接，部署到精简镜像更省事；一旦引入 CGO，就要考虑目标机的 libc。

## 七、常见问题

1. **循环里起 goroutine 捕获循环变量**：Go 1.22 起每次迭代有新变量；旧版本要 `i := i`。
2. **`go mod tidy` 后依赖消失**：检查是否只在测试或 build tag 里使用。
3. **测试依赖外部服务**：用接口 + 内存实现替换，或 `httptest` 起假服务。
4. **benchmark 结果不稳定**：固定 `-benchtime`、避免并行干扰，多跑几次看趋势。
5. **pprof 看不到符号**：确认二进制没有 `-s -w`，或保留单独的符号文件。

## 八、自测

- `internal/` 和 `pkg/` 的边界分别解决什么问题？
- 表驱动测试相比一个个 `TestXxx` 好在哪？
- `-benchmem` 里 `allocs/op` 高说明什么？
- 交叉编译需要设置哪两个环境变量？CGO 打开后有什么代价？

把这四题讲清楚，Go 项目从「能跑」到「能维护、能定位性能问题」的路径就通了。
