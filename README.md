# uu-remote-patch

去掉网易 UU 远程（GameViewer）的**强制更新弹窗**，并阻断**闲时静默升级**。仅修改本地客户端二进制，不包含任何官方文件。

> 面向 4.45.0.4318 构建验证；脚本用字节特征 + 启发式定位，换构建通常也能找到。

## 背景

UU 远程有两套更新行为：

1. **强制更新弹窗** —— 启动时命中 `UpdateForce` 分支，弹出只有「重启软件 / 关闭应用」的拦截页，不更新就无法使用。
2. **静默升级** —— 设置项「自动更新（开启后会在电脑闲时自动更新，避免打扰）」默认开启，客户端会后台下载安装包并静默安装。

安装日志 `C:\ProgramData\Netease\GameViewer\log\install-*.log` 里的证据：

```
Start setup silent
Param: /S /mode=5 /targetversion=4.48.4.6020 /currentversion=4.48.1.5606 ...
```

所以只去掉弹窗并不够，升级仍会在后台发生。本脚本同时处理这两条路径。

## 补丁内容（4 层）

| 层 | 位置 | 改动 | 作用 |
|---|---|---|---|
| A | `bin\GameViewer.exe` 文件偏移 `0x21470D` | `74 11` → `EB 11` | `UpdateForce` 分支不再进入强制更新页 |
| B | `bin\GameViewer.exe` 文件偏移 `0x81DCD8` | `74 0D` → `EB 0D` | 闲时自动升级不再执行安装动作 |
| C | `bin\Upgrade.exe` | 改名为 `Upgrade.exe.off` | 升级器无法启动，安装包无法执行 |
| D | `Download` 目录 | 拒绝 `Everyone` 写入 | 升级包无法落地 |

A/B 的具体含义、定位方法与证据见 [ANALYSIS.md](ANALYSIS.md)。

## 使用

先右键托盘图标退出 UU 远程（`bin\GameViewer.exe` 不能被占用）。

```powershell
# 只报告会改哪里
powershell -ExecutionPolicy Bypass -File .\patch-uu-remote.ps1 -DryRun

# 应用全部四层
powershell -ExecutionPolicy Bypass -File .\patch-uu-remote.ps1

# 全部还原（exe / Upgrade.exe / Download 权限）
powershell -ExecutionPolicy Bypass -File .\patch-uu-remote.ps1 -Revert
```

参数：

| 参数 | 说明 |
|---|---|
| `-ExePath <path>` | 安装目录不在默认位置时显式指定 `bin\GameViewer.exe` |
| `-NoIdlePatch` | 只做 A（保留自动升级逻辑） |
| `-NoPhysical` | 只改 exe，不动 `Upgrade.exe` / `Download` |
| `-Heuristic` | 强制走启发式定位 |
| `-Quiet` | 减少输出 |

脚本会自动搜索安装路径（注册表卸载项 + 常见目录），找不到会明确报错，不会乱写；首次修改前自动备份为 `GameViewer.exe.bak-orig`。

## 卸载 / 升级

- 想恢复原样：`-Revert`。
- 想正常升级：先 `-Revert`，升级完再跑一次脚本（新构建会重新定位）。

## 注意

- 修改后的 exe 数字签名失效，不影响运行，但官方修复/安装工具可能提示文件被改动。
- 本项目只提供补丁脚本，不附带任何官方程序文件；请自行安装官方客户端后使用。
- 修改本地客户端属于个人使用范畴，请自行评估风险。

## 目录

```
patch-uu-remote.ps1   补丁 / 还原脚本（PowerShell 5.1+）
ANALYSIS.md           逆向分析与定位依据
```