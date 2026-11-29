# Ergo for TerraMaster TOS

TOS 应用仓库说明：Ergo 的容器化部署与应用中心打包准备。

## 应用简介

Ergo 是 Ergo 区块链的全节点，负责连接 P2P 网络、验证区块并提供节点 REST API。

- 上游项目：https://ergo.chat/
- 官方 Docker 安装：https://learn.ergoplatform.com/node/install/docker/
- Docker 镜像：ergoplatform/ergo@sha256:83a58d1b
- 项目仓库：https://github.com/waskevin/tnas-app-ergo

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像按内容摘要固定为 sha256-83a58d1b，不使用 latest。

## Docker 运行示例

```bash
docker compose up -d
```

TOS 将 P2P 端口 9030 映射为 10030、节点 REST API 9052 映射为 10196。`/home/ergo/.ergo` 使用 `ergo_data` 持久化卷保存区块链数据和节点配置；REST API 不应直接暴露到公网。

## 配置与数据

- 数据目录：`/home/ergo/.ergo`。
- REST API：容器 9052（TOS 10196）。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Ergo 上游项目许可证为准。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://ergo.chat/
- 镜像：https://hub.docker.com/r/ergoplatform/ergo


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

