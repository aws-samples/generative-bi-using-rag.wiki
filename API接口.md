## 1、背景

除了终端界面可以访问，我们也提供了接口进行调用

共提供两类接口

- HTTP 接口
- WebSocket 接口

## 2、HTTP接口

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

- /qa/user_feedback
  - 查询的结果进行反馈，包括正反馈和负反馈


<img width="1466" alt="image" src="https://github.com/user-attachments/assets/c2343033-4a43-48bd-a6fd-fce1d1e46682">


- /qa/get_history_by_user_profile
  - 通过profile获取对话历史记录

<img width="1456" alt="image" src="https://github.com/user-attachments/assets/9f99b252-a29a-4cbf-b63d-83b38aac26fd">

- /qa/get_sessions
   - 或者session 列表

<img width="1466" alt="image" src="https://github.com/user-attachments/assets/f798f6b0-5d5c-4ed7-929d-c2a07b18cd7c">

- /qa/get_history_by_session

   - 通过session ID获取对话记录

<img width="1454" alt="image" src="https://github.com/user-attachments/assets/0027a802-951c-4214-b10e-5fb46d23d7dc">

- /qa/delete_history_by_session
    - 删除session id的对话记录

<img width="1456" alt="image" src="https://github.com/user-attachments/assets/5906fcd8-6c41-46ef-a14e-216468c95dea">




## 3、WebSocket接口

- /ws
   - 主对话接口

![image](https://github.com/user-attachments/assets/b24e7634-c0db-4581-94bc-c7e8fded7cf8)


