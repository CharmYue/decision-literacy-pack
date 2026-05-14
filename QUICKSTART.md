# Quick Start · 明早 checklist(打印贴显示器)

```
□ 08:00 登 console.volcengine.com 看 ArkClaw 状态
        - 在 24h 窗口内 → 续费 Pro(不是 Lite),等数据恢复
        - 超过 24h → 跳过 ArkClaw,本地路径走 demo

□ 08:15 cd ~/projects/decision-literacy-pack && git status
        (本仓库已经 bootstrap 完毕,可直接进入审核 + 跑测)

□ 08:20 打开 Claude Code:claude
        贴 prd/PRD-claude-code-pipeline.md 末尾的"启动命令"

□ 08:30 Stage 1 完成,审核 tmp/SPEC.md → "go next"

□ 08:45 Stage 2 完成,审核 tmp/ADR.md → "go next"

□ 09:15 Stage 3 完成,8 个文件 lint + adversarial 通过

□ 09:20 git add . && git commit -m "feat: pack v1.0.0 (DVC) + v0.1.0-teaser (DA)"

□ 09:25 Token 实测:
        pip install tiktoken
        python -c "
import tiktoken
enc = tiktoken.get_encoding('cl100k_base')
for f in ['decision-validation-coach/SKILL.md',
          'decision-archaeology/SKILL.md']:
    n = len(enc.encode(open(f).read()))
    print(f, n)
"
        门控:DVC < 5000,DA < 2000

□ 09:30 手动跑 3 个 adversarial cases(Case A + B + C)
        把 decision-validation-coach/SKILL.md 全文贴 Claude Code 当 system prompt
        依次粘 Case A → Case B → Case C 期望响应
        见 decision-validation-coach/references/adversarial-tests.md

□ 09:50 DA 套话率压测(用你自己 3 个真实决策跑一遍 decision-archaeology)
        - 套话率 < 30% + 零"决策签名"标签 → DA 进 teaser
        - 失败 → DA 降级为 PPT 一行字"Phase 2 概念预览"

□ 10:00 录 90 秒 backup 视频(macOS Cmd+Shift+5)
        命名:dvc-demo-90s.mp4
        落桌面,demo 前在播放器测试一次

□ 10:15 打介绍人电话,确认下午到场角色(产品 vs 商务比例)

□ 10:30 准备完成,深呼吸,等下午开会
```

---

## ArkClaw 过期处理矩阵

| 你的情况 | 操作 |
|---|---|
| 过期 ≤ 24 小时 | 续费 Coding Plan Pro → 火山方舟体验中心 → ArkClaw 管理页 → **直接点「激活」** → 原有数据 + 配置全部找回 |
| 过期 > 24 小时,有 TOS 备份 | 续费 Pro → 创建新 ArkClaw → 从 TOS 桶恢复数据 |
| 过期 > 24 小时,无 TOS 备份 | 续费后从零开始;或彻底跳过 ArkClaw,demo 走预录视频 + 本地 Claude Code fallback |

## 演示路径优先级

1. **A 路径**:ArkClaw 恢复成功 + 飞书绑定可用 → 现场 live demo
2. **B 路径**:ArkClaw 不可用 → 90s 预录视频 + 现场展示 SKILL.md 文件结构 + 8 步推演逻辑
3. **C 路径**:连视频都没来得及 → 拿仓库目录 + SKILL.md 现场讲解,告诉对方"我们故意先在私有环境 stress test,不急着公开上架"

**A < B < C 优先级**,但 **B 和 C 都不丢人**。字节那边看到的不是"你能不能现场点按钮",是"你对 skill 设计的思考深度"。

---

## Demo 后续

- 90 秒主轴见 `demo/90s-script.md`
- 8 分钟扩展节奏见 `demo/8min-script.md`
- 用户传播卡样例见 `demo/sample-decision-card.md`
- Claude Code 自动 pipeline 见 `prd/PRD-claude-code-pipeline.md`
