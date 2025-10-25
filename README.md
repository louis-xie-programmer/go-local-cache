# go-local-cache

一个轻量、并发友好的本地内存缓存，支持分片（sharding）、LRU 驱逐、TTL、单飞（singleflight）防抖加载、后台持久化和异步刷新。

详细的内容介绍全在微信公众号中。干货持续更新，敬请关注「代码扳手」微信公众号：
<img width="430" height="430" alt="image" src="https://github.com/user-attachments/assets/bf5948e8-5d4f-431e-b1b3-e80a135630a8" />

项目结构

- `cache/` - 缓存实现源码（分片、item、LRU、TTL、持久化、singleflight 等）
- `examples/main.go` - 简单示例
- `test/main.go` - 并发压力测试示例

特性

- 分片化（Shard）以减少锁竞争
- LRU 驱逐（基于字节权重或自定义 Weigher）
- 支持条目 TTL（过期机制）与异步刷新（Refresh）
- 单飞（golang.org/x/sync/singleflight）避免重复加载
- 后台持久化（通过实现 `Persister` 接口）
- 可配置的并发后台任务池

快速开始

1. 安装／构建

在项目根目录执行：

- 构建：
  go build ./...

- 运行示例：
  go run ./examples

2. 使用示例

```go
c := cache.NewCache(cache.CacheOptions{
    DefaultTTL:    10 * time.Second,
    EmptyTTL:      2 * time.Second,
    RefreshFactor: 0.3,
    ShardCount:    8,
    TotalMaxBytes: 1 << 20,
})

// 带 context 的加载器
loader := func(ctx context.Context) (interface{}, time.Duration, error) {
    // 从 DB / 网络加载
    return "value", 5 * time.Second, nil
}

val, err := c.GetOrLoadCtx(context.Background(), "key-1", loader)
```

核心 API 概览（位于 `cache` 包）

- `NewCache(opt CacheOptions) *Cache`：创建缓存
- `CacheOptions`：可配置 DefaultTTL、EmptyTTL、RefreshFactor、ShardCount、TotalMaxBytes、BackgroundJobs、Weigher、Persister
- `GetOrLoadCtx(ctx, key, loader)`：尝试读取，缺失时由 loader 加载（支持 singleflight）
- `Get(key)`、`SetWithTTL(key, value, ttl)`、`Delete(key)`、`Purge()`
- `ShardCount()`、`ShardItems(index)`：用于观察分片信息
- `Persister` 接口：实现 `Save(key, value) error`、`Load(key) (interface{}, bool)` 可做持久化

示例与测试

- 查看 `examples/main.go` 了解常见用法
- 运行 `test/main.go` 做并发性能测试

贡献

欢迎提交 Issue / PR。建议先打开一个 Issue 讨论设计再提交大改动。

