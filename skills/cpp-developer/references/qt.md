# Qt 专项

只在任务涉及 Qt 时读取；通用规则仍以 [core.md](core.md) 为准，项目已有 Qt 约定时优先项目。

## 生命周期

- 有 parent 的 QObject 不用 `unique_ptr` 管；无 parent 且需要 RAII 才用 `unique_ptr`；生命周期不确定的非拥有指针用 `QPointer`。
- 析构函数里不 `deleteLater()` 子对象；跨线程销毁用 `QMetaObject::invokeMethod(obj, "deleteLater", Qt::QueuedConnection)`。

## 信号槽

- 新代码用 `&Class::signal`；lambda 连接必须带 context 对象。
- 跨线程默认 `AutoConnection` 已排队；只有同线程也要求异步时才显式 `Qt::QueuedConnection`。队列连接的自定义参数按项目 Qt 版本注册。

## 其它

- `Q_OBJECT` 需要 AUTOMOC；`.ui`/`.qrc` 另需 AUTOUIC/AUTORCC。
- Qt 类/信号槽用 camelCase；纯领域类按 core 命名表。
- QString 与 std 字符串显式转换；`toStdString()` 返回值不要存引用。