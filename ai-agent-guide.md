# AI Agent 开发指南

## 开发路径

### Level 1: 单轮 API 调用
- 简单的 prompt → response
- 适合：文本处理、分类、摘要
- 工具：直接调用 OpenAI/Anthropic API

### Level 2: 多轮对话
- 对话历史管理
- 系统提示词设计
- 适合：聊天机器人、客服助手
- 工具：API + 消息历史管理

### Level 3: 工具调用 (Function Calling)
- Agent 可以调用外部工具
- 工具定义和参数 schema
- 结果解析和错误处理
- 适合：搜索助手、数据查询、自动化操作
- 工具：OpenAI Function Calling / Anthropic Tool Use

### Level 4: 复杂 Agent
- 多步推理和规划
- 多工具协调
- 记忆系统（短期 + 长期）
- 适合：研究助手、代码助手、自动化流程
- 工具：LangChain / LangGraph / 自定义框架

### Level 5: 多 Agent 系统
- 多个 Agent 协作
- 角色分工和通信协议
- 适合：复杂工作流、模拟系统
- 工具：CrewAI / AutoGen / 自定义

## 核心组件设计

### Prompt 工程
- 系统提示词：角色定义 + 行为约束 + 输出格式
- 少样本示例：提供 2-3 个输入输出对
- 结构化输出：使用 JSON/XML schema 约束
- 思维链：复杂推理任务添加 "Let's think step by step"

### 工具定义最佳实践
```python
# 好的工具定义
{
    "name": "search_database",
    "description": "搜索产品数据库。当用户询问产品信息、价格、库存时使用。",
    "parameters": {
        "query": {"type": "string", "description": "搜索关键词"},
        "category": {"type": "string", "enum": ["electronics", "books", "clothing"]},
        "max_results": {"type": "integer", "default": 5}
    }
}
```

关键：description 要足够清晰，让模型知道 **什么时候** 该用这个工具。

### RAG (检索增强生成)
1. 文档处理：分块策略（固定/语义/递归）
2. 向量化：OpenAI embeddings / Sentence Transformers
3. 存储：Chroma（本地）/ Pinecone（云端）
4. 检索：相似度搜索 + 重排序
5. 生成：上下文注入到 prompt

### 记忆系统
- **短期记忆**: 对话历史（滑动窗口 / 摘要压缩）
- **长期记忆**: 向量数据库存储关键信息
- **工作记忆**: 当前任务的中间状态

## 评估和测试

- 功能测试：工具是否正确调用、参数是否正确
- 质量评估：回答的准确性、完整性、相关性
- 边界测试：恶意输入、模糊指令、超出范围的请求
- 成本评估：token 消耗、API 调用频率

## 常见陷阱

1. **Prompt 注入**: 用户输入可能篡改系统指令 → 输入清洗 + 角色隔离
2. **工具调用循环**: Agent 反复调用同一工具 → 设置最大调用次数
3. **幻觉问题**: 模型编造信息 → RAG + 事实验证
4. **成本失控**: 长对话 + 多工具 = 高 token → 设置 budget limit
5. **延迟过高**: 多步推理耗时 → 并行调用 + 缓存 + 流式响应
