# evcc for TerraMaster TOS

TOS 应用仓库说明：evcc 的容器化部署与应用中心打包准备。

## 应用简介

evcc 是一个自托管的电动汽车智能充电管理应用。

- 上游项目：https://evcc.io/
- Docker 镜像：evcc/evcc:pr-36290
- 项目仓库：https://github.com/waskevin/tnas-app-evcc

## 双架构支持

本项目按双架构准备，目标平台为 linux/amd64（x86_64）和 linux/arm64（aarch64）。镜像版本固定为 `pr-36290`，不使用 `latest`。

## Docker 运行示例

```bash
docker run -d --name evcc --restart unless-stopped -p 10186:7070 -e TZ=Asia/Shanghai -v evcc_state:/root/.evcc evcc/evcc:pr-36290
```

官方 Docker 文档要求容器 7070 端口用于 Web UI/API；本包映射为 TOS 端口 10186。命名卷挂载到 `/root/.evcc`，用于保留 SQLite 数据和 Web 配置。首次启动后访问 `http://<NAS-IP>:10186` 完成管理员密码和设备配置；如使用文件配置，可将 `evcc.yaml` 挂载到 `/etc/evcc.yaml`。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 不在仓库、镜像或 Compose 文件中写入密码、令牌和私钥。
- 默认不使用 privileged 或 host network。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。
