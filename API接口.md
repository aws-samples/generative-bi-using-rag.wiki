## 背景

除了终端界面可以访问，我们也提供了接口进行调用

共提供两类接口

- HTTP 接口
- WebSocket 接口

## HTTP接口

- 端口8000

- API docs地址 http://ip:8000/docs

### API介绍

目前一共有8个端口

- /qa/option
  - 获取LLM以及Data Profile信息

![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/1eb0f2ce-d14d-409b-b16e-bad5195871ff)


- /qa/get_custom_question
  - 获取用户自定义问题

![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/896af118-2a4a-4758-bd26-328052c4c3b6)


- /qa/ask （废弃）
  - 进行对话，得到SQL以及相关结果

![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/cccc3f38-0a95-427d-83d0-199e813add51)

- /qa/user_feedback
  - 查询的结果进行反馈

![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/015a8986-6d9a-468f-932d-e5f572c97cdd)

