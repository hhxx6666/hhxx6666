### hhxx6666

**Hardware test and experiment regression — turning one-off measurements and debugging into tests you can run again.**

If you work with hardware, firmware, or self-hosted infrastructure, the loop is familiar: grab a scope capture, reproduce a flaky failure, rehearse an upgrade once by hand — and repeat everything from scratch on the next change. These four small MIT-licensed tools chain together as **Capture → Align → Reduce → Rehearse**, each with an offline test suite and CI.

| Project | Stage & Role | Start here |
| --- | --- | --- |
| [RailTrace](https://github.com/hhxx6666/railtrace) | **Capture** · Power-sequencing regression tests on oscilloscope/simulation CSVs with self-contained HTML reports | [Run pass/fail examples](https://github.com/hhxx6666/railtrace#try-the-examples) · [Live report preview](https://hhxx6666.github.io/railtrace/) |
| [TraceLab CSV](https://github.com/hhxx6666/tracelab-csv) | **Align** · Browser-side trigger alignment, out-of-tolerance interval detection, and offline report export | [Open live tool](https://hhxx6666.github.io/tracelab-csv/) |
| [FaultReplay Agent](https://github.com/hhxx6666/faultreplay-agent) | **Reduce** · Shrink event logs within a replay budget and export a standalone `pytest` regression | [Run offline replay demo](https://github.com/hhxx6666/faultreplay-agent#verify-the-corridor-light-regression) |
| [Upgrade Rehearsal](https://github.com/hhxx6666/upgrade-rehearsal) | **Rehearse** · Verify Immich upgrades in isolated Docker Compose projects with SHA-256 original checks | [Read Docker integration report](https://github.com/hhxx6666/upgrade-rehearsal/blob/main/docs/docker-demo/report.md) |

Both waveform tools share the same measured Tektronix MDO3024 rising-edge pair — RailTrace checks threshold delays while TraceLab aligns on the 2.5 V rising edge and highlights out-of-tolerance windows, with source data, settings, and offline reports included: [RailTrace measured timing](https://github.com/hhxx6666/railtrace/blob/main/examples/scope-mdo3024/README.md) · [TraceLab measured comparison](https://github.com/hhxx6666/tracelab-csv/blob/main/samples/tektronix-mdo3024/README.md).

### Also just for fun

- [weiqi-ai](https://github.com/hhxx6666/weiqi-ai) — Zero-dependency browser Go (Weiqi) AI with live win-rate chart, teaching hints, SGF review, and optional KataGo bridge. [Play online](https://hhxx6666.github.io/weiqi-ai/)
- [glanceproof](https://github.com/hhxx6666/glanceproof) — Active vision workbench: request a new camera view when the first frame is insufficient and ground answers in bounding-box citations. [Open the offline demo](https://hhxx6666.github.io/glanceproof/)
- [touch-to-act](https://github.com/hhxx6666/touch-to-act) — Tactile probing simulation: distinguish hidden contents inside matched-weight opaque cups across probe budgets and planners.

---

### 中文简介

把一次性的实验和故障排查，变成可以反复跑的回归测试。

做过硬件或固件的人应该都熟悉这个场景：抓一次示波器波形、复现一次偶发故障、手动升级一次服务，验证完就结束了。下次改动，全部重来一遍。我写的这四个 MIT 工具串起来就是一条链：**采集 → 对齐 → 缩减 → 演练**，均附离线测试套件与 CI。

| 项目 | 做什么 | 从这里开始 |
| --- | --- | --- |
| [RailTrace](https://github.com/hhxx6666/railtrace) | **采集** · 用示波器或仿真 CSV 做电源上电时序回归，输出带波形与限值的 HTML 报告 | [跑通过与失败的波形样例](https://github.com/hhxx6666/railtrace#try-the-examples) · [在线报告预览](https://hhxx6666.github.io/railtrace/) |
| [TraceLab CSV](https://github.com/hhxx6666/tracelab-csv) | **对齐** · 在浏览器按触发事件对齐两次实验，定位超差区间并导出离线报告 | [打开在线工具，载入电机样例](https://hhxx6666.github.io/tracelab-csv/) |
| [FaultReplay Agent](https://github.com/hhxx6666/faultreplay-agent) | **缩减** · 在回放预算内缩减能复现同一断言失败的事件序列，导出 pytest 回归 | [运行离线回放示例](https://github.com/hhxx6666/faultreplay-agent#verify-the-corridor-light-regression) |
| [Upgrade Rehearsal](https://github.com/hhxx6666/upgrade-rehearsal) | **演练** · 在隔离的 Docker Compose 里验证 Immich 升级路径，按 SHA-256 校验选定原图 | [读一份真实的集成验证报告](https://github.com/hhxx6666/upgrade-rehearsal/blob/main/docs/docker-demo/report.md) |

用同一对 Tektronix 实测上升沿跑两个工具。RailTrace 检查阈值间的延时，TraceLab 按 2.5 V 上升沿对齐并标出超差区间。两个示例都附采样来源、完整设置和离线报告。[RailTrace 实测时序](https://github.com/hhxx6666/railtrace/blob/main/examples/scope-mdo3024/README.md) · [TraceLab 实测对比](https://github.com/hhxx6666/tracelab-csv/blob/main/samples/tektronix-mdo3024/README.md)

- [weiqi-ai](https://github.com/hhxx6666/weiqi-ai) — 浏览器里的围棋 AI，支持胜率估算、教学提示和 SGF 复盘。[在线试玩](https://hhxx6666.github.io/weiqi-ai/)
- [glanceproof](https://github.com/hhxx6666/glanceproof) — 主动视觉工作台：首帧证据不足时让相机换个角度，再把答案挂到支撑它的那一帧上。[打开离线演示](https://hhxx6666.github.io/glanceproof/)
- [touch-to-act](https://github.com/hhxx6666/touch-to-act) — 触觉试探实验：三只等重的不透明杯，靠试探判断里面什么在动，并对照不同的试探预算。

## Contact

Questions, corrections, or a capture/log that these tools cannot parse yet: **[2548130664@qq.com](mailto:2548130664@qq.com)**, or open an Issue in the relevant repository with a minimal sample.

有疑问、要纠错，或者有工具解析不了的采样与日志，都可以发邮件到 **[2548130664@qq.com](mailto:2548130664@qq.com)**；也可以在对应仓库开 Issue，附上能复现的最小样例。

<sub>Currently focused on making the four tooling repos above into things an engineer can adopt in five minutes. Issues, minimal sample files, and corrections are welcome in each repository's Issue tracker — especially from people who actually run bench measurements.</sub>
