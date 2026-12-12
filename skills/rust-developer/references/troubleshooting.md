# Rust 常见错误与修复

排查编译、借用检查或运行问题时按下表核对；审查代码时也用它逐项扫描。

| 错误 | 修复 |
|------|------|
| `unwrap()` 处理用户输入 | 改用 `?` 或 `ok_or_else()` |
| 不必要的 `clone()` | 重构所有权，传递引用 |
| `Arc<Mutex<>>` 滥用 | 考虑消息传递（channel）或 `Arc<Atomic*>` |
| 嵌套 match 超过 3 层 | 提取辅助函数或用 `?` 扁平化 |
| Builder 缺少必填字段校验 | `build()` 返回 `Result`，用 `ok_or` 校验 |
| unsafe 块无 SAFETY 注释 | 添加 `// SAFETY: ...` 说明为何安全 |
| 循环中重复分配 | 提升到循环外或使用 `with_capacity` |