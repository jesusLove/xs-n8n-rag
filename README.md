
# 介绍

n8n + ollama + Qdrant 实现 RAG 数据检索查询服务。

100% 本地化部署，实现功能如下：

- Ollama 官方镜像（GPU/CPU 自适应）
- Qdrant 向量数据库（官方镜像，持久化到本地磁盘）
- 可选：Web-UI（ollama-webui，按需启用）
- 统一放在自定义桥接网络 llm-net 中，方便后续扩展
- 所有数据卷统一放在 ./data 目录下，便于备份与迁移
- 支持 GPU（NVIDIA）自动识别，无 GPU 时自动退回到 CPU 模式


# 目录结构

```
.
├── docker-compose.yml
├── data
│   ├── ollama          # Ollama 模型持久化
│   └── qdrant          # Qdrant 向量持久化
└── .env                # 环境变量集中管理（可选）
```


# 使用方法

## 条件

确保已安装好
- Docker ≥ 20.10
- Docker Compose ≥ 2.20（或 docker compose 插件）
- NVIDIA Container Toolkit（如需 GPU）


## 启动
克隆项目，在项目目录中执行命令启动：

```
docker compose up -d
```


## ollama 安装模型 

拉取并运行任意模型（示例：llama3.1 8B）

```
docker compose exec ollama ollama pull llama3.1:8b
```

## 验证

Ollama 服务：curl http://localhost:11434/api/tags
Qdrant 服务：curl http://localhost:6333/health
WebUI：浏览器打开 http://localhost:8080

## 停止/清理

```
docker compose down
# 如需同时删除数据卷
# docker compose down -v
```

# 常见问题排查

- 无 GPU 的机器把 deploy.resources.reservations.devices 整块删掉即可。
- 端口冲突请自行修改 ports 左侧宿主机端口。
- 若在中国大陆拉取镜像慢，可在 /etc/docker/daemon.json 里配置镜像加速器，或给每个 service 加 registry-mirrors（开魔法网络）


