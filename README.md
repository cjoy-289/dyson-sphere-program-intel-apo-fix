# 《戴森球计划》启动闪退排查指南（Intel APO）

如果你从 Steam 启动《戴森球计划》后，等了十几秒就闪退，连主菜单都没看到，可以先检查 **英特尔应用优化器（Intel Application Optimization，简称 APO）**。

在一台搭载 Core Ultra 7 265K 的电脑上，**只把 `Dyson Sphere Program` 这一行从 `On` 改为 `Off`**，游戏就能正常进入主菜单。其他游戏的设置保持不变。

<details>
<summary>English · Quick fix for a crash on startup</summary>

If the Steam version of Dyson Sphere Program closes before the main menu, check whether Intel Application Optimization (APO) is enabled for the game.

1. Exit the game and open **Intel Application Optimization** from the Windows Start menu.
2. Find **Dyson Sphere Program** in the application list. On the tested PC it appeared under Advanced Mode applications.
3. Change **only this game** from **On** to **Off**. Leave the global switch and other games unchanged.
4. Relaunch from Steam. On first launch, select a language and check that the main menu loads.

This worked on one Windows 11 PC with a Core Ultra 7 265K and game version `0.10.35.29659`. The error code `0xc0000005` alone does not identify the cause. If the change has no effect, restore the original setting and follow the [developer’s troubleshooting guide](https://steamcommunity.com/app/1366540/discussions/0/599660572366186387/).

</details>

## 只关闭这款游戏的优化

1. **退出游戏。** 等 Steam 库里的按钮恢复为「开始游戏」。
2. 打开 Windows 开始菜单，搜索 **Intel Application Optimization** 或 **英特尔应用优化器**。
3. 在应用列表中找到 **Dyson Sphere Program**。本次它位于「高级模式应用程序」分组，往下滚动即可看到。
4. 如果这一行显示 `On`，将它切换为 **`Off`**。若弹出「更改需要重新启动程序」，点「好的」。不用点顶部的全局开关或「全部开/关」。只关掉一款游戏后，「全部开/关」可能会自动显示为一条横线。
5. 从 Steam 重新启动游戏。首次启动时先选择语言，等到出现「新游戏」「载入存档」「设置」等菜单项，就通过了这次出错的启动阶段。

**想恢复原设置？** 退出游戏，把同一行切回原来的状态，再启动游戏即可。整个操作无需删除存档、替换 DLL 或修改 BIOS。

**找不到这个开关？** 如果电脑上没有 APO 控制面板、列表里没有这款游戏，或该项已经关闭，请直接看下方的「仍然闪退怎么办」。无需为了这次排查特意开启高级模式或安装优化器。

## 这次如何定位到 APO

实测环境为 Windows 11、Intel Core Ultra 7 265K、Steam 版《戴森球计划》`0.10.35.29659`。此前试过窗口模式、切换安装盘和重新安装，游戏仍在同一阶段退出。

| 检查项 | 该游戏的 APO 开启时 | 关闭后 |
| --- | --- | --- |
| 启动期间游戏进程可用的逻辑处理器 | 一度从 20 个降到 8 个 | 观察期间保持 20 个 |
| CPU 检测 | 崩溃现场反复出现 `CpuTopology` 和 `CpuPhysicalCore` 相关调用 | 日志显示 `CpuTopology 获取成功` |
| Steam 启动结果 | 进入主菜单前闪退 | 完成成就同步，进入简体中文主菜单 |

Windows 事件查看器记录的出错程序是 `DSPGAME.exe`，故障模块是 `ntdll.dll`，异常代码为 `0xc0000005`。这个代码表示内存访问冲突。单凭它无法确定故障原因，也不能据此判断系统 DLL 损坏。[Microsoft 对该异常的说明](https://learn.microsoft.com/en-us/shows/inside/c0000005)

<details>
<summary>技术细节 · 为什么 CPU 数量不一致会导致闪退？</summary>

这台电脑的 Intel 应用兼容性配置包含 `DSPGAME.exe` 和混合架构处理器数量兼容规则 `ProcessorCountLieForHybridCPU`。关闭该游戏的 APO 开关后，配置中不再出现 `DSPGAME.exe`。

游戏进程的 CPU 亲和性掩码决定了它可以在哪些逻辑处理器上运行。排查时，掩码曾从 `0xFFFFF`（20 个）变成 `0xC03C3`（8 个）。这是进程可用范围的变化，Windows 始终识别到 20 个逻辑处理器。

在这个游戏版本中，CPU 检测会比对两种方式得到的处理器数量。若两者不一致，生成错误提示时又会查询尚未初始化完成的处理器数量，进而再次触发检测。崩溃时的线程栈中，同一组调用重复了约 950 次。

结合调用栈、处理器可用范围和关闭单项优化后的结果，最符合本次现象的解释是 APO 兼容性设置触发了游戏 CPU 检测中的递归。这个结论来自单机排查，尚未在其他处理器或游戏版本上验证。

</details>

## 仍然闪退怎么办

若关闭该项后仍然闪退，可以先恢复原设置，再保存以下线索。

1. **保留游戏日志。** 下次启动可能覆盖 `Player.log`。先把下面的路径粘贴到资源管理器地址栏，复制其中的 `Player.log` 到别处备份。

   ```text
   %USERPROFILE%\AppData\LocalLow\Youthcat Studio\Dyson Sphere Program
   ```

2. **核对 Windows 报错。** 打开「事件查看器 → Windows 日志 → 应用程序」，按闪退时间查找包含 `DSPGAME.exe` 的事件，记下异常代码和故障模块。
3. **反馈时附上必要信息。** 说明 CPU 型号、游戏版本、是否使用 MOD、在哪一步退出，以及切换 APO 前后的结果。公开发帖前遮住用户名、账号 ID 和本机路径，避免上传完整内存转储。

## 参考资料

- [Intel 应用优化概述](https://www.intel.cn/content/www/cn/zh/support/articles/000095419/processors.html)介绍了按单个应用关闭优化的方式。
- [Intel 支持的游戏列表](https://www.intel.com/content/www/us/en/support/articles/000098266/graphics.html)收录了 Dyson Sphere Program。
- [《戴森球计划》开发组的常见问题及故障排查指南](https://steamcommunity.com/app/1366540/discussions/0/599660572366182373/?l=schinese)说明了日志位置和反馈方法。
