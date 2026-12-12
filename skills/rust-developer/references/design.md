# Rust 设计与输出模板

## 架构与设计原则

0. **最小改动、简单优先**：不为模式而模式；新增抽象必须能说清它隔绝了什么变化。能用现有工具或组合解决的，不新增一层。
1. **Trait 隔离**：模块间通过小而专注的 Trait 通信，禁止循环依赖。
2. **Builder 模式**：复杂构造使用 Builder（手写或 `bon`），`new()` 中禁止可能失败的逻辑。
3. **Newtype 模式**：领域概念用 newtype 包装，增强类型安全。
4. **组合优于继承**：通过 struct 组合 + Trait 实现构建逻辑。

## 输出模板

```rust
pub struct MyStruct {
    inner: MyStructInner,
}

struct MyStructInner { /* 私有字段 */ }

impl MyStruct {
    pub fn builder() -> MyStructBuilder { /* ... */ }
}

pub struct MyStructBuilder { /* Option 字段 */ }

impl MyStructBuilder {
    pub fn build(self) -> Result<MyStruct, MyStructError> {
        // ok_or 校验必填字段 → ?
    }
}

#[derive(Debug, thiserror::Error)]
pub enum MyStructError {
    #[error("缺少必填字段: {0}")]
    MissingField(&'static str),
}
```
