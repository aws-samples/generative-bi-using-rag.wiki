## 背景

创建Data Profile之后，为了更好让大语言模型能够更好的理解数据表，需要对数据表的Schema添加相关的说明

对Schema的说明，越详细越好，对某些字段的说明，尽可能的详细全面，包括示例的数据，同义词，计算时使用的操作等

比如：
时间字段：给出时间的格式
boolean字段：给出数据时1/0，或者是True/False


## 创建Schema Description

- 点击Schema_Description_Management

    - table annotation：数据表说明
    - name：字段的名称（系统自动抽取）
    - datatype ：字段的数据表说明（系统自动抽取）
    - comment ：字段的解释说明，字段的含义的解释
    - annotation：字段的同义词或者其他注释，字段的示例数据（包括常见的数据举例）以及字段的操作说明，比如某些字段是使用sum，count等操作


<img width="595" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/09b40b00-c5c6-44d7-94cb-566c0d8f3ad9">



