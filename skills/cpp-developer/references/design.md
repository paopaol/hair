# C++ 设计与输出模板

## 设计原则

1. **最小改动、简单优先**：不为模式而模式；新增抽象必须说清它隔绝了什么变化。
2. **接口隔离**：只在跨模块边界、需要运行时替换或测试替身时，用小而专注的纯虚接口；禁止循环依赖。
3. **工厂**：仅构造可能失败时提供静态 `Create()`；能直接构造就直接构造。
4. **组合优于继承**；Pimpl 仅在公共头文件的实现依赖有显著编译成本或泄漏时使用。

**拆分单位**：优先拆函数；多个操作共享状态/资源、围绕同一不变量或有独立生命周期时提取为类；无状态纯逻辑保持自由函数；新类必须维护不变量、封装资源/生命周期或被复用，否则不拆。

## 错误码

可恢复错误返回 `std::error_code`。通用错误用 `std::errc`（`generic_category`），OS 错误用 `std::system_category()`；领域错误定义自己的 enum + `error_category`。

```cpp
// 成功返回空 error_code，失败返回具体错误
[[nodiscard]] std::error_code load_config(std::string_view path, Config* out);
```

## 输出模板

```cpp
class MyClass {
 public:
  explicit MyClass(Config config);

 private:
  Config config_;
};
```

独占资源的类删除拷贝并声明 move；构造可能失败时改用静态 `Create()` 返回 `std::error_code`；需要 Pimpl 时加 `class Private; std::unique_ptr<Private> impl_`，析构函数在 .cc 定义。