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
## 配套本机升级助手（推荐）

「WOP 升级助手」是一个 Windows 本机小助手：填好游戏目录和升级包目录后，它会自动调用 `WtSynth.exe` 完成预演和原地升级，强制保留恢复点、不动存档。

新版 v1.0.1 已内置兼容性修复：如果你的 0.9.5 改过 `backend\ground_player_ai.py` 或 `backend\test_spawn_points.py`，导致 WtSynth 提示“缺少必需文件（2 个，20.19 KB）”，助手会在升级前自动备份原文件并替换成升级包目标版本，然后正常预演、升级，不需要手动折腾素材目录。

- 下载：[wop-upgrade-helper.zip](https://github.com/mjwlemon/wop-upgrade-pack/raw/main/wop-upgrade-helper.zip)（约 27 KB）
- 解压后双击 `启动升级助手.cmd`，按提示连接网页，先点「预演」再点「开始升级」。
- 运行需要电脑已安装 PowerShell 7+（`pwsh.exe`）；升级期间请退出游戏、保持 WtSynth 窗口可见。
