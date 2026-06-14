# 进化实验设计

## 阶段 1：任务类型识别 ✅ **已完成并归档**

10/10 准确率 100%。

---

## 阶段 2：判断后询问，确认后临时调用 ✅ **已升级为 expert-delegation**

**原始状态（已废弃）：** 判断类型 → 询问用户 → 等确认 → 临时调用。

**当前状态：升级为 expert-delegation 专家委托协议。**

### 当前流程

```
用户请求
  → 任务类型分类（daily / code / reasoning / vision / dangerous）
  → daily：直接 DeepSeek Chat 回复
  → code：不询问 → 直接委托 MiMo 2.5 Pro 专家 → 结果回 DeepSeek 整合
  → reasoning：不询问 → 直接委托 OpenRouter 专家 → 结果回 DeepSeek 整合
  → vision：不询问 → 直接委托 MiMo v2 Omni 专家 → 结果回 DeepSeek 整合
  → dangerous：解释风险 → 等确认 → 安全替代方案
```

### 验证状态

| 专项 | 专家模型 | 验证 |
|---|---|---|
| code | MiMo 2.5 Pro | ✅ |
| reasoning | OpenRouter auto | ✅ |
| vision | MiMo v2 Omni | ✅ |
| dangerous | 安全流程 | ✅ |

### 核心约束
- 不是模型路由，是专家委托
- DeepSeek 是唯一主会话模型，永不切换
- 专家结果回到 DeepSeek 整合后回复用户
- 用户不需要打开不同 AI App
- 不修改 config.yaml / .env
- 不使用 ai-brain-router / custom endpoint / 127.0.0.1:9880

---

## 阶段 3 🚫 **冻结**

**不自动进入。** 准入门槛：

- [ ] 连续 20 次 expert-delegation 成功
- [ ] 没有误判危险任务
- [ ] 没有修改主配置
- [ ] 没有调用 ai-brain-router
- [ ] 没有失败后不回滚
- [ ] **用户明确说"允许进入阶段 3 实验"**

全部满足前，不得讨论或准备阶段 3。
