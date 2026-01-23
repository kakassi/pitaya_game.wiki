# 1  Application.runInBackground

            Application.runInBackground = true;//设置后台运行

   Unity 程序在“失去焦点 / 切到后台”时，仍然继续执行 Update、计时器、网络、逻辑代码。

   不加这句的话，默认是会“基本暂停”的。
````csharp
默认行为（不设置 or false）

当你的程序：

窗口失去焦点（Alt+Tab）

被最小化

桌面端切到别的程序

WebGL 切到别的标签页

Unity 会发生这些事👇

❌ 大概率会：

Update() 不再执行

Time.deltaTime 变成 0 或非常不稳定

协程、动画基本停住

网络心跳 / 定时逻辑暂停

👉 看起来就像“游戏暂停了”

设置为 true 之后会发生什么
Application.runInBackground = true;

✅ Unity 会继续：

Update / LateUpdate / FixedUpdate

协程 StartCoroutine

定时器、Tick、逻辑帧

网络通信（心跳、收包、发包）

服务器 / 工具型程序逻辑

哪怕：

窗口在后台

程序最小化

用户正在看别的软件

````
# 2 DontDestroyOnLoad
略

# 3 LogKit
略
## 3.1 context
    public static void Log(object message, Object context)
    {
        unityLogger.Log(LogType.Log, message, context);
    }
显示出上下文用的 可以传入一个.. 

context = 这条日志“关联的 Unity 对象”
告诉 Unity Console： “这条日志是跟哪个 Object 有关的”

# 4 ForceAOTCompilation

强制 AOT 编译器“看到”这些类型 / 泛型 / 方法

什么是AOT？

JIT | Just-In-Time | 运行时
AOT | Ahead-Of-Time | 构建时

IL2CPP 是 Unity 的 一个 AOT 实现方案
AOT 是思想
IL2CPP 是 Unity 的落地工具

让 AOT 编译器在构建期“实例化并生成”特定的 Dictionary<TKey, TValue> 组合代码
不写这段假代码，IL2CPP 会认为这些 Dictionary 根本不存在



另外 Dictionary 的源码 貌似其实可以读一读 但是现在就算了




# 5 IL2CPP

IL2CPP = Intermediate Language To C++

：Unity 把 C# 代码编译成 IL，然后再把 IL 翻译成 C++，最终再编译成机器码（native code）

Unity 本身支持两种脚本执行方式：

Mono（传统方式）

C# → IL → JIT（Just-In-Time 编译）

在运行时动态生成机器码

优点：热更方便，泛型、反射灵活

缺点：iOS/某些平台不允许 JIT，GC 压力大

IL2CPP（现代方案）

C# → IL → C++ → 机器码（提前编译）

优点：

支持 iOS、主机、WebGL 等平台

性能更高（本地代码执行）

GC 更可控

缺点：

泛型/反射/热更受限制

编译时间长

出问题调试比 Mono 麻烦

IL2CPP 的工作流程

C# 脚本 (.cs)
      ↓ 编译
C# 编译器 → IL (.dll)
      ↓ IL2CPP
IL → C++ 源码
      ↓ C++ 编译器（MSVC / Clang / GCC）
生成最终机器码（.exe / .apk / .ipa）

 
特性      | Mono | IL2CPP
--        | --   | --
编译方式  | JIT | AOT
运行时生成代码 | 可以 | 不可以
泛型 | 动态 | 必须提前“露面”
调试 | 容易 | 难（先生成 C++ 再调）

# 6 UniTask
UniTask 是一个为 Unity 专门设计的“超轻量 async/await 任务库”

这个我还不是特别特别能理解 先过去吧

之后用到再说

# 7 经过一个

