# Multi-Agent Deep Research System

基于多智能体架构的自动化行业研究系统：输入研究主题，自动完成 **网络检索 → 逐源内容抽取 → 结构化报告生成 → 质量评审** 的完整研究流水线。

## 架构

```
研究主题
  │
  ▼
检索智能体（Tavily 搜索，从结果中筛选 3 个最优来源）
  │
  ▼
阅读智能体（按源循环抓取：Trafilatura / Readability / BeautifulSoup 三级抽取策略）
  │
  ▼
撰写链路（生成含引言、关键发现、结论、来源的结构化报告）
  │
  ▼
评审链路（评分 / 优点 / 改进建议）
```

**工程设计要点**

- **按源拆分请求**：每个网页单独一次模型调用，避免多源内容叠加导致单次请求超出上下文/限流窗口；
- **上下文截断**：工具返回内容与撰写输入均做长度截断，控制 token 成本；
- **限流友好**：流水线各阶段间加入节流间隔，适配免费 API 档位的 TPM 滚动窗口。

## 技术栈

Python 3.11 · LangChain / LangGraph · Groq（openai/gpt-oss-120b）· Tavily Search · Streamlit · Trafilatura / Readability / BeautifulSoup

## 运行

```bash
conda create -n deep-research python=3.11
conda activate deep-research
pip install -r requirements.txt
cp .env.example .env   # 填入 GROQ_API_KEY / TAVILY_API_KEY
streamlit run app.py
```

浏览器访问 http://localhost:8501 ，输入主题即可。

## 示例产出

见 [reports/](reports/) 目录：**《2026年中国新能源汽车市场竞争格局研究报告》**——系统生成原始稿后，报告人对关键数据（中汽协产销/出口、渗透率、固态电池与 L3 进展）逐项做了人工校验与修正，修正说明见报告"数据说明"一节。

## 说明

智能体编排架构参考了 LangChain 官方多智能体示例，在此基础上实现了按源拆分请求、三级网页抽取与报告结构定制。
