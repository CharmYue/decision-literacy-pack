# Decision Literacy Pack · 大学生决策素养 Skills

> 为 ArkClaw / OpenClaw + 飞书生态设计的大学生决策素养工具包。
> 姿态:AI 不替你决定,只整理证据。

## Skills

| Skill | 时间轴 | 状态 | 用户旅程 |
|---|---|---|---|
| `decision-validation-coach` | 未来:一个正在权衡的决策 | v1.0.0 production | 决策前 0-72h |
| `decision-archaeology` | 过去:3-5 个过去的决策 | v0.1.0-teaser | 反复使用后的自我反思 |

## 需求闭环

```
[决策反方教练]                       [选择考古学]
  ↓ 多次使用                         ↑ 用户授权回流
  ↓                                  ↑
"我是不是一直被同一种方式卡住?" ──┘
```

两个 skill 共享 `references/evidence-hygiene.md` 和 `crisis-protocol.md`。

## 合规姿态(showcase 级)

1. 红线区块自动注入,用户可见
2. 证据卫生规则跨 skill 共享 + 内部自审 + 最多 2 次重试
3. 危机词三级梯度,L3 永久锁定本会话推演路径
4. 不联网检索外部数据,从源头切断幻觉
5. 跨 skill 数据流必须用户显式授权

## 路线图

- **Phase 1**(本周):本 Pack 两个 skill
- **Phase 1.5**:`defense-pre-mortem`(答辩 Pre-mortem),不与本 Pack 共享品类
- **Phase 2**:`offer-evidence-court`(Offer 证据审判)
- **Phase 3**:`life-editor`(主动降级,等基本盘跑出)

## 部署

见 `QUICKSTART.md`(明早 checklist)和 `prd/PRD-claude-code-pipeline.md`(Claude Code 自动化流程)。

## License

Proprietary, © 问向教育 / Wenxiang Education, 2026
