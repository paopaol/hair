# Qt 检查

涉及 Qt 时读本文件；通用规则以 [core.md](core.md) 为准，项目已有约定优先。

## 生命周期

1. 有 parent 的 QObject 用 `unique_ptr` 管了吗？→ 不要，parent 负责销毁。
2. 无 parent 且需要 RAII？→ `unique_ptr`。
3. 生命周期不确定的非拥有指针？→ `QPointer`。
4. 在析构函数里 `deleteLater()` 子对象了吗？→ 不要；跨线程销毁用 `QMetaObject::invokeMethod(obj, "deleteLater", Qt::QueuedConnection)`。

## 信号槽

1. 新代码用 `&Class::signal` 了吗？lambda 连接带 context 对象了吗？
2. 跨线程用默认 `AutoConnection` 即可；只有同线程也要求异步时才显式 `Qt::QueuedConnection`。
3. 队列连接的自定义参数按项目 Qt 版本注册了吗？
4. 需要解耦调用方与被调用方时可用信号槽（对应 cpp-oop-architect 的依赖倒置）；通知/事件型解耦不必强行抽纯虚接口。

## 其它

1. `Q_OBJECT` 需要 AUTOMOC；`.ui`/`.qrc` 另需 AUTOUIC/AUTORCC。
2. Qt 类/信号槽用 camelCase；纯领域类按 core 命名表。
3. QString 与 std 字符串显式转换；`toStdString()` 返回值不要存引用。