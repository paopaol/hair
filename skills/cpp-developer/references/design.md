# C++ 设计与输出模板

## 架构与设计原则

1. **接口隔离**：模块间通过纯虚基类通信，禁止循环依赖。
2. **工厂模式**：构造函数禁止可能失败的逻辑，提供静态 `Create()` 工厂方法。
3. **组合优于继承**：优先组合功能对象构建逻辑。
4. **Qt 特例**：智能指针销毁优先 `deleteLater()`。

## 输出模板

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