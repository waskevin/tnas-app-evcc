# evcc for TerraMaster TOS

evcc  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

evcc 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://evcc.io/
- Docker 镜像：evcc/evcc:pr-36290
- 项目仓库：https://github.com/waskevin/tnas-app-evcc

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 pr-36290，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name evcc --restart unless-stopped -p 10186:7070 -e TZ=Asia/Shanghai -v evcc_state:/root/.evcc evcc/evcc:pr-36290
```

官方 Docker 文档要求将容器 7070 端口用于 Web UI/API；本包映射为 TOS 端口 10186。官方文档推荐将命名卷挂载到 `/root/.evcc`，以保持 SQLite 数据和 Web 配置在升级后不丢失。也可以将配置文件挂载到 `/etc/evcc.yaml`，但首次配置优先通过 Web UI 完成。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 evcc 上游项目许可证为准。

## 相关链接

- 上游：https://evcc.io/
- 镜像：https://hub.docker.com/r/evcc/evcc


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
