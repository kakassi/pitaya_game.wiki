1  Application.runInBackground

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