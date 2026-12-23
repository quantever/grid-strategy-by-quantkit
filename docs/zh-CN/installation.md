# 安装与升级

[返回首页](../../README.zh-CN.md) · [首次安装](#安装与启动) · [备份](#备份与迁移) · [升级](#版本升级与回滚) · [回滚](#版本回滚) · [迁移](#主机迁移) · [卸载](#卸载软件)

## 环境要求

| 项目 | 要求 |
| --- | --- |
| Linux | Docker Engine |
| Windows | WSL 2 + Docker Desktop（Linux 容器） |
| CPU | 在 [Docker Hub](https://hub.docker.com/r/quantkit/grid_strategy_by_quantkit/tags) 查看版本支持的平台。多架构镜像会自动匹配主机 |
| 管理端口 | 默认 `8080`，仅限本机访问 |

## 安装 Docker

### Linux

按 [Docker Engine 安装指南](https://docs.docker.com/engine/install/) 选择发行版并安装。使用日常登录的用户打开终端。

### Windows 环境准备

1. 安装 [WSL 2](https://learn.microsoft.com/zh-cn/windows/wsl/install) 和 Ubuntu，首次打开 Ubuntu 时创建 Linux 用户。
2. 安装并启动 [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)，使用 Linux 容器模式。
3. 在 **Settings → General** 中确认已使用 WSL 2 引擎。
4. 打开 **Settings → Resources → WSL Integration**，为使用的发行版启用集成，点击 **Apply**。

![Docker Desktop 设置中红框标出的 WSL Integration 入口](../images/zh-CN/docker-wsl.png)

图中勾选的是默认发行版。如果 Ubuntu 不是默认发行版，请打开 **Ubuntu** 旁的开关。[截图来源：Microsoft WSL 文档](https://github.com/MicrosoftDocs/WSL/blob/main/WSL/media/docker-dashboard.png)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，原图未修改） · [Docker 配置指南](https://docs.docker.com/desktop/features/wsl/)

**后续命令在 Ubuntu 终端中执行。** 请将运行目录放在 Linux 主目录下，避免使用 `/mnt/c/`。

### 检查 Docker

```sh
docker version
```

看到 **Client** 和 **Server** 即可继续。若只有 Client，请检查 Docker 服务或 [WSL 集成设置](#windows-环境准备)。

## 安装与启动

在同一个终端中依次执行以下命令。

### 1. 创建运行目录

```sh
mkdir -p ~/quantkit-grid
cd ~/quantkit-grid
mkdir -p -m 700 runtime
```

### 2. 拉取镜像

从 [Docker Hub](https://hub.docker.com/r/quantkit/grid_strategy_by_quantkit/tags) 拉取 1.0.0 镜像。Docker 自动选择 Linux AMD64 或 ARM64 版本。

```sh
IMAGE=quantkit/grid_strategy_by_quantkit:1.0.0
docker pull "$IMAGE"
```

### 3. 选择端口并启动容器

默认使用 8080。如果端口已占用，启动前只改下方命令中间的端口号。

| 启动参数 | 本机访问地址 |
| --- | --- |
| `-p 127.0.0.1:8080:8080` | http://127.0.0.1:8080 |
| `-p 127.0.0.1:8081:8080` | http://127.0.0.1:8081 |

```sh
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p 127.0.0.1:8080:8080 \
  --stop-timeout 60 \
  "$IMAGE"
```

执行 `docker ps -a`，确认 `quantkit-grid` 的状态为 **Up**。若启动失败，查看[启动排障](faq.md#容器启动与目录权限)或[端口冲突处理](faq.md#web-访问与端口冲突)。

## 本机访问与 SSH 隧道

**本机部署**　打开 [管理界面](http://127.0.0.1:8080)。Windows 用户直接使用 Windows 浏览器。

**远程部署**　在自己的电脑上执行以下命令，将 `user@server` 换成 SSH 用户名和服务器地址。

```sh
ssh -N -L 8080:127.0.0.1:8080 user@server
```

保持终端打开，再访问 [本机地址](http://127.0.0.1:8080)。关闭隧道不会停止服务器上的交易。

| 端口变化 | SSH 参数 | 浏览器地址 |
| --- | --- | --- |
| 服务器改用 8081 | `-L 8080:127.0.0.1:8081` | http://127.0.0.1:8080 |
| 本机 8080 被占用 | `-L 8081:127.0.0.1:8080` | http://127.0.0.1:8081 |

**请勿将管理端口直接开放到公网。**

下一步：[配置 Lighter（Robinhood Chain）](lighter.md) · [配置 Aftermath](aftermath.md) · [设置网格并启动交易](grid-strategy.md#配置市场)

## 容器管理

保持运行容器的主机开机、联网且不休眠。退出 Docker Desktop 可能中断交易，[交易所的挂单仍可能成交](faq.md#使用前常见问题)。

| 操作 | 命令 |
| --- | --- |
| 查看状态 | `docker ps -a` |
| 启动容器 | `docker start quantkit-grid` |
| 停止容器 | `docker stop quantkit-grid` |
| 查看最近 100 行日志 | `docker logs --tail 100 quantkit-grid` |
| 实时查看日志 | `docker logs -f quantkit-grid`，按 Ctrl+C 退出查看 |
| 查看镜像标签 | `docker inspect -f '{{.Config.Image}}' quantkit-grid` |
| 查看当前端口 | `docker port quantkit-grid 8080/tcp`（容器运行时） |

**启动容器后，需在总览手动启动交易。** 正常停机时系统尝试撤销开仓挂单，保留平仓挂单，不主动平仓。

## 运行目录与日志清理

主机上的 `~/quantkit-grid/runtime/` 对应容器内的 `/data`。删除容器后，主机上的文件仍会保留。

| 路径 | 用途 |
| --- | --- |
| `runtime/private/accounts.json` | 账户和可还原的签名密钥 |
| `runtime/config/`、`runtime/market_info/` | 配置和市场资料 |
| `runtime/data/quantkit.db` | 网格和订单状态 |
| `runtime/logs/` | 运行日志 |

磁盘空间不足时，可在停机后清理不再需要的旧日志。请保留数据库和账户文件。

## 备份与迁移

以下命令假设部署目录为 `~/quantkit-grid`。如安装时使用了其他路径，请将后续命令中的目录换成实际路径。

1. 记下[镜像标签和端口](#容器管理)。在总览停止交易进程，到交易所核对挂单和持仓。
2. 停止容器，确认状态为 **Exited**。

```sh
docker stop quantkit-grid
docker ps -a
```

3. 备份整个运行目录。命令成功后会显示备份路径。

```sh
(
  cd ~/quantkit-grid || exit 1
  umask 077
  BACKUP="$PWD/runtime-$(date +%Y%m%d-%H%M%S).tar.gz"
  tar -czf "$BACKUP" runtime &&
    tar -tzf "$BACKUP" >/dev/null &&
    echo "$BACKUP"
)
```

**备份含签名密钥。** 请限制访问，勿上传到公开仓库。迁移时参见[主机迁移](#主机迁移)。

## 版本升级与回滚

### 升级到新版本

先查看[更新记录](../../CHANGELOG.md)，确认数据兼容性。以下步骤在同一终端执行，任何一步失败都请先停止后续操作。

**1. 拉取新镜像。** 将 `目标标签` 换成新版本标签。记下当前版本和端口。

```sh
cd ~/quantkit-grid
docker inspect -f '{{.Config.Image}}' quantkit-grid
docker port quantkit-grid 8080/tcp
docker pull quantkit/grid_strategy_by_quantkit:目标标签
```

**2. 停机备份。** 记下旧标签和端口。在总览停止交易进程，核对交易所挂单和持仓。

```sh
docker stop quantkit-grid
docker ps -a
```

确认状态为 **Exited** 后执行备份。保留输出的路径，供回滚使用。

```sh
(
  cd ~/quantkit-grid || exit 1
  umask 077
  BACKUP="$PWD/runtime-$(date +%Y%m%d-%H%M%S).tar.gz"
  tar -czf "$BACKUP" runtime &&
    tar -tzf "$BACKUP" >/dev/null &&
    echo "$BACKUP"
)
```

**3. 替换容器。** 确认备份成功后再执行。继续使用原来的 `runtime/`。

```sh
docker rm quantkit-grid
```

确认旧容器已删除。填入刚才拉取的版本标签，将 `PORT` 设为原端口。

```sh
PORT=8080
IMAGE=quantkit/grid_strategy_by_quantkit:目标标签
cd ~/quantkit-grid &&
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p "127.0.0.1:${PORT}:8080" \
  --stop-timeout 60 \
  "$IMAGE"
```

**4. 恢复交易。** 打开管理界面，核对版本、账户、市场和[恢复历史网格数据](grid-strategy.md#恢复旧网格或新开网格)选项。核对停机期间的成交、挂单和持仓后，再手动启动交易。

## 版本回滚

<details>
<summary>查看兼容性检查和回滚命令</summary>

**切换镜像不会还原数据库。** 先确认旧版本能否读取当前数据。若无法确认，请先保留现状，不要用旧版直接打开当前数据库。

1. 在总览停止交易，核对交易所挂单和持仓。填入旧标签，拉取旧镜像并停机。若容器已停止，跳过停机命令。

```sh
cd ~/quantkit-grid
docker pull quantkit/grid_strategy_by_quantkit:旧标签
```

拉取成功后再停机。

```sh
docker stop quantkit-grid
docker ps -a
```

2. 确认容器已停止，按数据兼容性选择操作。

| 数据情况 | 操作 |
| --- | --- |
| 旧版可读取当前数据 | 保留当前 `runtime/`，直接进入第 3 步 |
| 旧版无法读取当前数据 | 用下面的命令保留当前目录，恢复升级前的备份 |

将 `备份文件名.tar.gz` 换成升级前生成的文件名。仅恢复自己保存的可信备份。

```sh
BACKUP=~/quantkit-grid/备份文件名.tar.gz
tar -tzf "$BACKUP" >/dev/null &&
  mv -T runtime "runtime-before-rollback-$(date +%Y%m%d-%H%M%S)" &&
  tar -xzf "$BACKUP" &&
  chmod 700 runtime
```

3. 确认运行目录完整后，替换容器。若升级失败后旧容器已删除，跳过 `docker rm`。

```sh
docker rm quantkit-grid
```

确认旧容器已删除。填入刚才拉取的版本标签，将 `PORT` 设为原端口。

```sh
PORT=8080
IMAGE=quantkit/grid_strategy_by_quantkit:旧标签
cd ~/quantkit-grid &&
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p "127.0.0.1:${PORT}:8080" \
  --stop-timeout 60 \
  "$IMAGE"
```

4. 核对版本和账户。**备份不包含备份后的成交。** 请先核对交易所记录、挂单和持仓，再决定是否恢复交易。

</details>

## 主机迁移

<details>
<summary>查看备份传输和恢复步骤</summary>

**旧主机**　按[备份步骤](#备份与迁移)停机并备份。保持旧实例关闭，避免两台主机同时操作同一账户的同一市场。

**新主机**　安装 Docker，确认原版本支持新主机架构。以下命令适用于空的部署目录。替换旧主机地址和备份文件名。

```sh
mkdir -p -m 700 ~/quantkit-grid
cd ~/quantkit-grid
scp user@旧主机:quantkit-grid/备份文件名.tar.gz .
```

确认当前目录没有 `runtime/`，再恢复数据。

```sh
tar -xzf 备份文件名.tar.gz &&
  chmod 700 runtime
```

填入原镜像标签和端口，使用新主机的当前用户启动容器。

```sh
PORT=8080
IMAGE=quantkit/grid_strategy_by_quantkit:原版本标签
docker pull "$IMAGE" &&
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p "127.0.0.1:${PORT}:8080" \
  --stop-timeout 60 \
  "$IMAGE"
```

检查账户、市场、代理地址及[恢复选项](grid-strategy.md#恢复旧网格或新开网格)。核对停机期间的成交和持仓后再启动交易。

</details>

## 卸载软件

<details>
<summary>查看卸载命令和数据保留说明</summary>

**卸载不会自动平仓。** 先[彻底退出策略](grid-strategy.md#彻底退出策略)，到交易所确认挂单和持仓已按计划处理。

| 操作 | 对主机数据的影响 |
| --- | --- |
| 删除容器 | 保留运行目录和备份 |
| 删除镜像 | 保留运行目录和备份 |
| 删除运行目录 | 永久删除该目录中的账户、配置、数据库和日志 |

```sh
IMAGE=$(docker inspect -f '{{.Config.Image}}' quantkit-grid)
docker stop quantkit-grid
docker rm quantkit-grid
```

若其他容器不再使用该镜像，可在同一终端执行 `docker image rm "$IMAGE"`。

如需彻底清除数据，请核对路径后手动删除 `~/quantkit-grid/runtime/`，并单独处理备份和回滚保留的目录。

</details>
