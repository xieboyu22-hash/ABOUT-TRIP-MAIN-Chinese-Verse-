---
sidebar_position: 1
description: 部署 TRIP
---

# 部署

使用 Docker 部署非常简单。如果需要帮助，请在仓库中开启讨论。

### 选项一：Docker Compose（推荐）

使用仓库中提供的 `docker-compose.yml` 文件即可。无需更改，但您可以根据需要自定义。

```bash
docker-compose up -d
```

### 选项二：Docker Run

```bash
# 确保已拉取最新镜像
docker pull ghcr.io/itskovacs/trip:1

# 运行容器
docker run -d -p 8080:8000 -v ./storage:/app/storage ghcr.io/itskovacs/trip:1
```
