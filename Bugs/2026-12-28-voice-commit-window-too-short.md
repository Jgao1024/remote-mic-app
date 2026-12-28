# 1.5 秒提交窗口仍会取消豆包输入法的未提交下划线文字

- 时间：2026-12-28
- 状态：候选修复；待真实遥控器与豆包输入法现场复测
- 影响范围：macOS 2.1.1 的「语音输入工具」+ Fn 软件语音键 + 自动切换目标来源 + 恢复原来源
- 功能点：软件语音键释放后的有界提交窗口

## 现场证据

- 用户 2026-12-28 反馈：说话后目标输入法显示带下划线的「正在整理」状态，很多时候不会变成真正的输入，按按钮后下划线消失；把目标 App 放在后台时还出现长按语音键无反应的情况。
- 本机 `~/Library/Logs/RemoteMic/runtime.log`（`2.1.1 build=565`）2026-12-28 03:10–03:14 UTC 的 7 次完整会话中，`ATVV STREAM START`、软件 Fn 按下/释放、`AUDIO DRAIN phase=completed result=normal`、`source_prepare result=selected` 全部成功，没有 `source_prepare_failed` 或 `ATVV STREAM rejected`。
- 每次释放都记录 `VOICE INPUT voice_key_release phase=scheduled mode=fn settle_ms=1500 delay_ms=1500`，约 1.5 s 后 `phase=settled` 并紧接 `source_restore mode=automatic result=selected`。例如 03:14:42.235 排定、03:14:43.805 落地、03:14:43.812 恢复；期间 03:14:43.157 用户按下 OK（映射为 Return）。
- 同一日志 2026-12-28 00:36、2026-12-27 13:16 的连续快速会话表明提交窗口在快速重启时仍会被新会话取消并重排，但每次释放后的窗口仍固定为 1.5 s。
- 历史证据：[2026-12-18 记录](./2026-12-18-auto-switch-restore-window-and-diagnostics.md)证明 300 ms 不足并调到 1.5 s；[2026-12-19 记录](./2026-12-19-rapid-voice-session-commit-window.md)修复了快速重启绕过窗口。目标工具的实际文字提交仍属于 `transcript_commit=unknown`、`diagnostic_boundary=transport_and_external_tool_unobservable`，日志不能观察下划线状态。

## 根因

1. [BridgeAppModel.swift](../Sources/RemoteMic/BridgeAppModel.swift) 的 `softwareVoiceKeyReleaseSettleMilliseconds` 固定为 1.5 s。
2. 豆包输入法松开 Fn 后仍进行「智能整理」，带下划线的组合文字可能超过 1.5 s 才提交；[PreferredInputSourceMonitor.swift](../Sources/RemoteMic/PreferredInputSourceMonitor.swift) 的 `restoreIfStillAppropriate` 通过 `TISSelectInputSource` 切回原来源，会取消目标输入法中未提交的组合文字，因此下划线消失、文字不落盘。
3. 用户在这段时间内按遥控器按钮（例如 OK → Return）同样会打断目标工具的组合态；这是目标工具侧行为，SayAll 不读取其私有状态也不代为注入提交键。

## 最小修复

- 在 [VoiceKeyMode.swift](../Sources/RemoteMic/VoiceKeyMode.swift) 的 `SoftwareVoiceKeyReleaseWindowPolicy` 中定义 `settleMilliseconds = 3_000`，`BridgeAppModel` 以该常量替代硬编码 1.5 s。
- 仅影响「自动切换过来源 + 开启恢复原来源 + 软件语音键释放」的会话；关闭恢复或没有切换时不等待，语音键按下启动延迟、音频排空与不 flush 边界均不变；新会话按下时立即取消旧窗口。
- 更新 `SettingsPageRegressionTests` 的接线断言与 `VoiceKeyModeTests` 策略回归，更新 `Testing/VoiceInputSettings.md`。

## 现场验证边界

- 自动化证明窗口常量与策略接线，不驱动真实系统输入源切换或豆包输入法文字提交。
- 待现场复测：在真实遥控器 + 豆包输入法「智能整理」场景下连续 10 次按住说话并松开，确认 `voice_key_release phase=scheduled ... settle_ms=3000` 后才 `source_restore`，且带下划线文字先正常上屏再恢复原输入法；若 3 s 后仍有未提交组合文字，可在设置中关闭「恢复原输入法」以避免切源取消组合态。
- 后台长按语音键无反应未在 SayAll 侧发现对应分支：日志中前后台使用同一条蓝牙 ATVV + 软件 Fn 路径，所有会话 `target_response=unknown`、外部工具状态不可观测；macOS 输入法通常要求前台存在有效可编辑文本客户端，目标 App 在后台时 Fn 可能不被豆包接受。此部分属于外部约束，未做代码改动。
