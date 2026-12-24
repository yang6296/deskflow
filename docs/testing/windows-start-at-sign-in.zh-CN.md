# Deskflow · Windows 登录自启动版：测试记录

被测分支：`feat/windows-start-at-sign-in`，作者 `yang`，提交 `6f81a4f`。基线 `c702ee3`。测试环境为 Windows 11 x64，沿用原项目本地 MinGW 兼容构建目录，Release，GCC 16.2.0，Qt 6.12.1。

使用说明见 [Configuration.md：Windows 登录自启动](../Configuration.md#start-deskflow-at-windows-sign-in)。

## 开启与关闭

先从托盘退出旧版本，把新版 ZIP 解压到准备长期使用的目录，运行 `deskflow.exe`。在「编辑 → 首选项 → 常规」勾选「登录 Windows 时自动启动 Deskflow」并保存。该项默认关闭，只对操作它的 Windows 账户生效；两台电脑如都需要，请分别勾选。取消勾选并保存即可关闭。

启动项打开普通权限的 GUI，不在登录前运行，不修改服务或现有托盘设置。启动项指向当前这份 `deskflow.exe`；移动或删除便携目录前先取消勾选。如果旧目录已删除，在 `shell:startup` 检查并手动移除指向旧程序的 `Deskflow.lnk`，然后从新位置开启。若在 Windows「启动应用」里禁用了它，要在 Windows 中重新允许；本程序不会覆盖系统选择。

## 改动位置

- `src/lib/gui/LoginShortcut.*`：查找当前用户真正的 Windows 启动文件夹，从快捷方式本身读取状态，只创建或删除指向当前程序的 `Deskflow.lnk`。
- `src/lib/gui/dialogs/SettingsDialog.*`、`Diagnostic.cpp`：常规选项的加载、保存、取消、重置、恢复默认和清除设置；保存失败时保持对话框打开并提示原因。
- `translations/deskflow_*.ts` 与 `docs/Configuration.md`：补充六种非英语译文及使用说明；英语使用界面源文本。
- `src/unittests/gui/LoginShortcutTests.cpp`：用临时目录下的 Windows 快捷方式及真实 Qt 设置对话框验证行为。

## 自动化结果

| 测试组 | 通过 | 失败 | 跳过 |
|---|---:|---:|---:|
| ServerProxyTests | 5 | 0 | 0 |
| I18NTests | 19 | 0 | 0 |
| ClipboardTests | 15 | 0 | 0 |
| ClipboardChunksTests | 10 | 0 | 0 |
| LoginShortcutTests | 10 | 0 | 0 |
| MSWindowsDesksTests | 14 | 0 | 0 |
| ClientProxyTests | 17 | 0 | 0 |
| 合计（含各组的初始化和清理） | 90 | 0 | 0 |

新增的 8 个行为用例覆盖：中文及空格路径的启停和幂等性、保护其他安装与失效目标、保护损坏的同名文件、启动目录不可用、取消及重置、保存及恢复默认、外部删除后不会被无关设置还原、保存失败时提示且不提交。

## 便携包验证与边界

1. 校验 ZIP 的完整性，核对两个可执行文件及七份应用语言包与构建输出逐字节一致。在仅含 Windows 系统目录的 PATH 下，从其他工作目录运行包内 `deskflow.exe --version` 成功。核对六份编译后的非英语语言包包含新复选框和错误提示的译文。
2. 在临时目录调用与应用相同的快捷方式实现，由 Windows Shell 通过快捷方式无参数启动带有中文和空格路径的测试程序；该程序回报实际运行路径，与预期一致。另对包内真实 `deskflow.exe` 创建隔离快捷方式，通过 Windows Shell 读取并核对目标路径和空参数，关闭后快捷方式消失。
3. 没有注销、重启、安装系统服务或在当前账户的真实启动目录中开启此功能。尚未实测完整的注销再登录流程，也未验证 macOS/Linux 或原生 MSVC 构建。

本次本地验证的压缩包（不是先前发布的 v2 ZIP）：`Deskflow-Win11-x64-autostart.zip`（39,884,866 字节）
SHA-256：`865E268B3BA0DC568458C0BCAC610A3522A94449D04F33E7B8F9D25157B486EA`。
