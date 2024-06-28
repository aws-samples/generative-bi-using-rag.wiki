# 手动部署

## 1、创建ECR仓库

本文架构图中使用ECS服务，在手动部署服务之前，需要先创建一个ECR仓库

![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/54c6f257-aae7-4eb9-a9d0-5ef0476ba81a)



## 2、编译镜像


### 2-1、安装组件

编译镜像，您可以使用可联网的本地开发环境或者Amazon EC2环境。

本文以操作系统Amazon Linux 2023为例进行说明， 请登陆AWS console进入us-west-2（默认选择本区域）, 并进入EC2 Instance的管理界面，然后以ec2-user用户登录

```bash
sudo su - ec2-user
```



```bash
# 对于组件

sudo yum install docker python3-pip git -y

# 安装aws cli

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install

sudo ln -s /usr/local/bin/aws /usr/bin/aws

# 安装docker-compose

sudo pip3 install --ignore-installed docker-compose

# 修复docker的python包装器7.0 SSL版本问题

pip3 install docker==6.1.3 

# 修复requests版本升级导致的问题

pip3 install requests==2.31.0

# 配置组件
sudo systemctl enable docker

sudo systemctl start docker

sudo usermod -aG docker $USER

# 刷新当前用户的组成员身份

newgrp docker

```

然后下载代码

```bash
# 克隆代码
git clone https://github.com/aws-samples/generative-bi-using-rag.git

# 在.env文件里配置环境变量
cd generative-bi-using-rag/application && cp .env.template .env 

```

### 2-3、登录密码设置

配置登录的用户名和密码，**部署代码之前，必须设置登录用户名和密码**


修改如下文件

application/config_files/stauth_config.yaml


密码需要从明文转换成哈希过之后的密码，可以通过如下方式，获取

```bash
pip install streamlit-authenticator~=0.3.2

python3 generate_streamlit_password.py
```

输入需要转换的密码，就可以得到哈希过之后的密码，将改密码添加到，application/config_files/stauth_config.yaml文件中

```
please enter the password: abc

hashed_passwords:  xxxxxxxxxxxx
```

将xxxxxxxxxxxx，copy到password这个地方，如果想添加多个用户名，也可以在stauth_config.yaml这个文件进行配置

```
credentials:
  usernames:
    admin:
      email: amazon@amazon.com
      failed_login_attempts: 0 # Will be managed automatically
      logged_in: False # Will be managed automatically
      name: AWS
      password: # Set the password following instructions in README
cookie:
  expiry_days: 30
  key: some_signature_key # Must be string
  name: some_cookie_name
pre-authorized:
  emails:
    - amazon@amazon.com
```


### 2-4、OpenSearch密钥设置

由于需要使用OpenSearch进行向量检索，所以需要创建OpenSearch实例，POC建议使用m5.large.search，生产环境，建议使用r6g.2xlarge.search

创建完成之后，需要将host、用户名、密码一起上传到AWS Secrets Manager中

具体示例如下

密钥名称
- opensearch-host-url
- 密钥键值
- 密钥键：host，密钥值：search-xxxx-xxxxx.aos.us-west-2.on.aws（不带http）


- 密钥名称
  - opensearch-master-user
- 密钥键值
  - 密钥键：username，密钥值，xxxx
  - 密钥键：password，密钥值，xxxx


![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/7213358e-e7a4-404b-8bd3-9099dcca5455)


### 2-5、BedRock访问权限

确保您已在us-west-2(美国西部(俄勒冈州))区域的AWS控制台中为Anthropic Claude模型和Amazon Titan嵌入模型启用了模型访问。

![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/ffd75bd6-064c-4809-97bb-165e5115fd95)


BedRock的访问，可以使用IAM Role或者AK/SK两种方式进行访问

- IAM 方式

需要在ECR任务执行的时候，添加IAM Role，IAM Role的示例如下：


```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "dynamodb:*Item",
                "dynamodb:*Table",
                "dynamodb:Query",
                "dynamodb:Scan"
            ],
            "Resource": "arn:aws:dynamodb:us-west-2:**YOURACCOUNTID*:table/*",
            "Effect": "Allow"
        },
        {
            "Action": "secretsmanager:GetSecretValue",
            "Resource": [
                "arn:aws:secretsmanager:us-west-2:**YOURACCOUNTID*:secret:*"
            ],
            "Effect": "Allow"
        },
        {
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": "arn:aws:bedrock:us-west-2:**YOURACCOUNTID*:foundation-model/*",
            "Effect": "Allow"
        },
        {
            "Action": [
                "cognito-identity:*",
                "cognito-idp:*"
            ],
            "Resource": [
                "arn:aws:cognito-identity:us-west-2:**YOURACCOUNTID*:identitypool/*",
                "arn:aws:cognito-idp:us-west-2:**YOURACCOUNTID*:userpool/*"
            ],
            "Effect": "Allow"
        }
    ]
}
```
国内用户权限

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:*Table",
                "dynamodb:*Item",
                "dynamodb:Scan",
                "dynamodb:Query"
            ],
            "Resource": "arn:aws-cn:dynamodb:cn-north-1:**YOURACCOUNTID**:table/Nlq*"
            
        },
        {
            "Sid": "SecretsManagerAccess",
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "arn:aws-cn:secretsmanager:cn-north-1:**YOURACCOUNTID**:secret:*"
        }

    ]
}

```

- AK/SK 方式

如果不使用IAM Role的方式，需要提前准备好AK/SK，将AK/SK存储到AWS Secrets Manager中

示例如下：

- 密钥名称
  - bedrock-ak-sk
- 密钥键值
  - 密钥键：access_key_id，密钥值，xxxx
  - 密钥键：secret_access_key，密钥值，xxxx




### 2-5、配置环境变量

这一步骤十分重要

- OpenSearch配置

```bash
OPENSEARCH_TYPE=service       # 设置OpenSearch类型
AOS_AWS_REGION=us-west-2      # 设置OpenSearch region
AOS_INDEX=uba                 # 设置索引名称
AOS_INDEX_NER=uba_ner         # 设置索引名称
AOS_INDEX_AGENT=uba_agent     # 设置索引名称
```

- Embedding设置

需要设置Embedding的模型名称和维度值

```bash
EMBEDDING_DIMENSION=1536
BEDROCK_EMBEDDING_MODEL=amazon.titan-embed-text-v1
```

- AWS region配置

```bash
BEDROCK_REGION=us-west-2
RDS_REGION_NAME=us-west-2
AWS_DEFAULT_REGION=us-west-2
DYNAMODB_AWS_REGION=us-west-2
```

- 密钥配置

如果使用AK/SK访问BedRock，需要提前存储好AK/SK，到AWS Secrets Manager中

如果使用IAM Role，请**删除BEDROCK_SECRETS_AK_SK变量**

```bash 
# leave blank if you use default ak/sk profile. Other wise provide the profile name for profile used for bedrock
BEDROCK_SECRETS_AK_SK=bedrock-ak-sk
OPENSEARCH_SECRETS_URL_HOST=opensearch-host-url
OPENSEARCH_SECRETS_USERNAME_PASSWORD=opensearch-master-user
```


整理之后的配置文件如下：
```bash
OPENSEARCH_TYPE=service
AOS_AWS_REGION=us-west-2
AOS_INDEX=uba
AOS_INDEX_NER=uba_ner
AOS_INDEX_AGENT=uba_agent

BEDROCK_REGION=us-west-2
RDS_REGION_NAME=us-west-2
AWS_DEFAULT_REGION=us-west-2
DYNAMODB_AWS_REGION=us-west-2

EMBEDDING_DIMENSION=1536
BEDROCK_EMBEDDING_MODEL=amazon.titan-embed-text-v1

# If you need to use ak/sk to access bedrock, please configure bedrock's ak/sk to Secrets Manager, Examples are as follows

# BEDROCK_SECRETS_AK_SK=bedrock-ak-sk

BEDROCK_SECRETS_AK_SK=

OPENSEARCH_SECRETS_URL_HOST=opensearch-host-url
OPENSEARCH_SECRETS_USERNAME_PASSWORD=opensearch-master-user

```

将上述的配置，存放到.env中


### 2-6、编辑镜像

我们已经创建了ECR仓库，然后可以查看推送命令


![截屏2024-06-27 22 41 04](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/e086146d-7dbd-4cbf-bea9-0b4a0d1ca3fa)

进行第2步，打包镜像的时候，需要使用下面的命令进行替换

platform根据目标运行平台选择 不写默认会遵从构建机的平台

```bash
# run on linux ec2/lambda/ecs(amd64)
# docker buildx build --platform linux/amd64 --network host -t genbi-deploy .
```

最后将镜像推动到ECR中

<img width="1581" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/66bf5195-a77f-4d48-a5ab-9127d4b13147">


## 3、ECS部署

### 3-1、创建ECS集群

其中，Infrastructure 类型建议选择AWS Fargate (serverless)

<img width="1428" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/4489dc43-fd0d-4621-b5f0-381a1e19af85">


### 3-2、创建Task

<img width="1840" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/408a638f-4809-4544-8597-e29e3b5f1a23">


Task roles 的时候，我们需要添加相关的Role权限



<img width="1371" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/ddfb9b20-9c55-472c-8575-f2f0766d3644">

相关的权限如下：

```bash
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "dynamodb:*Item",
                "dynamodb:*Table",
                "dynamodb:Query",
                "dynamodb:Scan"
            ],
            "Resource": "arn:aws:dynamodb:us-west-2:**YOURACCOUNTID*:table/*",
            "Effect": "Allow"
        },
        {
            "Action": "secretsmanager:GetSecretValue",
            "Resource": [
                "arn:aws:secretsmanager:us-west-2:**YOURACCOUNTID*:secret:*"
            ],
            "Effect": "Allow"
        },
        {
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": "arn:aws:bedrock:us-west-2:**YOURACCOUNTID*:foundation-model/*",
            "Effect": "Allow"
        },
        {
            "Action": [
                "cognito-identity:*",
                "cognito-idp:*"
            ],
            "Resource": [
                "arn:aws:cognito-identity:us-west-2:**YOURACCOUNTID*:identitypool/*",
                "arn:aws:cognito-idp:us-west-2:**YOURACCOUNTID*:userpool/*"
            ],
            "Effect": "Allow"
        }
    ]
}
```


Image URL 从ECR中copy得到



<img width="1268" alt="截屏2024-06-28 09 05 05" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/15edfbb3-6a97-4344-83d9-8929578e5880">


<img width="1225" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/6ea83cbe-2527-48a2-b11a-e1971a1b1fbf">

创建任务完成

<img width="1261" alt="image" src="https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/70c8f568-5367-4da5-8c1c-1b2d620d543b">


### 3-3、创建使用该任务定义的服务


在导航窗格中，选择集群。在 Services（服务）选项卡上，选择 Create（创建）。在 Deployment configuration（部署配置）下，指定应用程序的部署方式。

- 在 Task Definitions（任务定义）中，选择您在上一步骤中创建的任务定义。
- 对于 Service name（服务名称），为您的服务输入一个名称。
- 对于 Desired tasks（所需任务），选择最新的版本



## 1. 准备EC2实例
创建具有以下配置的EC2实例:

    - OS镜像(AMI): Amazon Linux 2023, Amazon Linux 2(AL2将在2025-06-30结束支持)
    - 实例类型: t3.large或更高配置
    - VPC: 使用默认的VPC并部署在公有子网
    - 安全组: 允许任何位置访问22, 80, 8000端口 (勾选允许来自以下对象的SSH流量和允许来自互联网的HTTP流量）
    - 存储(卷): 1个GP3卷 - 50 GiB

## 2. 配置权限

### 2.1 IAM Role的权限

创建一个新的IAM Role，名字为genbirag-service-role，具体设置为：
   - 信任实体：AWS服务
   - 服务： EC2
   - 使用场景：EC2 - Allows EC2 instances to call AWS services on your behalf.
跳过"添加权限", 先创建出这个Role。

当Role创建好之后，再通过创建内联策略来添加以下权限：
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream",
                "dynamodb:*Table",
                "dynamodb:*Item",
                "dynamodb:Scan",
                "dynamodb:Query"
            ],
            "Resource": [
                "arn:aws:bedrock:us-west-2::foundation-model/*",
                "arn:aws:dynamodb:us-west-2:**YOURACCOUNTID**:table/Nlq*"
            ]
        },
        {
            "Sid": "SecretsManagerAccess",
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "arn:aws:secretsmanager:us-west-2:**YOURACCOUNTID**:secret:*"
        }

    ]
}
```

国内用户权限

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "dynamodb:*Table",
                "dynamodb:*Item",
                "dynamodb:Scan",
                "dynamodb:Query"
            ],
            "Resource": "arn:aws-cn:dynamodb:cn-north-1:**YOURACCOUNTID**:table/Nlq*"
            
        },
        {
            "Sid": "SecretsManagerAccess",
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "arn:aws-cn:secretsmanager:cn-north-1:**YOURACCOUNTID**:secret:*"
        }

    ]
}

```


最后为你的EC2实例绑定IAM角色, 可以参考[EC2文档-使用IAM角色](https://docs.aws.amazon.com/zh_cn/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html#working-with-iam-roles)

### 2.2 Amazon Bedrock的模型访问权限

确保您已在us-west-2(美国西部(俄勒冈州))区域的AWS控制台中为Anthropic Claude模型和Amazon Titan嵌入模型启用了模型访问。

![image](https://github.com/aws-samples/generative-bi-using-rag/assets/12369067/17d6f728-f214-4c04-b5fa-e4552539f1a1)

BedRock的访问，可以使用IAM Role或者AK/SK两种方式进行访问

## 3. 安装Docker和Docker Compose

在EC2中，以ec2-user用户通过SSH命令行登录或者使用AWS EC2控制台的EC2 Instance Connect功能登录命令行，在会话下执行以下命令。

**注意：所有命令请一行一行执行。**

如果不是此用户,您可以使用以下命令切换:

```bash
sudo su - ec2-user
```

```bash
# 对于组件

sudo yum install docker python3-pip git -y

# 安装aws cli

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install

sudo ln -s /usr/local/bin/aws /usr/bin/aws

# 安装docker-compose

sudo pip3 install --ignore-installed docker-compose

# 修复docker的python包装器7.0 SSL版本问题

pip3 install docker==6.1.3 

# 修复requests版本升级导致的问题

pip3 install requests==2.31.0

# 配置组件
sudo systemctl enable docker

sudo systemctl start docker

sudo usermod -aG docker $USER

# 刷新当前用户的组成员身份

newgrp docker

```

## 3. 准备OpenSearch服务

### 3.1 使用AWS服务

创建AWS OpenSearch 服务，POC建议使用m5.large.search，生产环境，建议使用r6g.2xlarge.search

创建完成之后，需要将host、用户名、密码一起上传到AWS Secrets Manager中

具体示例如下

密钥名称
- opensearch-host-url
- 密钥键值
- 密钥键：host，密钥值：search-xxxx-xxxxx.aos.us-west-2.on.aws（不带http）


- 密钥名称
  - opensearch-master-user
- 密钥键值
  - 密钥键：username，密钥值，xxxx
  - 密钥键：password，密钥值，xxxx


## 4. 准备访问BedRock的权限

目前有两种方式，一种是Role的方式进行访问，一种是AK/SK的方式

### 4.1 Role的方式

如上，IAM Role的权限所讲设置即可


### 4.3 AK/SK访问BedRock

需要提前准备好AK/SK，将AK/SK存储到AWS Secrets Manager中

示例如下：

- 密钥名称
  - bedrock-ak-sk
- 密钥键值
  - 密钥键：access_key_id，密钥值，xxxx
  - 密钥键：secret_access_key，密钥值，xxxx


## 5. 安装Demo应用

注意：所有命令请一行一行执行。

```bash
# 以用户ec2-user作为登录用户


# 克隆代码
git clone https://github.com/aws-samples/generative-bi-using-rag.git

# 在.env文件里配置环境变量，修改AWS_DEFAULT_REGION为你的EC2所在的区域
cd generative-bi-using-rag/application && cp .env.template .env 

```

### 5.1 配置env文件


- OpenSearch配置

```bash
OPENSEARCH_TYPE=service       # 设置OpenSearch类型
AOS_AWS_REGION=us-west-2      # 设置OpenSearch region
AOS_INDEX=uba                 # 设置索引名称
AOS_INDEX_NER=uba_ner         # 设置索引名称
AOS_INDEX_AGENT=uba_agent     # 设置索引名称
```

- Embedding设置

需要设置Embedding的模型名称和维度值

```bash
EMBEDDING_DIMENSION=1536
BEDROCK_EMBEDDING_MODEL=amazon.titan-embed-text-v1
```

- AWS region配置

```bash
BEDROCK_REGION=us-west-2
RDS_REGION_NAME=us-west-2
AWS_DEFAULT_REGION=us-west-2
DYNAMODB_AWS_REGION=us-west-2
```

- 密钥配置

如果使用AK/SK访问BedRock，需要提前存储好AK/SK，到AWS Secrets Manager中

如果使用IAM Role，请**删除BEDROCK_SECRETS_AK_SK变量**

```bash 
# leave blank if you use default ak/sk profile. Other wise provide the profile name for profile used for bedrock
BEDROCK_SECRETS_AK_SK=bedrock-ak-sk
OPENSEARCH_SECRETS_URL_HOST=opensearch-host-url
OPENSEARCH_SECRETS_USERNAME_PASSWORD=opensearch-master-user
```


将上述的配置，存放到.env中


### 5.2 配置登录密码

配置登录的用户名和密码，**部署代码之前，必须设置登录用户名和密码**


修改如下文件

application/config_files/stauth_config.yaml


密码需要从明文转换成哈希过之后的密码，可以通过如下方式，获取

```bash
pip install streamlit-authenticator~=0.3.2

python3 generate_streamlit_password.py
```

输入需要转换的密码，就可以得到哈希过之后的密码，将改密码添加到，application/config_files/stauth_config.yaml文件中

```
please enter the password: abc

hashed_passwords:  xxxxxxxxxxxx
```

将xxxxxxxxxxxx，copy到password这个地方，如果想添加多个用户名，也可以在stauth_config.yaml这个文件进行配置

```
credentials:
  usernames:
    admin:
      email: amazon@amazon.com
      failed_login_attempts: 0 # Will be managed automatically
      logged_in: False # Will be managed automatically
      name: AWS
      password: # Set the password following instructions in README
cookie:
  expiry_days: 30
  key: some_signature_key # Must be string
  name: some_cookie_name
pre-authorized:
  emails:
    - amazon@amazon.com
```


编译文件，构建docker镜像

```

# 在本地构建docker镜像
docker-compose build

# 启动所有服务
docker-compose up -d

# 等待3分钟，等MySQL和OpenSearch初始化完成
sleep 180

```

如果修改了代码，需要重新编译，可以执行

```
bash docker-compose-build.sh
```


## 6. 访问Streamlit Web UI调试页面

在浏览器中打开网址: `http://<your-ec2-public-ip>` 

注意:使用 HTTP 而不是 HTTPS。

输入设置的用户名和密码

```
username: admin
password: 
```


## 7. 访问API

在浏览器中打开网址: `http://<your-ec2-public-ip>:8000` 

注意:使用 HTTP 而不是 HTTPS。

## 8、准备数据库链接

需要用户准备好数据库链接，RDS MySQL，Amazon Redshift，PostgreSQL


# CDK部署（正在测试）

## 1、global部署

```bash
sudo yum install -y pip git npm docker

sudo npm install -g aws-cdk

sudo npm install -g aws-cdk-lib

```



对于全球区域,执行以下命令:
```bash
cd generative-bi-using-rag/source/resources
npm install
npx cdk deploy
```

对于中国区域,执行以下命令:
```bash
cd generative-bi-using-rag/source/resources 
npm install
npx cdk deploy --parameters S3ModelAssetsBucket=<s3_bucket_name>
```

### 3. 访问 Streamlit Web UI
在 CDK 堆栈部署后,等待大约10分钟以完成初始化。然后,在浏览器中打开 Streamlit Web UI:`http://<your-ec2-public-ip>`

注意:使用 HTTP 而不是 HTTPS。