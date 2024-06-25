# 手动部署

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

### 3.1 使用AWS服务（推荐）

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


### 3.2 使用OpenSearch Docker服务（强烈不推荐）

```bash
# 以用户ec2-user作为登录用户

# 配置OpenSearch的服务器参数
sudo sh -c "echo 'vm.max_map_count=262144' > /etc/sysctl.conf" && sudo sysctl -p

```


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

OpenSearch 有两种，如果是AWS OpenSearch 服务的话，请使用如下配置


```bash
OPENSEARCH_TYPE=service       # 设置OpenSearch类型
AOS_AWS_REGION=us-west-2      # 设置OpenSearch region
AOS_INDEX=uba                 # 设置索引名称
AOS_INDEX_NER=uba_ner         # 设置索引名称
AOS_INDEX_AGENT=uba_agent     # 设置索引名称
```

如果是本地启动的OpenSearch Docker的话，使用如下配置

```bash
OPENSEARCH_TYPE=docker
AOS_HOST=opensearch-node1
AOS_PORT=9200
AOS_AWS_REGION=us-west-2
AOS_DOMAIN=llm-data-analytics
AOS_INDEX=uba
AOS_INDEX_NER=uba_ner
AOS_INDEX_AGENT=uba_agent
AOS_USER=admin
AOS_PASSWORD=admin
```


- 数据库配置


如果用户有自己的数据库RDS MySQL，Amazon Redshift，PostgreSQL，用户需要准备好数据库链接

如果用户暂时不准备创建RDS，那么可以使用本地的MySQL Docker 验证效果，相关配置如下，如果已经有数据库连接，下面的配置可以删除

```bash
RDS_MYSQL_USERNAME=llmdata
RDS_MYSQL_PASSWORD=llmdata
RDS_MYSQL_HOST=mysql-db
RDS_MYSQL_PORT=3306
RDS_MYSQL_DBNAME=llm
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


## 5. 初始化MySQL Docker（可选项）

如果您已经有自己的数据库连接，此步骤可以跳过，此步骤只针对部署了MySQL Docker的情况

在终端里继续执行以下命令:

```bash
cd initial_data && wget https://github.com/fengxu1211/generative-bi-using-rag/raw/demo_data/application/initial_data/init_mysql_db.sql.zip

unzip init_mysql_db.sql.zip && cd ..

docker exec nlq-mysql sh -c "mysql -u root -ppassword -D llm  < /opt/data/init_mysql_db.sql"
```

## 6. 初始化Amazon OpenSearch docker版本 （可选项）

6.1 通过创建新索引来初始化示例数据的索引

```bash
docker exec nlq-webserver python opensearch_deploy.py
```


## 7. 访问Streamlit Web UI调试页面

在浏览器中打开网址: `http://<your-ec2-public-ip>` 

注意:使用 HTTP 而不是 HTTPS。

输入设置的用户名和密码

```
username: admin
password: 
```

## 8. 访问API

在浏览器中打开网址: `http://<your-ec2-public-ip>:8000` 

注意:使用 HTTP 而不是 HTTPS。



# CDK部署（正在测试）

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