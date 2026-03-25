# 简历 × JD 匹配分析

纯前端单文件工具，帮你快速分析简历与职位描述的匹配度。

## 功能

- 粘贴 JD + 简历 → 一键 AI 分析
- 匹配度评分 + 可视化进度条
- 关键匹配项 / 差距风险 / 改写建议 / 面试考点预测
- 流式输出，实时看结果
- API Key 仅存本地 localStorage，不上传任何服务器
- 支持自定义 API Base URL（兼容 OpenAI / Azure / 第三方中转）

## 部署

```bash
npx vercel --prod
```

或直接在 Vercel 控制台导入此仓库。

## 使用

1. 打开部署后的 URL
2. 填入 API Base URL（如 `https://api.openai.com/v1`）
3. 填入 API Key
4. 粘贴 JD 和简历
5. 点击「开始分析」
