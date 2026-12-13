# Qdrant Docker 部署文档

## 1. 镜像信息

本机已存在镜像：

| 镜像 | 大小 | 版本 |
| --- | --- | --- |
| `qdrant/qdrant:latest` | 406MB | v1.20.3 |

> 版本取自镜像 label `org.opencontainers.image.version`，镜像构建时间为 2026-12-01。

## 2. 端口说明

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| 6333 | HTTP | REST API + Web UI |
| 6334 | gRPC | gRPC API |

容器内数据存放目录：`/qdrant/storage`

## 3. 数据持久化（关键）

Qdrant 把数据写在容器内 `/qdrant/storage`。要实现「容器重启 / 重新部署后数据仍在物理磁盘上」，必须把该目录**绑定挂载**到宿主机的一个物理目录。

宿主机数据目录示例：`/opt/qdrant/storage`

> 只要这个宿主机目录不删，容器删了重建、镜像升级重跑，数据都在。

## 4. 方式一：docker run

```bash
mkdir -p /opt/qdrant/storage

docker run -d \
  --name qdrant \
  --restart unless-stopped \
  -p 6333:6333 \
  -p 6334:6334 \
  -v /opt/qdrant/storage:/qdrant/storage \
  qdrant/qdrant:latest
```

参数说明：

- `-d`：后台运行
- `--name qdrant`：容器名
- `--restart unless-stopped`：开机 / Docker 守护进程重启后自动拉起
- `-p 6333:6333`：REST API + Web UI
- `-p 6334:6334`：gRPC
- `-v /opt/qdrant/storage:/qdrant/storage`：宿主机目录 ↔ 容器数据目录

## 5. 方式二：docker compose（推荐）

`docker-compose.yml`：

```yaml
services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - /opt/qdrant/storage:/qdrant/storage
```

启动：

```bash
docker compose up -d
```

停止（不删数据）：

```bash
docker compose down
```

删除容器但保留数据目录后重跑，数据依然在：

```bash
docker compose down      # 容器没了，/opt/qdrant/storage 还在
docker compose up -d     # 重建容器，数据完好
```

## 6. 验证

```bash
# 1. 容器状态
docker ps | grep qdrant

# 2. 健康检查（返回 {"title":"qdrant - vector search engine", ...}）
curl http://localhost:6333/

# 3. 集合列表
curl http://localhost:6333/collections

# 4. 浏览器打开 Web UI
# http://localhost:6333/dashboard

# 5. 确认数据落在宿主机磁盘
ls -la /opt/qdrant/storage
```

## 7. 常用运维

```bash
# 查看日志
docker logs -f qdrant

# 停止 / 启动
docker stop qdrant
docker start qdrant

# 完整备份：直接打包宿主机数据目录即可
tar -czf qdrant-storage-$(date +%Y%m%d).tar.gz -C /opt/qdrant storage
```

## 8. 权限控制与安全（生产环境必需）

> 开源版 Qdrant 默认**不开启任何认证**，只要能访问端口就能读写数据。上生产环境必须显式配置。本节内容基于 v1.20.3。

### 8.1 认证方式

Qdrant 支持三种 API Key：

| 类型 | 权限 | 适用场景 |
| --- | --- | --- |
| Admin API Key | 全量读写、管理所有集合 | 后端服务、运维 |
| Read-Only API Key | 全局只读 | 纯查询的消费方 |
| Granular (JWT) | 按集合 / 按读写粒度授权（RBAC） | 多租户、细粒度授权 |

认证时把 key 放到请求头 `api-key`：

```bash
curl -H 'api-key: <KEY>' http://localhost:6333/collections
```

### 8.2 核心配置项

两种配置方式等价，环境变量是把嵌套配置项用 `__` 拼接：

| 配置项 | 环境变量 | 说明 |
| --- | --- | --- |
| `service.api_key` | `QDRANT__SERVICE__API_KEY` | 管理员 key（全量权限） |
| `service.read_only_api_key` | `QDRANT__SERVICE__READ_ONLY_API_KEY` | 只读 key |
| `service.jwt_rbac` | `QDRANT__SERVICE__JWT_RBAC` | 开启 JWT 细粒度权限 |
| `service.enforce_internal_auth` | `QDRANT__SERVICE__ENFORCE_INTERNAL_AUTH` | 内部 p2p 认证（v1.20 起默认开启，单机无影响） |
| `audit.enabled` | `QDRANT__AUDIT__ENABLED` | 审计日志开关 |
| `audit.dir` | `QDRANT__AUDIT__DIR` | 审计日志目录 |
| `service.enable_tls` | `QDRANT__SERVICE__ENABLE_TLS` | HTTPS |
| `tls.cert` / `tls.key` | `QDRANT__TLS__CERT` / `QDRANT__TLS__KEY` | 证书 / 私钥路径 |

### 8.3 推荐部署：compose 开启认证

```yaml
services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    ports:
      - "6333:6333"
      - "6334:6334"
    environment:
      # 管理员 key —— 全量权限，务必改成强随机值
      QDRANT__SERVICE__API_KEY: "change-me-admin-key"
      # 只读 key —— 仅供查询使用
      QDRANT__SERVICE__READ_ONLY_API_KEY: "change-me-read-only-key"
      # 开启审计日志
      QDRANT__AUDIT__ENABLED: "true"
      QDRANT__AUDIT__DIR: "/qdrant/storage/audit"
      QDRANT__AUDIT__ROTATION: "daily"
      QDRANT__AUDIT__MAX_LOG_FILES: "7"
    volumes:
      - /opt/qdrant/storage:/qdrant/storage
```

等价的 `docker run`：

```bash
docker run -d \
  --name qdrant \
  --restart unless-stopped \
  -p 6333:6333 \
  -p 6334:6334 \
  -e QDRANT__SERVICE__API_KEY='change-me-admin-key' \
  -e QDRANT__SERVICE__READ_ONLY_API_KEY='change-me-read-only-key' \
  -e QDRANT__AUDIT__ENABLED=true \
  -e QDRANT__AUDIT__DIR=/qdrant/storage/audit \
  -e QDRANT__AUDIT__ROTATION=daily \
  -e QDRANT__AUDIT__MAX_LOG_FILES=7 \
  -v /opt/qdrant/storage:/qdrant/storage \
  qdrant/qdrant:latest
```

### 8.4 生成强随机 key

```bash
# 推荐用足够长的随机串作为 key
openssl rand -hex 32
```

### 8.5 验证认证已生效

```bash
# 不带 key —— 应返回 403 Forbidden
curl -i http://localhost:6333/collections

# 带管理员 key —— 正常返回
curl -H 'api-key: change-me-admin-key' http://localhost:6333/collections

# 只读 key —— 可以读集合列表
curl -H 'api-key: change-me-read-only-key' http://localhost:6333/collections

# 只读 key 创建集合 —— 应被拒绝（403）
curl -X PUT \
  -H 'api-key: change-me-read-only-key' \
  -H 'content-type: application/json' \
  http://localhost:6333/collections/test \
  -d '{"vectors":{"size":4,"distance":"Cosine"}}'
```

Web UI 打开 `http://localhost:6333/dashboard` 后，在界面里填 `api-key` 即可登录。

### 8.6 细粒度授权（JWT / RBAC）

需要多租户、按集合授权时，开启 JWT 并生成带权限的 token：

```bash
QDRANT__SERVICE__JWT_RBAC=true
```

JWT 用 HS256 算法、以 `api_key` 作为签名密钥。`access` 声明控制权限：全局 `"r"` 只读、`"m"` 管理；也可按集合指定 `"rw"` / `"r"`。

```bash
# 用 jwt-cli 生成一个只读 token（注意 --secret 用你的 api_key）
jwt encode --payload '{"access":"r","exp":1766055305}' --secret 'change-me-admin-key'
```

客户端用该 token 替代 api-key 放在 `api-key` 头里即可。

### 8.7 网络绑定

避免把服务暴露到公网 / 所有网卡。本机开发可只绑回环地址：

```bash
# 只允许本机访问
docker run -p 127.0.0.1:6333:6333 qdrant/qdrant
```

或用配置限定监听地址：

```bash
-e QDRANT__SERVICE__HOST=127.0.0.1
```

生产环境绑到内网 IP / 私有网卡，外网一律走反向代理。

### 8.8 TLS（重要提醒）

API key 通过 HTTP 明文传输会被窃取，**生产环境必须启用 HTTPS**。推荐在 Qdrant 前面放 Nginx/Caddy 等反向代理终结 TLS；也可用 Qdrant 自带 TLS：

```yaml
    environment:
      QDRANT__SERVICE__ENABLE_TLS: "true"
      QDRANT__TLS__CERT: "/qdrant/tls/cert.pem"
      QDRANT__TLS__KEY: "/qdrant/tls/key.pem"
```

并把证书目录挂载进容器。启用后走 `https://`。

### 8.9 用 config.yaml 统一管理（可选）

不想全用环境变量时，可把配置写进 `config.yaml` 挂载到 `/qdrant/config/config.yaml`：

```yaml
log_level: INFO
service:
  api_key: "change-me-admin-key"
  read_only_api_key: "change-me-read-only-key"
  jwt_rbac: true
  host: 0.0.0.0
audit:
  enabled: true
  dir: /qdrant/storage/audit
  rotation: daily
  max_log_files: 7
storage:
  storage_path: /qdrant/storage
```

```bash
docker run -d \
  --name qdrant \
  -p 6333:6333 -p 6334:6334 \
  -v /opt/qdrant/config.yaml:/qdrant/config/config.yaml \
  -v /opt/qdrant/storage:/qdrant/storage \
  qdrant/qdrant:latest
```
