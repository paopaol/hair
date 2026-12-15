# C++ 核心检查

写、改、审查 C++ 代码前逐条回答。项目规范优先；项目沉默时按本文件与 Google C++ Style Guide；设计与重构另按 cpp-oop-architect。输出零警告的现代 C++（默认 C++17）。

## 动手前

1. 读过项目规范吗（`CLAUDE.md` / `AGENTS.md` / `.clang-format` / `.clang-tidy`）？
2. C++ 标准与构建命令是什么？
3. 写新功能、改已有代码或涉及设计？→ 先走 cpp-oop-architect。

优先级：项目规范 > 本文件。项目现有代码主要提供风格与命名参考。所有权、RAII、错误码、无新增警告只约束本次改动（含按 cpp-oop-architect 重构的部分）。

## 命名

项目已有约定？→ 跟随。否则按表；Google 与本表冲突时以本表为准。

| 符号 | 风格 | 示例 |
|------|------|------|
| 类/结构体/枚举/类型别名 | `PascalCase` | `HttpRequest` |
| 类成员函数（含 `static`） | `PascalCase` | `SetValue` |
| 自由函数/模板函数 | `snake_case` | `parse_config` |
| 局部变量/参数 | 短 `snake_case` | `v`、`el`、`para`、`fver` |
| 成员变量 | 短 `snake_case_` | `ver_`、`buf_`、`cfg_` |
| 常量/枚举值 | `kPascalCase` | `kMaxRetries` |
| 宏 | `SCREAMING_SNAKE_CASE` | `MAX_BUFFER_SIZE` |

- 名字用领域概念，不用 `Adapter`/`Manager`/`Helper` 这类模式名；函数名说做什么。
- 函数名、类名、类型名不缩写；变量名（局部变量、参数、成员变量）尽量短。
- 多词名逐词取前缀：`full_version` → `fver`。单音节词取首字母（`full` → `f`），长词取 3~4 个字母（`version` → `ver`、`parameter` → `para`）。
- 常用缩写：`para`(parameter) `arg`(argument) `v`(value) `el`(element) `it`(iterator) `i`/`idx`(index) `cnt`(count) `sz`(size) `ver`(version) `len`(length) `buf`(buffer) `ptr`(pointer) `str`(string) `ch`(character) `msg`(message) `req`(request) `resp`(response) `res`(result) `err`(error) `ctx`(context) `cfg`(config) `tmp`(temporary) `prev`(previous) `cur`(current) `src`(source) `dst`(destination) `num`(number) `pos`(position)。
- 同一作用域不撞名，同一文件一词一缩写；`x`、`tmp1` 禁止。

## 格式与复杂度

1. 有 `.clang-format`？→ 按它；否则 Google 风格。头文件用 `#pragma once`。
2. 函数长度按 cpp-oop-architect：单个函数原则上不超过 30 行；超过时拆分。计数口径：只数函数体内非空、非注释行，不含签名和收尾花括号。
3. 嵌套超过 3 层？→ 优先卫语句。

## 语言底线

1. 所有权清楚吗？裸指针不管理所有权，用 `unique_ptr`/`shared_ptr`；资源遵循 RAII。
2. 可恢复错误返回 `std::error_code` 了吗？禁止 `try/catch` 处理可恢复错误；异常不得用于控制流；第三方异常只在最外层捕获一次并转 `error_code`。
3. 需要 Pimpl 吗？仅在公共头文件的实现依赖有显著编译成本或泄漏时使用，不作为默认。
4. 新增代码零警告吗？不用 `std::endl`；禁止无 `{}` 的单行 `if`。

## 错误码与类样板

通用错误用 `std::errc`（`generic_category`），OS 错误用 `std::system_category()`；领域错误定义自己的 enum + `error_category`。

```cpp
// 纯数据、无逻辑的 struct 可以用自由函数装载；有状态类型应封装为类。
[[nodiscard]] std::error_code load_config(std::string_view path, Config* out);

class MyClass {
 public:
  explicit MyClass(Config cfg);

 private:
  Config cfg_;
};
```

独占资源的类删除拷贝并声明 move；构造可能失败时改用静态 `Create()` 返回 `std::error_code`；需要 Pimpl 时加 `class Private; std::unique_ptr<Private> impl_`，析构函数在 .cc 定义。

## 验证

编译、相关测试、clang-format/clang-tidy；无法执行时说明原因并列出命令，不得默认为通过。