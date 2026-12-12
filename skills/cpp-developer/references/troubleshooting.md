# C++ 常见错误与修复

排查编译、链接或运行问题时按下表核对；审查代码时也用它逐项扫描。

| 错误 | 修复 |
|------|------|
| 裸指针 `new`/`delete` | 改用 `std::unique_ptr` / `std::make_unique` |
| 构造函数中执行可能失败的逻辑 | 提取为静态 `Create()` 工厂方法 |
| `try-catch` 处理可恢复错误 | 改用 `absl::Status` 或 `std::expected` |
| `std::endl` 刷新流 | 改用 `'\n'` |
| 头文件暴露实现细节 | 使用 Pimpl 模式隐藏私有成员 |
| 循环中 `std::shared_ptr` 拷贝 | 改用 `const&` 传递或 `unique_ptr` |
| 缺少 `= delete` 拷贝控制 | 对不可拷贝类显式 `= delete` |