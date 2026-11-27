# desktop 3.1 Windows 侧三条精确命令（2026-11-27）

桌面 change 3.1 要求按**精确命令参数**执行并分平台记录通过/失败与版本。此前 Windows 在 2026-10-14 的回归（见 `docs/validation/2026-10-14-windows-normal-regression.md`）测试命令带了 `--concurrency=1`，不能作为 3.1 证据；Mac 侧已于 2026-10-15 按精确命令留证（见 `docs/validation/2026-10-15-desktop-3-1-mac-exact-commands.md`）。本记录补齐 **Windows 侧**。

## 执行事实

公开仓 `chuanchuan-open` `release/v0.1.0` @ `e976be1`（客户端 `0.1.0-dev.1+1`）。工作区除未跟踪目录 `tool/brand_icons/` 外无改动，本次未触碰该目录。SDK 经 `.local/media-sdk/package` junction 取自 `chuanchuan` `packages/share_hub_media_sdk`（`0.1.0-dev.1`，仓 HEAD `4c12ae3`，同为 `release/v0.1.0`）。管理仓 `chuan-agent` HEAD `75fa128`。机器：MAXHUB-LXXY（Windows）。代理环境变量在运行前已 unset。完整日志：管理仓工作区 `D:\code\chuan-agent\.local\desktop-3-1-windows-2026-11-27.log`（UTF-8）。

三条命令于 2026-11-27 09:35:37–09:37:03（Asia/Shanghai，UTC+8）在同一会话按下列顺序依次执行，退出码均为 0。Flutter 3.47.2 / Dart 3.13.2（`D:\code\chuan-agent\.tools\flutter`）。

| 命令（逐字） | 退出码 | 结果 |
| --- | --- | --- |
| `flutter analyze --no-pub` | 0 | 通过，`No issues found! (ran in 7.8s)`，墙时间 13.2s |
| `flutter test --no-pub` | 0 | 通过，`00:22 +386: All tests passed!`（386 通过、无跳过、无失败），墙时间 28.3s |
| `flutter build windows --debug --no-pub` | 0 | 通过，`Built build\windows\x64\runner\Debug\share_hub.exe`（Flutter 报 39.1s），墙时间 41.8s；产物 `D:\code\chuan-agent\repos\chuanchuan-open\build\windows\x64\runner\Debug\share_hub.exe`（1,745,408 字节，mtime 2026-11-27 09:37:02 Asia/Shanghai） |

版本：客户端 `0.1.0-dev.1+1`（pubspec），内部 SDK `0.1.0-dev.1`，Flutter 3.47.2 / Dart 3.13.2。

## 关于此前 C1090 失败的清理

2026-11-26 17:37–17:40（Asia/Shanghai）曾在同一 HEAD、同一三条精确命令下于本机执行：`analyze` 与 `test` 通过，但 `flutter build windows --debug --no-pub` 以退出码 1 失败，报 `error C1090: PDB API ...`，对象为 `flutter_webrtc.cc`，PDB 路径为 `build\windows\x64\plugins\flutter_webrtc\flutter_webrtc_plugin.dir\Debug\vc143.pdb`。

2026-11-27 重跑前：确认无 flutter / cmake / msbuild / cl / link 进程占用该 PDB。仅删除生成物目录 `build\windows\x64\plugins\flutter_webrtc`（其中含 2026-11-26 17:40:00 的损坏 PDB，3,608,576 字节）。未清空整个 `build\windows`，未改产品代码，未执行 `git reset` / `git clean`，未触碰未跟踪的 `tool/brand_icons/`。清理后重跑上述三条精确命令，C1090 未再出现，构建通过。

## 边界

- 本记录只覆盖 **Windows 侧**精确命令证据。2026-10-14 带 `--concurrency=1` 的测试跑法不是 3.1 证据，不以那次结果代替本记录。
- 本记录是构建/测试证据，不替代真实预览停止、权限撤回、后台与双机验收（desktop 3.2/6.1/7.x 仍待）。
- 本记录写就时尚未勾选 `tasks.md` 中的 desktop 3.1。
