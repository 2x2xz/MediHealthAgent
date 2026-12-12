[![MediHealth Agent · 从一晚的睡眠到长期的健康管理。播放介绍影片，时长 2 分 53 秒。](https://2x2xz.github.io/MediHealthAgent/assets/cover.png)](https://2x2xz.github.io/MediHealthAgent/assets/MediHealth-Agent.mp4)

**[播放影片 · 02:53](https://2x2xz.github.io/MediHealthAgent/assets/MediHealth-Agent.mp4)**　·　[阅读文字版](transcript.md)　·　[打开交互导览 PDF](https://2x2xz.github.io/MediHealthAgent/MediHealth-Agent.pdf)　·　[下载字幕](https://2x2xz.github.io/MediHealthAgent/assets/MediHealth.zh.srt)

**MediHealth Agent** 是一位从睡眠出发的个人健康管家。它能帮你读懂检查报告，结合手表记录、用药和白天的感受，和你商量一份能坚持的计划。两周后再聊，它还记得上次的约定。

下面是两位模拟用户的经历。点开每段里的问题，可以查看应用界面、回答依据和报告样本。

## 躺了七个半小时，怎么只睡了六个半？

第一位用户想知道，少掉的那一小时去了哪里。报告显示，躺下后过了 **18 分钟**才入睡。睡着之后，几段清醒时间加起来还有 **42 分钟**。下图里，每段黄色都代表清醒。

[![模拟报告分期图。卧床 450 分钟，睡眠 390 分钟，清醒共 60 分钟。](https://2x2xz.github.io/MediHealthAgent/assets/night.png)](https://2x2xz.github.io/MediHealthAgent/reports/sleep-study.pdf)

<details markdown="1">
<summary><strong>我昨晚深睡了多久？</strong></summary>

在输入框里直接问，管家就能从所选报告中找到答案。这一晚的深睡（N3）共 73 分钟，约占睡眠时间的 18.7%。

![在 MediHealth 输入框中询问深睡时长](https://2x2xz.github.io/MediHealthAgent/assets/ask.jpg)

![报告中的睡眠分期曲线和各阶段时长](https://2x2xz.github.io/MediHealthAgent/assets/stages.jpg)

</details>

<details markdown="1">
<summary><strong>能看出是这 19 秒的呼吸暂停把我憋醒了吗？</strong></summary>

选中报告里从第 1 小时 36 分 52 秒开始的片段，点击「问这段」，可以带着这条记录继续追问。

![呼吸片段与睡眠阶段对照，所选片段跨越 N2 和 REM](https://2x2xz.github.io/MediHealthAgent/assets/events.jpg)

前 8 秒在 N2，后 11 秒在快速眼动睡眠（REM）。缺少这一刻对应的觉醒和血氧记录，还无法判断是否因此醒来。图中 6 个模拟标记只是节选，不能据此推算整晚的呼吸事件次数。

</details>

<details markdown="1">
<summary><strong>手里只有监测仪的原始信号，也能分析吗？</strong></summary>

完整应用支持在本机分析符合要求的 EDF 和 H5 文件。影片中的独立示例将脑电、心电、呼吸和肌电信号对齐，按 30 秒一段生成分期预测。7.5 小时共 900 段。

这段合成信号用于演示处理流程，没有人工评分可用于验证准确率。本页两次检查的呼吸指标均取自模拟报告。

</details>

[查看监测概览](https://2x2xz.github.io/MediHealthAgent/assets/report.jpg)　·　[阅读整晚监测报告与问答 PDF](https://2x2xz.github.io/MediHealthAgent/reports/sleep-study.pdf)

## 两周后，呼吸指标下降了，白天为什么更困？

两次检查里，呼吸暂停低通气指数（AHI，同一评分标准）从每小时 **16 次降到 12 次**。她给自己的困倦评分却从 **6 分升到 8 分**。最近开始服用的抗过敏药，会不会有影响？

[![用药与症状时间线。11 月 28 日开会时已犯困，12 月 2 日开始用药，12 月 6 日困倦加重，复查时仍未改善。](https://2x2xz.github.io/MediHealthAgent/assets/dates.png)](https://2x2xz.github.io/MediHealthAgent/reports/follow-up.pdf)

管家在医学资料中查到，[她服用的抗过敏药可能引起困倦](https://www.nhs.uk/medicines/antihistamines/)。但早在用药前 4 天，她就提过开会打瞌睡。最初的困倦和后来的加重，需要分开看。 这条时间线能帮她和医生核对经过，具体原因仍需专业评估。

<details markdown="1">
<summary><strong>管家复查时，对照了哪些记录？</strong></summary>

| 检查与本人记录 | 11 月 28 日 | 12 月 12 日 |
| --- | ---: | ---: |
| AHI（3% 氧减口径） | 16 次/小时 | 12 次/小时 |
| 最低血氧饱和度 | 84% | 86% |
| 总睡眠时间 | 390 分钟 | 390 分钟 |
| 日间困倦自评（越高越困） | 6/10 | 8/10 |

![健康时间线中的两次检查对比与个人困倦趋势](https://2x2xz.github.io/MediHealthAgent/assets/timeline.jpg)

</details>

[阅读两周复查小结与医学依据 PDF](https://2x2xz.github.io/MediHealthAgent/reports/follow-up.pdf)

## 没有医院报告，只有手表记录呢？

小夏从夜班换回白班，早上得赶车。她想早点睡，可每天填五项日志太难坚持。管家记得她想简化记录，和她重新约好，接下来两周只记一件事，**每天几点上床**。

[![两周里记录了 9 晚，前半段上床时间中位数为 00:18，后半段为 23:45，提前 33 分钟。](https://2x2xz.github.io/MediHealthAgent/assets/bedtime.png)](https://2x2xz.github.io/MediHealthAgent/assets/plan.jpg)

<details markdown="1">
<summary><strong>30 晚的趋势和 14 晚的计划，为什么记录数不同？</strong></summary>

手表记录的是睡眠时长。30 晚里有 26 晚有数据，时长中位数为 6 小时 17 分钟。图上保留了缺失的 4 晚。

![手表导入后的睡眠时长趋势与缺失夜晚](https://2x2xz.github.io/MediHealthAgent/assets/quality.jpg)

小夏的计划只看两周内自己记下的上床时间。她记了 9 晚，前半段 5 晚，后半段 4 晚。管家只比较实际记录，不替她补填漏掉的日子。

[查看个人画像](https://2x2xz.github.io/MediHealthAgent/assets/profile.jpg)　·　[查看两周计划](https://2x2xz.github.io/MediHealthAgent/assets/plan.jpg)　·　[回到随访看板](https://2x2xz.github.io/MediHealthAgent/assets/overview.jpg)

</details>

<details markdown="1">
<summary><strong>上床早了，白天还是走神。就诊时怎么说清楚？</strong></summary>

上床时间提前了 33 分钟，小夏却说白天开会还是容易走神。管家把试过的办法、实际记录和仍在困扰她的问题整理成就诊摘要。给医生的消息保留为草稿，由小夏核对、修改，再决定是否发送。

![就诊摘要与给医生的可编辑消息草稿](https://2x2xz.github.io/MediHealthAgent/assets/visit.jpg)

</details>

[查看就诊摘要和消息草稿](https://2x2xz.github.io/MediHealthAgent/assets/visit.jpg)　·　[快速浏览应用画面](https://2x2xz.github.io/MediHealthAgent/assets/walkthrough.gif)

---

**关于本页**　这里公开的是产品影片、模拟记录和示例报告。应用源码未公开。本页不接收健康资料，也不提供在线问诊。所有病例均为虚构，示例仅供研究交流，不能用于个人诊断或调整治疗。
