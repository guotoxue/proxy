# Mihomo Docker 配置仓库

本仓库用于通过 Docker Compose 运行 Mihomo（MetaCubeX 版本），包含运行所需的编排文件与核心配置。适合在服务器或开发机上快速部署与维护。

## 目录结构
- `docker-compose.yml`：容器编排文件，使用 `host` 网络并挂载 `./config` 到容器内配置目录。
- `config/config.yaml`：核心配置（端口、规则、DNS、订阅等）。
- `config/GeoSite.dat`、`config/geoip.metadb`：GeoSite/GeoIP 数据库。
- `config/cache.db`：运行时缓存文件，可删除后自动重建。
- `config/ui/`：面板静态文件目录（首次启用面板时自动下载）。

## 快速开始
```bash
docker compose up -d
```

常用命令：
- `docker compose logs -f mihomo`：查看启动与运行日志。
- `docker compose restart mihomo`：修改 `config/config.yaml` 后重启生效。
- `docker compose down`：停止并移除容器。
- `docker compose pull`：更新镜像版本。

## 配置要点
- 主要配置集中在 `config/config.yaml`，包括端口、规则、DNS 和面板设置。
- `external-controller` 监听在 `0.0.0.0` 时请配置防火墙，并更新 `secret` 以避免被扫描。
- 面板通过 `external-ui` 和 `external-ui-url` 启用，UI 文件会下载到 `config/ui/`。
- 如需启用 TUN 模式，需将 `tun.enable` 设为 `true`，并确保宿主机支持（已在 `docker-compose.yml` 中添加 `NET_ADMIN`）。

## 变更建议
- 修改配置前先备份 `config/config.yaml`。
- 订阅或规则更新后重启容器以生效。

