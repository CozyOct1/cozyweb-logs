# CozyWeb 容器日志部署

模板使用 Dozzle 11.4.2 和 HAProxy。Dozzle 通过内部网络访问 [HAProxy](haproxy.cfg)，其 Docker API 规则允许读取日志和状态所需的路径。

需要 Linux、Docker 和 Docker Compose。通过以下命令确认套接字所属组，并将数值写到本机的 `.env` 后启动。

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

在 `http://127.0.0.1:9999` 检查日志界面。Caddy 可加入 `dozzle_frontend` 并使用 [站点示例](Caddyfile.example)。对外接入前，在 Caddy 环境提供 `COZYWEB_LOGS_AUTH_USER` 和 Argon2id 格式的 `COZYWEB_LOGS_AUTH_HASH`。
