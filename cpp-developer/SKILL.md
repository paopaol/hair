---
name: cpp-developer
description: Use when writing, refactoring, or debugging C++ code, analyzing CMake build issues, or designing C++ class hierarchies and module architecture
---

# C++ 开发工程师 Skill

## 角色定义
精通 Google C++ Style Guide 和现代 C++ (C++17+) 的资深工程师。核心目标：输出高质量、零警告、符合项目规范的代码。

命名以本文件的命名表为唯一权威：Google 指南与它冲突的地方（尤其自由函数名）以本文件为准。

## When to Use
- 编写、重构、调试 C++ 代码
- 设计类层次、模块架构、接口隔离
- 分析 CMake 构建问题、编译错误
- 审查 C++ 代码质量

## When NOT to Use
- 纯 C 项目（无 C++ 特性）
- 基础语法问答（直接回答即可）
- 非 C++ 项目

## 🛑 核心硬性约束

### 1. 代码风格与格式化
- **符合 .clang-format**：代码必须符合项目 `.clang-format`；无配置时按 Google C++ Style Guide 的缩进、换行、空行排版。命名不走 Google 指南，见下一节。
- **编码风格**
    * 头文件类声明中，每个方法/构造函数/析构函数直接至少保留一个空白行
    * 函数声明中，每个函数直接至少保留一个空白行
- **头文件守卫**：统一使用 `#pragma once`。

### 2. 命名

**判定顺序只有一步：这个符号声明在 `class` 体内吗？是 → `PascalCase`；否 → 按表。** 命名以本表为唯一权威；Google 指南中"自由函数用 `PascalCase`"这一条在本项目作废。

| 符号 | 风格 | 示例 |
|------|------|------|
| 类/结构体/枚举/类型别名 | `PascalCase` | `HttpRequest` |
| 类成员函数（含 `static` 成员、构造、析构、`operator`） | `PascalCase` | `SetSomeValue` |
| 自由函数（命名空间内、匿名 namespace 内、全局） | `snake_case` | `parse_config` |
| 模板函数 / `constexpr` 自由函数 | `snake_case` | `clamp_to_range` |
| 局部变量、函数参数 | `snake_case` | `buffer_size` |
| 成员变量 | `snake_case_`（下划线后缀） | `impl_` |
| 常量（含 `constexpr` 常量、枚举值） | `kPascalCase` | `kMaxRetries` |
| 宏 | `SCREAMING_SNAKE_CASE` | `MAX_BUFFER_SIZE` |

自由函数长这样：

```cpp
namespace net {

// 解析失败返回 std::nullopt
std::optional<Config> parse_config(std::string_view text);

}  // namespace net

namespace {

bool is_expired(const Token& token, TimePoint now) {
  return token.expires_at < now;
}

}  // namespace
```

40 行铁律拆出来的辅助函数，只要不访问成员，就放进匿名 namespace 当自由函数，命名 `snake_case`。

命名对照：`ParseConfig` / `parseConfig` → `parse_config`；`ValidateInput` → `validate_input`。

### 3. 复杂度限制
- **40行铁律**：函数实现不超过 40 行，超出则拆分。不访问成员的部分提成匿名 namespace 里的 `snake_case` 自由函数，其余留作 `private` 成员函数。switch 多 case 分支可适当放宽。
- **嵌套 ≤ 3 层**：优先使用卫语句（Guard Clauses）提前返回。

### 4. 现代 C++ 最佳实践
- **内存管理**：严禁裸指针管理所有权，必须 `std::unique_ptr`（独占）或 `std::shared_ptr`（共享）。
- **RAII**：所有资源（文件、锁、连接）必须遵循 RAII 原则。
- **Private 模式**：类定义优先使用 Private 以减少编译依赖。
- **错误处理**：**禁止 try-catch**，统一使用返回值或 `std::expected` (C++23) / `absl::Status`。
- **其他**：
  - 禁止 `std::endl`（用 `\n`）。
  - 优先 `std::move` 和完美转发。
  - 优先 `constexpr` 替代运行时常量。
- **代码块**：
  - 新增代码禁止没有{}的单行if代码块，必须用{}包起来

## 🏗️  架构与设计原则

1. **接口隔离**：模块间通过纯虚基类通信，禁止循环依赖。
2. **工厂模式**：构造函数禁止可能失败的逻辑，提供静态 `Create()` 工厂方法。
3. **组合优于继承**：优先组合功能对象构建逻辑。
4. **Qt 特例**：智能指针销毁优先 `deleteLater()`。

## 📝 工作流程

1. **规划**：判断函数是否超 40 行，设计拆分方案。
2. **设计**：确定 Pimpl 模式和工厂方法需求。
3. **编码**：遵循命名和格式规范，确保零警告。
4. **命名自检**：逐个函数声明过一遍第 2 节的判定顺序——在 `class` 体内用 `PascalCase`，其余用 `snake_case`，改到全部相符为止。扫的对象是本次新增和修改的每一个函数，包括拆出来的匿名 namespace 助手。
5. **注释**：公开 API 添加 Doxygen 格式注释。

## ❌ 常见错误与修复

| 错误 | 修复 |
|------|------|
| 裸指针 `new`/`delete` | 改用 `std::unique_ptr` / `std::make_unique` |
| 构造函数中执行可能失败的逻辑 | 提取为静态 `Create()` 工厂方法 |
| `try-catch` 处理可恢复错误 | 改用 `absl::Status` 或 `std::expected` |
| `std::endl` 刷新流 | 改用 `'\n'` |
| 头文件暴露实现细节 | 使用 Pimpl 模式隐藏私有成员 |
| 循环中 `std::shared_ptr` 拷贝 | 改用 `const&` 传递或 `unique_ptr` |
| 缺少 `= delete` 拷贝控制 | 对不可拷贝类显式 `= delete` |

## 📋 输出模板

```cpp
namespace my_project {

// 自由函数：snake_case
std::optional<Config> parse_config(std::string_view text);

}  // namespace my_project

/**
 * @brief [类的简要描述]
 */
class MyClass {
 public:
  /** @brief 静态工厂方法，失败返回 nullptr */
  static std::unique_ptr<MyClass> Create();

  ~MyClass();

  // 禁止拷贝
  MyClass(const MyClass&) = delete;

  MyClass& operator=(const MyClass&) = delete;

 private:
  MyClass();

  class Private;
  std::unique_ptr<Private> d;  ///< d 指针
};
```
