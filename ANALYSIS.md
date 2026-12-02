# 逆向分析笔记

目标：`GameViewer.exe` 4.45.0.4318（PE32+ x64，73,768,952 字节，镜像基址 `0x140000000`）。

## 1. 强制更新的判定点

用 Frida hook `QLabel::setText(QString const&)` 抓到弹窗文案与调用栈：

```
LABEL: 有新的版本发布        BT: GameViewer.exe+0x66fc5d | ... | GameViewer.exe+0x304456 | GameViewer.exe+0x21531b
LABEL: 请更新到新版本 4.48.4  BT: GameViewer.exe+0x670982 | GameViewer.exe+0xd111c9 | ...
```

顺栈回到参数处理函数（RVA `0x215070`），其中有一段把当前参数项与字符串 `UpdateForce` 比较：

```asm
0x1402151cb  lea rcx, [rip+...]      ; "UpdateForce"
0x1402151d2  call strlen
0x140215203  call memcmp
0x140215208  test eax, eax
0x14021520a  sete sil                ; sil = (key == "UpdateForce")
...
0x14021530a  test sil, sil
0x14021530d  je   0x140215320       ; 非强制分支
0x14021530f  mov  rcx, [rcx+0xa0]
0x140215316  call 0x1400b0c6c       ; 弹出强制更新页（只有 重启软件 / 关闭应用）
```

**补丁 A**：`0x14021530d` 的条件跳转改为无条件跳转。

```
文件偏移 0x21470D: 74 11 -> EB 11
```

## 2. 闲时静默升级的执行点

字符串 `idle_upgrade_check` 的引用位于函数 `0x81E780`，其尾部：

```asm
0x14081e898  test al, al
0x14081e89a  je   0x14081e8f4      ; 条件不满足则跳过
0x14081e89c  call 0x141c760f7      ; 取时间戳
0x14081e8a6  call [rax+0x20]       ; 接口方法
0x14081e8b2  call 0x14081e9a0      ; 构造升级候选
0x14081e8d1  call 0x14081eb80      ; 判断是否执行
0x14081e8d6  test al, al
0x14081e8d8  je   0x14081e8e7
0x14081e8da  lea  rdx, [rbp+0x70]
0x14081e8de  mov  rcx, rdi
0x14081e8e1  call 0x14006e001      ; -> 0x14081ec50 空闲升级执行体
```

**补丁 B**：`0x14081e8d8` 的条件跳转改为无条件跳转，执行体不再被调用。

```
文件偏移 0x81DCD8: 74 0D -> EB 0D
```

## 3. 物理兜底

日志 `install-*.log` 显示安装动作以 `/S /mode=5 /targetversion=...` 静默执行，安装包落在 `Download` 目录。
因此额外加两层：

- `bin\Upgrade.exe` 改名为 `Upgrade.exe.off`（升级器无法启动）。
- `Download` 目录添加 `Everyone` 拒绝写入 ACE（升级包无法落地）。

两者实测均不影响客户端启动与主界面。

## 4. 定位方法

精确签名（同构建稳定）：

```
A: 40 84 F6 74 11 48 8B 89     (test sil,sil ; je ; mov rcx,[rcx+..])
B: 84 C0 74 0D 48 8D 55 70 48 8B CF   (test al,al ; je ; lea rdx,[rbp+..] ; mov rcx,rdi)
```

启发式回退：

- A：找到 `UpdateForce` 字符串的 RVA → 在 `.text` 中查找指向它的 RIP 相对 `lea` → 向后 0x300 字节内找 `test r8b,r8b / je / mov rcx,[rcx+..]` 模式。
- B：找到 `idle_upgrade_check` 字符串的引用位置 → 在其前后区间内找 `84 C0 74` 且后接 `48 8D 55 ..` 与 `48 8B CF` 的序列。

RVA 与文件偏移换算（该构建）：`.text` 段 `VirtualAddress=0x1000`、`PointerToRawData=0x400`。

## 5. 已验证事实

- 只改 `.rdata` 版本常量（`4.45.0.4318` → 任意值）会让客户端启动 1~2 秒后自退，说明存在版本一致性校验，版本伪装不可行。
- 补丁 A/B 应用后：客户端冷启动正常，主界面可用，20+ 分钟监控无下载、无 `Upgrade` 进程、主 exe 未变。
- 补丁 B 与物理兜底叠加后仍正常启动。