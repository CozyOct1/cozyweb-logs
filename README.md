# CozyWeb 容器日志

`logs.cozyweb.cloud` 使用 Dozzle 查看 Docker 容器的实时日志。仓库保留 Dozzle 上游源码，并提供 CozyWeb 的 Compose 模板。服务通过内部网络访问 HAProxy，由代理限定其可访问的 Docker API。

[![部署镜像 Dozzle 11.4.2](https://img.shields.io/badge/Dozzle-11.4.2-2563eb)](deploy/cozyweb/compose.yaml)
[![上游许可证 MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

[上游 README](README.upstream.md) · [部署说明](deploy/cozyweb/README.md)

## 启动日志界面

需要 Linux、Docker 和 Docker Compose。查看 Docker 套接字所属组，把数值填入 `.env` 的 `DOCKER_SOCKET_GID`。

```sh
cd deploy/cozyweb
cp .env.example .env
stat -c '%g' /var/run/docker.sock
```

```sh
mkdir -p state/data
docker compose config --quiet
docker compose up -d
```

在 `http://127.0.0.1:9999` 打开日志界面。域名接入通过带身份验证的 Caddy 站点完成。[Docker API 代理规则](deploy/cozyweb/haproxy.cfg) · [Caddy 样例](deploy/cozyweb/Caddyfile.example)

## 上游与许可

Dozzle 的开源代码和发行记录由上游维护。仓库附带上游 MIT 许可证。[Dozzle 上游](https://github.com/amir20/dozzle) · [许可证](LICENSE)
