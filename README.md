# WOP 0.9.5 → 0.9.5+ 升级包

War Thunder Offline（WOP）离线版 0.9.5 升到 0.9.5+ 用的升级数据与工具。

## 下载

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [wop_0.9.5+_smaller.wtpack](../../releases/download/v0.9.5-plus/wop_0.9.5%2B_smaller.wtpack) | 364 MB | 升级数据包，用 WtSynth 载入执行升级 |
| [WtSynth.exe](../../releases/download/v0.9.5-plus/WtSynth.exe) | 3.4 MB | 升级工具（Windows） |
| [wop_0.9.5_2.61.0.11.sha256](../../releases/download/v0.9.5-plus/wop_0.9.5_2.61.0.11.sha256) | 1.6 MB | SHA-256 校验清单（13249 个文件） |

也可以直接到 [Releases](../../releases/tag/v0.9.5-plus) 页面下载全部附件。

> 说明：`.wtpack` 有 364 MB，超过 GitHub 普通仓库单文件 100 MB 上限，因此三个文件都作为 Release 附件存放。

## 使用

1. 先备份游戏目录和存档，并完全退出游戏。
2. 运行 `WtSynth.exe`，载入 `wop_0.9.5+_smaller.wtpack`，按提示执行升级。
3. 升级完成后如需校验，可用 `wop_0.9.5_2.61.0.11.sha256` 比对文件哈希。