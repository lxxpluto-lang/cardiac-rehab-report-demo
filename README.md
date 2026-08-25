# 心脏康复训练报告 Demo

这是从课题原型中独立拆出的静态演示站点，用于评审两类报告：

- `index.html`：单次/当日训练报告，汇总同一自然日内的多项运动。
- `stage-report.html`：阶段训练报告，汇总至少 3 个有效训练日。

## 在线预览

仓库启用 GitHub Pages 后，可直接打开：

- 单次/当日报告：`https://lxxpluto-lang.github.io/cardiac-rehab-report-demo/`
- 阶段训练报告：`https://lxxpluto-lang.github.io/cardiac-rehab-report-demo/stage-report.html`

## 本地预览

```bash
python3 -m http.server 8765
```

然后访问 `http://127.0.0.1:8765/`。

## 说明

- 页面内患者、处方、训练、评估和安全事件均为确定性 Demo 数据。
- 本项目不包含真实患者信息，也不代表医学诊断、正式处方或签署医疗文书。
- 这是独立静态原型，不包含“心康伴侣”主项目代码或业务接口。
