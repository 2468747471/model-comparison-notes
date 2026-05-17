# AI模型对比笔记

## 主流大语言模型对比

| 模型 | 厂商 | 参数量 | 主要特点 | 适用场景 |
|------|------|--------|----------|----------|
| GPT-4o | OpenAI | 未公开 | 多模态、速度快 | 通用对话、创作 |
| Claude 3.5 Sonnet | Anthropic | 未公开 | 长上下文、安全 | 分析、编程 |
| Gemini 1.5 Pro | Google | 未公开 | 超长上下文 | 文档处理 |
| Llama 3 | Meta | 8B-405B | 开源、可本地部署 | 本地开发 |
| Qwen2 | 阿里 | 0.5B-72B | 中文优化 | 中文场景 |
| DeepSeek V2 | 深度求索 | 236B | MoE架构、性价比高 | 编程、推理 |

## 评测维度

### 1. 语言理解
- **MMLU**: 通识知识评测
- **HellaSwag**: 常识推理

### 2. 代码能力
- **HumanEval**: Python编程
- **MBPP**: 基础编程

### 3. 数学推理
- **GSM8K**: 小学数学
- **MATH**: 竞赛数学

### 4. 中文能力
- **C-Eval**: 中文综合评测
- **CMMLU**: 中文通识

## 使用建议

- **日常对话**: GPT-4o、Claude 3.5 Sonnet
- **编程辅助**: Claude 3.5 Sonnet、DeepSeek V2
- **中文场景**: Qwen2、DeepSeek V2
- **本地部署**: Llama 3、Qwen2
- **长文档**: Gemini 1.5 Pro

---

*最后更新: 2025-05*
