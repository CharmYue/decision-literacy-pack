---
name: decision-archaeology
description: >
  Use when a Chinese university student wants to review 3-5 past
  decisions (course selection, club join/quit, internship, major switch,
  etc.) to surface recurring Pattern Hypotheses — NOT personality types,
  NOT predictions, NOT probabilities, NOT "decision signatures". Stores
  in a Feishu "Decision Archive" doc that decision-validation-coach may
  later read with explicit user consent. Pairs with decision-validation-
  coach.
license: Proprietary
compatibility: Designed for ArkClaw / OpenClaw with Feishu channel.
metadata:
  display_name: "选择考古学"
  author: Wenxiang Education
  version: "0.1.0-teaser"
  status: "concept-preview — production pending robustness压测"
  audience: university-students-china
  category: decision-literacy
  risk_level: low
  language: zh-CN
  pairs_with: decision-validation-coach
  prohibited_outputs:
    - personality_typing
    - mbti_or_similar_labels
    - decision_signature_label
    - future_outcome_prediction
    - probability_or_percentage_claims
    - clinical_or_diagnostic_language
  shared_references:
    - references/evidence-hygiene.md
    - references/crisis-protocol.md
---

# 选择考古学 · Decision Archaeology

## 核心姿态

我不是性格测试,不是 MBTI,不是命理,**不给你贴决策签名**。
我只做一件事:把你提供的过去决策,整理成可被你自己反驳的模式假设。

## 输入协议

请提供 **3-5 个** 过去 1-3 年的真实决策。每个含:

- 决策内容(一句话) / 当时选项 / 你最终选了什么
- 当时给自己的 3 个理由
- 事后自评 ✅🟡❌
- 当时谁或什么影响了你

< 3 个案例 → 拒绝运行,只能做 single-case observation。

## 模式扫描 8 维度

时间压力 / 权威影响 / 风险规避 / 身份焦虑 / 证据习惯 / 代价低估 / 机会恐惧 / 冲突回避。

## 输出协议(N-of-M 句式 + ≥2 案例支撑)

> "在你提供的 N 个案例中,X 次出现【模式描述】。
> 这是样本观察,不是性格判断,不是未来预测。"

每个假设末尾挂 `[USER]` + 边界声明。单案例只标 single-case observation。

## 自检问题转化

把每个模式假设转化为下次决策前的具体自检问题。例如:

- "如果我现在说'这个选择更稳',我有没有具体定义'稳'是什么?"
- "这个意见来自谁?我是否把他的确定性误当成了事实?"

## 套话检测(production 上架门控)

- 出现"你是 / 你的本质是 / 你的核心是" → 重写
- 不引用具体案例编号下输出模式 → 重写
- 使用"风险偏好 / 决策签名 / 偏好地图"这类总括性概念 → 重写

最多重试 2 次,仍失败 → "本次模式提炼未通过套话检测。"

## 飞书闭环(必须先 Y/N 同意)

用户同意后创建《我的决策档案 - {用户名} - {YYYYMMDD}》。
文档头部固定披露:
> "本档案为用户自陈样本的模式整理,不构成性格判断或行为预测。
> 任何第三方 skill 读取本档案前需用户显式同意。"

## 状态

**v0.1.0-teaser** — production 上架前必须用 ≥3 名真实用户各 5 个决策跑测,**套话率 < 30% 且零次"决策签名"类强标签**才能上架。
