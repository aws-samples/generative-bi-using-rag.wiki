## 背景

对于不同的行业，需要对Prompt进行相关的调整


## Prompt

<img width="651" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/653599c6-9199-42f4-8da5-bf734119446c">


- Intent Prompt
  - 主要进行意图判断，目前的意图主要有四类，知识库意图/数据查询意图/拒绝查询意图/思维链意图
- Knowledge Prompt
  - 当时识别到知识库意图时，回答相关的知识库问题，目前是通过PE实现，后续该查询可以接入知识库解决方案 
- Text2SQL Prompt
  - 进行Text2SQL的关键Prompt
- Data Summary Prompt
  - 主要进行数据总结的Prompt，讲数据给到LLM生成总结性文字
- Data Visualization Prompt
  - 利用LLM选择合适的可视化图形
- Agent Task Prompt
  - 利用LLM的理解能力+业务知识，将复杂的业务问题拆分成多个维度的子问题
- Agent Data Analyse Prompt
  - 针对复杂的业务问题，拆分成多个子任务之后，每个子任务进行数据查询，查询完成后，将数据和问题给到LLM进行数据分析
- Suggest Question Prompt
  - 根据用户的提问生成建议问题

