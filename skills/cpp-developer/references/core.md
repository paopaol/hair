# C++ 核心约束与工作流程

写、改、审查任何 C++ 代码前先读本文件。项目规范优先；项目沉默时按本文件与 Google C++ Style Guide，输出零警告的现代 C++（默认 C++17）。

## 优先级

项目规范（`CLAUDE.md` / `AGENTS.md` / `.clang-format` / `.clang-tidy`）> 项目现有代码 > 本文件。底线（所有权、RAII、错误码、无新增警告）只约束本次改动，不顺手改写旧代码。

## 命名

项目已有约定按项目；否则按表。Google 与本表冲突时以本表为准。

| 符号 | 风格 | 示例 |
|------|------|------|
| 类/结构体/枚举/类型别名 | `PascalCase` | `HttpRequest` |
| 类成员函数（含 `static`） | `PascalCase` | `SetValue` |
| 自由函数/模板函数 | `snake_case` | `parse_config` |
| 局部变量/参数 | 短 `snake_case` | `v`、`el`、`para`、`fver` |
| 成员变量 | 短 `snake_case_` | `ver_`、`buf_`、`cfg_` |
| 常量/枚举值 | `kPascalCase` | `kMaxRetries` |
| 宏 | `SCREAMING_SNAKE_CASE` | `MAX_BUFFER_SIZE` |

名字用领域概念，不用 `Adapter`/`Manager`/`Helper` 这类模式名；函数名说做什么。函数名、类名、类型名不缩写，保持完整语义；变量名（局部变量、参数、成员变量）在语义不丢失的前提下尽量短。

### 变量名缩写

多词名逐词取前缀拼接：`full_version` → `fver`、`error_message` → `err_msg`。单音节词取首字母（`full` → `f`），长词取 3~4 个字母（`version` → `ver`、`parameter` → `para`）。常用缩写：`para`(parameter) `arg`(argument) `v`(value) `el`(element) `it`(iterator) `i`/`idx`(index) `cnt`(count) `sz`(size) `ver`(version) `len`(length) `buf`(buffer) `ptr`(pointer) `str`(string) `ch`(character) `msg`(message) `req`(request) `resp`(response) `res`(result) `err`(error) `ctx`(context) `cfg`(config) `tmp`(temporary) `prev`(previous) `cur`(current) `src`(source) `dst`(destination) `num`(number) `pos`(position)。

- 缩写要一眼可认：`para` 优于 `p`，`fver` 优于 `fv`。
- 列表中的单字母可直接用；列表外的词不要临时缩成单字母，除非作用域只有几行。
- 同一作用域不撞名，同一文件一词一缩写；`x`、`tmp1` 仍禁止。

## 格式与复杂度

- 有 `.clang-format` 按其格式化；无配置按 Google 风格。头文件统一 `#pragma once`。
- 函数超过 25 行检查职责、抽象层次和嵌套；超过 30 行复审，通过可保留；超过 40 行拆分或说明理由。嵌套 ≤ 3 层，优先卫语句。
- 计数口径：只数函数体内非空、非注释行，不含签名和收尾花括号；`switch` 多 case 可适当放宽。拆分出的函数必须有独立语义，不拆只复述实现的小函数。

## 语言底线

- 所有权：裸指针不管理所有权，用 `unique_ptr` / `shared_ptr`；所有资源遵循 RAII。
- 错误处理：可恢复错误返回 `std::error_code`（项目已有错误码类型则沿用）；禁止 `try/catch` 处理可恢复错误；异常不得用于控制流；第三方异常只在最外层捕获一次并转 `error_code`，注释说明。
- Pimpl：仅在公共头文件的实现依赖有显著编译成本或泄漏时使用，不作为默认。
- 禁止 `std::endl`；新增代码禁止无 `{}` 的单行 `if`。

## 工作流程

1. 读项目规范与构建命令，确认 C++ 标准。
2. 设计：默认直接构造、直接组合；构造可能失败才用静态 `Create()`；Pimpl 按上述条件。
3. 编码：遵守本文件，注释默认不写，新增代码零警告。
4. 验证：编译、相关测试、clang-format/clang-tidy；无法执行时说明原因并列出命令，不得默认为通过。