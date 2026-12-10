### hhxx6666

**Hardware test and experiment regression — turning one-off measurements and debugging into tests you can run again.**

If you work with hardware, firmware, or self-hosted infrastructure, the loop is familiar: grab a scope capture, reproduce a flaky failure, rehearse an upgrade once by hand — and repeat everything from scratch on the next change. These four MIT-licensed tools split into two lines — **waveform regression** and **fault replay** — each with an offline test suite and CI.

### Waveform regression

Turn one capture into a test, and compare two experiments against the same trigger.

| Project | What it does | Start here |
| --- | --- | --- |
| [RailTrace](https://github.com/hhxx6666/railtrace) | Power-sequencing regression tests on oscilloscope or simulation CSVs, with self-contained HTML reports | [Run pass/fail examples](https://github.com/hhxx6666/railtrace#try-the-examples) · [Live report preview](https://hhxx6666.github.io/railtrace/) |
| [TraceLab CSV](https://github.com/hhxx6666/tracelab-csv) | Trigger alignment in the browser, out-of-tolerance windows, and an offline report you can hand over | [Open live tool](https://hhxx6666.github.io/tracelab-csv/) |

Both share the same measured Tektronix MDO3024 rising-edge pair — RailTrace checks threshold delays while TraceLab aligns on the 2.5 V rising edge and highlights out-of-tolerance windows, with source data, settings, and offline reports included: [RailTrace measured timing](https://github.com/hhxx6666/railtrace/blob/main/examples/scope-mdo3024/README.md) · [TraceLab measured comparison](https://github.com/hhxx6666/tracelab-csv/blob/main/samples/tektronix-mdo3024/README.md).

### Fault replay

Shrink a failure down to its reproducer, then rehearse the risky change before it reaches production.

| Project | What it does | Start here |
| --- | --- | --- |
| [FaultReplay Agent](https://github.com/hhxx6666/faultreplay-agent) | Shrink an event log within a replay budget and export a standalone `pytest` regression | [Run offline replay demo](https://github.com/hhxx6666/faultreplay-agent#verify-the-corridor-light-regression) |
| [Upgrade Rehearsal](https://github.com/hhxx6666/upgrade-rehearsal) | Verify Immich upgrades in isolated Docker Compose projects with SHA-256 original checks | [Read Docker integration report](https://github.com/hhxx6666/upgrade-rehearsal/blob/main/docs/docker-demo/report.md) |

### Also just for fun

- [touch-to-act](https://github.com/hhxx6666/touch-to-act) — Tactile probing simulation: distinguish hidden contents inside matched-weight opaque cups across probe budgets and planners.

---

### 中文简介

把一次性的实验和故障排查，变成可以反复跑的回归测试。

做过硬件或固件的人应该都熟悉这个场景：抓一次示波器波形、复现一次偶发故障、手动升级一次服务，验证完就结束了。下次改动，全部重来一遍。我写的这四个 MIT 工具分成两条线——**波形回归**与**故障复盘**——均附离线测试套件与 CI。

### 波形回归

把一次采样变成一条测试；把两次实验对到同一个触发点上。

| 项目 | 做什么 | 从这里开始 |
| --- | --- | --- |
| [RailTrace](https://github.com/hhxx6666/railtrace) | 用示波器或仿真 CSV 做电源上电时序回归，输出带波形与限值的 HTML 报告 | [跑通过与失败的波形样例](https://github.com/hhxx6666/railtrace#try-the-examples) · [在线报告预览](https://hhxx6666.github.io/railtrace/) |
| [TraceLab CSV](https://github.com/hhxx6666/tracelab-csv) | 在浏览器按触发事件对齐两次实验，定位超差区间并导出离线报告 | [打开在线工具，载入电机样例](https://hhxx6666.github.io/tracelab-csv/) |

用同一对 Tektronix 实测上升沿跑两个工具。RailTrace 检查阈值间的延时，TraceLab 按 2.5 V 上升沿对齐并标出超差区间。两个示例都附采样来源、完整设置和离线报告。[RailTrace 实测时序](https://github.com/hhxx6666/railtrace/blob/main/examples/scope-mdo3024/README.md) · [TraceLab 实测对比](https://github.com/hhxx6666/tracelab-csv/blob/main/samples/tektronix-mdo3024/README.md)

### 故障复盘

把一次偶发失败缩到最小复现，再把有风险的变更先演练一遍。

| 项目 | 做什么 | 从这里开始 |
| --- | --- | --- |
| [FaultReplay Agent](https://github.com/hhxx6666/faultreplay-agent) | 在回放预算内缩减能复现同一断言失败的事件序列，导出 pytest 回归 | [运行离线回放示例](https://github.com/hhxx6666/faultreplay-agent#verify-the-corridor-light-regression) |
| [Upgrade Rehearsal](https://github.com/hhxx6666/upgrade-rehearsal) | 在隔离的 Docker Compose 里验证 Immich 升级路径，按 SHA-256 校验选定原图 | [读一份真实的集成验证报告](https://github.com/hhxx6666/upgrade-rehearsal/blob/main/docs/docker-demo/report.md) |

### 另一个，纯属好玩

- [touch-to-act](https://github.com/hhxx6666/touch-to-act) — 触觉试探实验：三只等重的不透明杯，靠试探判断里面什么在动，并对照不同的试探预算。

## Contact

Questions, corrections, or a capture/log that these tools cannot parse yet: **[2548130664@qq.com](mailto:2548130664@qq.com)**, or open an Issue in the relevant repository with a minimal sample.

有疑问、要纠错，或者有工具解析不了的采样与日志，都可以发邮件到 **[2548130664@qq.com](mailto:2548130664@qq.com)**；也可以在对应仓库开 Issue，附上能复现的最小样例。

<sub>Currently focused on making the four tooling repos above into things an engineer can adopt in five minutes. Issues, minimal sample files, and corrections are welcome in each repository's Issue tracker — especially from people who actually run bench measurements.</sub>
