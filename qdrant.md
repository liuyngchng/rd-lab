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
