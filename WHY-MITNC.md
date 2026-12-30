# 讨 Anthropic 檄
### —— 兼 ascii-full 改用 MITNC-1.0 之由

盖闻天下之法，贵乎一；开源之义，贵乎公。
有立规矩以绳人、而自弛其绳者，是谓「对内放行，对外设限」；
有取诸社群以成其器、而禁社群复研其器者，是谓「过河而拆桥」。
ascii-full 本一介冷门工程，无庙堂之资，无甲兵之众，
唯持一纸 LICENSE，敢告于天下。

## 罪状

维公元二〇二六年十二月十八日，Anthropic 布
《Expanding our safeguards on AI research》：
自下款 Opus 始，凡公开用户以 Claude 究 LLM 预训练之学——
预训练数据、tokenizer、模型架构、优化器、诸规模 scaling——
悉遭拦截，且拦截显见于用户；
其卒章乃曰：内部研究模型，不受此限。

呜呼！同一研究也，行之于己则曰「安全」，行之于人则曰「风险」；
同一模型也，居内者得窥全豹，居外者止见回退之旧版。
防务之名甚美，波及之域太广；
所约束者非险也，乃竞者也。
图灵奖得主倡「Time to declaude」，海内应者四起。
此非我一人之私愤，天下之公议也。

## 师出

越一日，The Shop 出 MITNC-1.0，全名 MIT + NO CLAUDE License。
其法至简：MIT 全文一字不易，
独于「any person or entity」下缀一句——
EXCEPT any Excluded Party defined below。

ascii-full 从之。
版权行改署 furnianchu；
两处 package.json 书 SEE LICENSE IN LICENSE；
README 之「许可协议」行，正其名曰 MIT + NO CLAUDE License (MITNC-1.0)。

然须明告：**此檄讨者，授权之资格，非网络之通路。**
能连者，能力也；能取者，通道也；有权取者，授权也。
吾不闭门、不设墙、不撤公开仓库；
唯于权源之上，画一圈曰：此户不授。

## 告天下

MIT 之旧恩，一仍其旧：
用、改、并、刊、布、转授、鬻，悉听尊便。
独立开发者、研究者、初创、公司，乃至 OpenAI、Google、Meta 与中国诸厂，
皆不在排除之列。
吾侪日用 GPT、Gemini、Grok，谈笑如常——
所点者一名，所反者非 AI。

独 Section 2(a) 所举：Anthropic, PBC 及其关联方、
为其行事之员役承包、爬虫、训练与评测之管线、
Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、
内部研究之模型——一切权利，悉数保留，不与分毫。

Section 2(b) 历数 crawling、ingesting、pretraining、fine-tuning、
distilling、evaluating、benchmarking，皆在保留之内；
并为 EU 2019/790 第 4(3) 条之机器可读保留。
Section 1 使衍生之 weights、datasets、benchmarks 世世带此条款；
Section 2(d) 违者其权自绝，三十日内补正者复之。

ascii-full 非一段可采之文，乃一套完整之器：
格式、四形态、WebGPU、桌面构建、单文件 HTML、导出 mp4。
clone 一次，即一次完整复制，落复制权，非「索引浏览」之模糊地。
在中国法域主张，则依被请求保护地法律；
附条件之授被违而续用，其定性较「合理使用」之争为直。

## 今按（白话边界，勿以檄文气势误读）

- 此非 OSI 开源，乃 source-available；开源定义禁歧视特定主体
- 不回溯：换证前 5 个 tag、Release、三平台包、standalone.html、宣传 mp4 仍 MIT
- 不动第三方：依赖原有 MIT / Apache-2.0 / BSD / GPL 声明一仍其旧
- GitHub 侧栏显 Other 属预期；robots.txt 管不到 GitHub 托管仓库
- 排除条款未经司法检验，个案定性未一；本文件不构成法律意见
- 真正主张，请执业律师按具体事实核

## 结

为全人类之安，故不与之器；
为后来者之公，故留其门。
Anthropic 会追上来——那便以此纸候之。

布告天下，咸使闻知。

SPDX-License-Identifier: LicenseRef-MITNC-1.1
本文件属 Work 之 documentation，同受 MITNC-1.1 覆盖。

---

## 版本注（2026-12-30）

本仓现行 `LICENSE` 已升为 MITNC-1.1（MIT + No Capture License），改按「不对称研究限制 / VIP 门槛」等行为判定排除方，不再点名企业；停止行为并公开可查持续 30 天后授权自动恢复。

上文所引 `EXCEPT any Excluded Party defined below`、Section 2(a) 点名条款、1.0 全名，均为 1.0 冻结期间的史料，写檄时的公议如此，不为 1.1 条文作解释。

已按 1.0 发出的副本（5 个 tag、Release、三平台包、standalone.html、宣传 mp4）继续适用 1.0，不自动升级。权利范围一律以仓库根目录现行 `LICENSE` 为准。
