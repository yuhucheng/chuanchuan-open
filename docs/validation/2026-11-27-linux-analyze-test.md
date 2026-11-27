# Linux 第三机客户端与 SDK 分析/测试（2026-11-27）

Linux 机器 yhc-BQM5 已安装 Flutter 3.47.2（`/home/yhc/development/flutter`），桌面工具链经 `flutter doctor` 为绿，但 **未批准** 将 Linux 做成正式桌面宿主，因此未运行 `flutter create --platforms=linux`，也未执行 `flutter build linux`。本记录只把该机当作第三台 Dart 分析/测试机。

## 执行环境

- 工作区：`/home/yhc/code/chuan-agent`，分支 `release/v0.1.0`，与当时远端快进一致。
- 公开仓 HEAD `adaa700`（产品代码与 `853c94f` 相同，其后仅为文档）。
- SDK 仓 HEAD `4c12ae3`；客户端 `.local/media-sdk/package` 符号链接到 `repos/chuanchuan/packages/share_hub_media_sdk`。
- 版本：客户端 `0.1.0-dev.1+1`，SDK `0.1.0-dev.1`，公共媒体 API `0.8.0`，会话 API `0.1.0`，Flutter 3.47.2 / Dart 3.13.2。
- 运行前已 unset 代理环境变量。命令未附加额外标志。
- 时间：2026-11-27 15:21:11–15:23:06（Asia/Shanghai，UTC+8）。

## 结果

| 目录 | 命令 | 退出码 | 结果 |
| --- | --- | --- | --- |
| `repos/chuanchuan-open` | `flutter analyze --no-pub` | 0 | `No issues found!`（3.7s） |
| `repos/chuanchuan-open` | `flutter test --no-pub` | 0 | **385 通过、1 跳过、无失败**（约 18s） |
| `packages/share_hub_media_sdk` | `flutter analyze --no-pub` | 0 | `No issues found!`（7.0s） |
| `packages/share_hub_media_sdk` | `flutter test --no-pub` | 0 | **229 通过、30 跳过、无失败**（约 9s；跳过项为原生探针） |

## 边界

- 不能作为 Windows 或 macOS 构建证据，也不能勾选需要真实预览、权限、托盘/菜单栏或双机的任务。
- 30 个 SDK 跳过项是既有原生探针，与此前 Windows 记录一致，不当作本机原生 ABI 通过。
