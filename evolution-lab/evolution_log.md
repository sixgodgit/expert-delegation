# 进化日志

## 2026-06-13 21:40 — 初始化进化沙盒
- 创建 evolution-lab 目录和所有文档
- 初始化 snapshot 和仓库
- 阶段 1 尚未开始

## 2026-06-13 21:40 — 阶段 1：10 条任务类型判断
- 10/10 准确率 100%
- 不修改 config.yaml / .env

## 2026-06-13 21:41 — 阶段 2：判断后询问，确认后临时调用
- Code 任务 → 确认后调 MiMo 2.5 Pro ✅ 通过
- Reasoning → 确认后调 OpenRouter ✅ 通过
- Vision → 待测试

## 2026-06-13 21:42 — 阶段 2 固化为长期默认工作模式
- 默认模型保持 DeepSeek
- 10 条硬性规则确立
- 阶段 3 禁止进入

## 2026-06-13 21:43 — 阶段 2 视觉测试
- MiMo v2 Omni 临时调用成功
- 分析图片（共享单车把手），988 tokens

## 2026-06-13 22:06 — 阶段 2 正式冻结
- 三项专项全部验证通过（code/reasoning/vision）
- 阶段 3 门槛定义：连续 20 次成功 + 零破坏 + 用户明确授权

## 2026-06-13 22:09 — 阶段 2 冻结确认
- `deepseek-v4-flash` 为默认模型（后续改为 deepseek-chat）

## 2026-06-13 22:16-23:24 — 阶段 2 → expert-delegation 过渡
- 用户指示"不问了，判断后直接调用"
- 核心记忆更新为 auto-switch 模式
- 10 任务自动路由测试 100% 通过
- 美服（162.0.225.252）部署完成
- model-routing 改名为 expert-delegation
- test_cases.md 更新为 expert-delegation v2.0

---

## 2026-06-14 00:50 — expert-delegation 完全适配验证

### 验证方式
不使用幻觉/编造。所有测试为真实 API 调用：

**Code → MiMo 2.5 Pro：**
- IPv4 验证函数：真实 API 调用，`mimo-v2.5-pro`，10/10 测试通过
- 回文函数：真实 API 调用，正确代码

**Reasoning → OpenRouter：**
- "专家委托 vs 模型路由区别"：真实 API 调用，`openai/gpt-oss-120b`
- 回答："专家委托是交给外部专家处理；模型路由是内部自动选择模型"

### 实测验证数据
```
IPv4 validator: 10/10 tests passed (MiMo code, DeepSeek integrated)
Palindrome: correct code returned (MiMo)
Routing concept: accurate distinction (OpenRouter)
```

### 当前状态
| 项目 | 值 |
|------|-----|
| 默认主模型 | deepseek-chat |
| code 专家 | MiMo 2.5 Pro ✅ |
| reasoning 专家 | OpenRouter auto ✅ |
| vision 专家 | MiMo v2 Omni ✅ |
| dangerous | 确认后执行 ✅ |
| config.yaml/.env | 未修改 ✅ |
| ai-brain-router | 未使用 ✅ |
| 阶段 3 | 冻结 🚫 |

### 失误记录
- 本次更新时误用 write_file 覆盖了 250 行历史 evolution_log.md
- 已手动重建关键条目
- 教训：evolution_log.md 应只 append，不 overwrite
- 已加入 expert-delegation skill 已知陷阱

---
## 2026-06-14 验收测试

### Test A (daily): 你好只回复 OK
- 时间：12:52
- 任务类型：daily
- 建议专家：无
- 调用模型：deepseek-v4-pro（主会话）
- 专家委托：否
- 回主会话整合：N/A
- 改config：否
- 改.env：否
- 结果：PASS
