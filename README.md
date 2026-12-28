# FastPan

FastPan 将服务器上的目录通过网页提供浏览、上传、下载和分享功能。

## SQLite 数据

分享记录保存在 `DATA_DIR/fastpan.sqlite3`。本地运行时默认使用项目下的
`data/`，Docker Compose 将主机的 `./data` 挂载到容器。文件仍保存在
`STORAGE_DIR`，数据库目录必须位于文件存储目录之外。

首次升级前，将旧版 `shares.json` 备份并复制到 `./data/shares.json`。
如果旧版通过 Docker 运行，这个文件可能位于旧容器的 `/app/shares.json`，
应在重建容器前取出。程序在启动时一次性导入旧记录，保留分享标识、到期时间和密码校验信息。
继续使用原来的 `SECRET_KEY`，已有密码分享才能继续通过验证。

## Docker Compose

在项目目录准备 `.env`，设置 `USERNAME`、`PASSWORD`、`SECRET_KEY`
和站点的 `BASE_URL`，然后运行 `docker compose up -d --build`。
部署在 HTTPS 反向代理后时，可将 Compose 中的端口映射绑定到回环地址。
