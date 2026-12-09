# CozyWeb 容器日志

基于 Dozzle 的 Docker 实时日志界面。Dozzle 通过内部网络访问 HAProxy，由代理限定可访问的 Docker API。

[访问站点](https://logs.cozyweb.cloud/) · [部署说明](deploy/cozyweb/README.md)

## 快速开始

需要 Linux、Docker 和 Docker Compose。为新实例准备环境文件，并查找 Docker 套接字的所属组。

```sh
cd deploy/cozyweb
cp .env.example .env
stat -c '%g' /var/run/docker.sock
```

将输出的数值填入 `.env` 的 `DOCKER_SOCKET_GID`，然后启动容器。

```sh
mkdir -p state/data
docker compose config --quiet
docker compose up -d
```

打开 `http://127.0.0.1:9999` 查看容器日志。

## 部署与维护

Compose 将 Dozzle 绑定到宿主机的回环地址，并将 HAProxy 放在内部网络。通过域名访问时，Caddy 可以加入 `dozzle_frontend` 网络，使用站点示例中的身份验证接入。[Docker Compose](deploy/cozyweb/compose.yaml) · [Docker API 代理规则](deploy/cozyweb/haproxy.cfg) · [Caddy 示例](deploy/cozyweb/Caddyfile.example)

## 上游与许可

部署模板使用 Dozzle **11.4.2** 镜像。仓库保留该版本上游源码及 MIT 许可证，CozyWeb 部分提供 Compose、Docker API 代理规则和 Caddy 模板。[Dozzle 上游](https://github.com/amir20/dozzle) · [上游 README](README.upstream.md) · [许可证](LICENSE)
