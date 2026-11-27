# trusted 3.1 分析、测试与桌面 Debug 构建（2026-11-27）

可信连接 change 3.1 要求运行 `flutter analyze --no-pub`、`flutter test --no-pub` 和 Windows/macOS 对应 Debug 构建，并记录客户端、SDK 与公共 API 版本。本记录把已有的分平台精确命令证据与版本核对写在一处，并补充 Linux 作为第三台 Dart 分析/测试机的结果。不把 Linux 当作正式桌面宿主，也未执行 `flutter build linux`。

## 版本（当前 `release/v0.1.0` 源码，与下述构建所用代码一致）

| 组件 | 版本 |
| --- | --- |
| 产品 VERSION | `0.1.0` |
| 客户端 `share_hub_open` | `0.1.0-dev.1+1` |
| 内部 SDK `share_hub_media_sdk` | `0.1.0-dev.1` |
| 公共媒体 API `share_hub_media_api` | `0.8.0` |
| 会话 API `share_hub_session_api` | `0.1.0` |
| Flutter / Dart | 3.47.2 / 3.13.2 |

源码身份：公开仓产品代码停在 `853c94f`；其后 `e976be1`、`adaa700` 仅增加验证文档。SDK 仓 `4c12ae3`。客户端经 `.local/media-sdk/package` 源码链接使用该 SDK。

## 已有分平台精确命令证据

命令均按任务原文逐字执行，未附加 `--concurrency=1` 或其他额外标志。运行前已 unset 代理环境变量。

| 平台 | 执行提交 | 时间（Asia/Shanghai） | analyze | test | Debug 构建 | 记录 |
| --- | --- | --- | --- | --- | --- | --- |
| macOS（yuhc） | `853c94f` | 2026-10-15 | `No issues found!`（2.9s） | 385 通过、1 跳过、无失败 | `Built build/macos/Build/Products/Debug/Share Hub.app` | [Mac desktop 3.1](2026-10-15-desktop-3-1-mac-exact-commands.md) |
| Windows（MAXHUB-LXXY） | `e976be1` | 2026-11-27 09:35:37–09:37:03 | `No issues found!`（7.8s） | 386 通过、无跳过、无失败 | `Built build\windows\x64\runner\Debug\share_hub.exe` | [Windows desktop 3.1](2026-11-27-desktop-3-1-windows-exact-commands.md) |

Windows 测试数比 Mac 多 1、且无跳过，属于平台用例差异；两次运行的产品 Dart 代码与 `853c94f` 相同。

## 本轮补充（2026-11-27）

- Linux yhc-BQM5（`/home/yhc/code/chuan-agent`，HEAD 与上述相同）：`flutter analyze --no-pub` 无问题（3.7s）；`flutter test --no-pub` **385 通过、1 跳过、无失败**（约 18s）。详见 [Linux 分析与测试](2026-11-27-linux-analyze-test.md)。未构建 Linux 桌面。
- 管理仓 `npm run spec:validate`：22/22 通过（2026-11-27，Mac 工作区）。
- 试图在 Mac 上按同一三条命令重跑：`flutter analyze --no-pub` 仍通过（2.1s，无问题）。`flutter test --no-pub` 与 `flutter build macos --debug --no-pub` 失败，因为本机 Xcode 许可未同意：`xcodebuild -checkFirstLaunchStatus` 退出码 69，构建报 `You have not agreed to the Xcode license agreements`。测试失败表现为 `objective_c` hook 读 SDK 路径时 `Bad state: No element`。这不否定 2026-10-15 的 Mac 证据，但本轮无法在 Mac 上新鲜复跑 test/build。恢复需用户在 yuhc 上执行 `sudo xcodebuild -license`（必要时再打开一次 Xcode），然后重跑那两条命令。

## 边界

- 本记录覆盖 trusted 3.1 要求的分析、测试、两平台 Debug 构建和版本记录。不替代断公网双机、中继、信令阻断与取消（3.2），也不替代短断线恢复（7.3）或异网六码首次会合（8.4）。
- 8.4 仍受已知阻塞：Dart `HttpClient`/`SecureSocket` 对 `chuanchuan.xyz:8443`/`5349` TLS 握手被 RST。不得把 LAN 直连或已有授权恢复计为 8.4 通过。
