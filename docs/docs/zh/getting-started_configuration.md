---
sidebar_position: 2
description: 配置 TRIP
---

# 配置

您可以通过编辑 `storage/config.env` 文件来修改配置。

:::warning
`config.env` 文件不会自动创建，因为服务器使用默认值。编辑 `config.env` 后需要重启容器以使更改生效。
:::

:::tip
在 `docker-compose.yml` 中设置环境变量也有效，例如：

```yaml
environment:
  REGISTER_ENABLE: "false"
```

:::

:::tip
您也可以通过 Web 界面直接编辑设置。
:::

## 常规

### 图片默认大小

默认情况下，地点图片会被缩放为 `500px`，行程图片为 `600px`。您可以在 `config.env` 中覆盖这些默认值：

:::warning
更高的数值会导致更高的磁盘使用量。
:::

```yaml title="storage/config.env"
PLACE_IMAGE_SIZE=500
TRIP_IMAGE_SIZE=600
```

### 地图默认值

您可以通过以下设置为新用户配置默认值：`DEFAULT_TILE`、`DEFAULT_CURRENCY`、`DEFAULT_MAP_LAT`、`DEFAULT_MAP_LNG`。

- `DEFAULT_TILE`：默认地图图块层 URL
- `DEFAULT_CURRENCY`：默认货币符号
- `DEFAULT_MAP_LAT`：打开 TRIP 时的默认纬度
- `DEFAULT_MAP_LNG`：打开 TRIP 时的默认经度

:::warning
更改这些值不会更新现有用户的设置，仅影响新用户。
:::

### 附件最大大小

行程支持附件，默认每个附件的最大大小为 _10 MB_。

:::warning
您可能需要同时修改 Web 服务器的最大请求体大小（例如 Nginx 的 `client_max_body_size`，Caddy 的 `request_body` 等）。
:::

```yaml title="storage/config.env"
ATTACHMENT_MAX_SIZE=10485760 # 10 MB
```

### 文件与文件夹

在 `storage` 目录下，TRIP 使用 4 个文件夹：`attachments`、`backups`、`assets`、`frontend`，以及一个文件 `trip.sqlite`。如有需要可更改它们的路径：

```yaml title="storage/config.env"
ATTACHMENTS_FOLDER="storage/attachments"
BACKUPS_FOLDER="storage/backups"
ASSETS_FOLDER="storage/assets"
FRONTEND_FOLDER="frontend"
SQLITE_FILE="storage/trip.sqlite"
```

## 身份验证

### 令牌时长

要修改令牌时长，请编辑 `ACCESS_TOKEN_EXPIRE_MINUTES`（访问令牌）和 `REFRESH_TOKEN_EXPIRE_MINUTES`（刷新令牌）。默认刷新令牌过期为 `1440` 分钟（24 小时），访问令牌为 `30` 分钟。

```yaml title="storage/config.env"
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_MINUTES=1440
```

### OIDC 身份验证

```yaml title="storage/config.env"
OIDC_DISCOVERY_URL="https://sso.yourdomain.lan/.well-known/openid-configuration"
OIDC_CLIENT_ID="your-client-id"
OIDC_CLIENT_SECRET="your-client-secret"
OIDC_REDIRECT_URI="https://trip.yourdomain.lan/auth"
```

:::warning
若出现错误，请查看“故障排除”部分。
:::

### 禁用注册

键 `REGISTER_ENABLE` 可设置为 `false` 来禁用注册。

## 故障排除

### SSL 错误 / 证书

检查方法示例：

```dockerfile
$ docker run --rm -it ghcr.io/itskovacs/trip:1 /bin/bash
$ python3
>>> import httpx
>>> httpx.get("https://sso.yourdomain.lan/")
```

如果遇到此问题，可能是容器不信任您的自签名证书。

解决方法建议：基于最新镜像构建自定义镜像并将证书复制进去。

拉取最新 TRIP 镜像：

```bash
docker pull ghcr.io/itskovacs/trip:1
```

创建 `Dockerfile`，将您的 CA 证书复制到镜像中：

```
# 使用最新 TRIP 镜像
FROM ghcr.io/itskovacs/trip:1

# 将 CA 证书复制到镜像中，替换 myCA.crt 为您的证书文件名
COPY myCA.crt /usr/local/share/ca-certificates/
RUN update-ca-certificates
```

构建镜像：

```bash
docker build -t trip-custom-cert .
```

运行时使用自定义镜像：

```bash
docker run -p 8080:8000 -v ./storage:/app/storage trip-custom-cert
```

:::note
在 TRIP 更新时，请重新创建自定义镜像：

```
docker pull ghcr.io/itskovacs/trip:1
docker build -t trip-custom-cert .
```

:::
