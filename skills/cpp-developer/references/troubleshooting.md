# C++ 常见错误与修复

排查编译、链接或运行问题时核对；审查代码时也用它逐项扫描。

| 错误 | 修复 |
|------|------|
| 裸指针 `new`/`delete` | 改用 `std::unique_ptr` / `std::make_unique` |
| `try-catch` 处理可恢复错误 | 改为返回 `std::error_code`；第三方异常只允许在最外层捕获一次并转换 |
| 构造函数中执行可能失败的逻辑 | 仅在构造可能失败时用静态 `Create()`；简单失败用前置校验或错误码返回 |
| 循环中 `std::shared_ptr` 拷贝 | 改用 `const&` 传递或 `unique_ptr` |
| 缺少 `= delete` 拷贝控制 | 对不可拷贝类显式 `= delete` |