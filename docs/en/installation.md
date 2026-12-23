# Installation and upgrades

[Home](../../README.md) · [Install](#install-and-start) · [Backups](#backups) · [Upgrade](#upgrade) · [Rollback](#rollback) · [Migration](#migration) · [Uninstall](#uninstall)

## Requirements

| Item | Requirement |
| --- | --- |
| Linux | Docker Engine |
| Windows | WSL 2 and Docker Desktop in Linux container mode |
| CPU | Check [Docker Hub](https://hub.docker.com/r/quantkit/grid_strategy_by_quantkit/tags) for supported platforms. Docker selects the matching variant automatically |
| Dashboard | Port 8080 by default, local access only |

## Install Docker

### Linux

Follow the [Docker Engine instructions](https://docs.docker.com/engine/install/) for your distribution. Open a terminal as your usual user.

### Windows

1. Install [WSL 2](https://learn.microsoft.com/en-us/windows/wsl/install) and Ubuntu. Create a Linux user when you first open Ubuntu.
2. Install and start [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) in Linux container mode.
3. Under **Settings → General**, check that the WSL 2 engine is active.
4. Under **Settings → Resources → WSL Integration**, enable your distribution and select **Apply**.

![WSL Integration tab highlighted in Docker Desktop](../images/en/docker-wsl.png)

The screenshot shows integration enabled for the default distribution. If Ubuntu is not the default, turn on the **Ubuntu** switch. [Original screenshot by Microsoft](https://github.com/MicrosoftDocs/WSL/blob/main/WSL/media/docker-dashboard.png) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), unchanged) · [Docker WSL guide](https://docs.docker.com/desktop/features/wsl/)

**Run the remaining commands in the Ubuntu terminal.** Keep the runtime directory in your Linux home directory, outside `/mnt/c/`.

### Check Docker

```sh
docker version
```

Look for both **Client** and **Server**. If only Client appears, check the Docker service or [WSL integration](#windows).

## Install and start

Run these commands in order in the same terminal.

### 1. Create the runtime directory

```sh
mkdir -p ~/quantkit-grid
cd ~/quantkit-grid
mkdir -p -m 700 runtime
```

### 2. Pull the image

Pull version 1.0.0 from [Docker Hub](https://hub.docker.com/r/quantkit/grid_strategy_by_quantkit/tags). Docker selects Linux AMD64 or ARM64 automatically.

```sh
IMAGE=quantkit/grid_strategy_by_quantkit:1.0.0
docker pull "$IMAGE"
```

### 3. Choose a port and start the container

If 8080 is busy, change only the middle port in the command below.

| Port mapping | Local URL |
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

Run `docker ps -a` and look for **Up** next to `quantkit-grid`. See [startup issues](faq.md#container-startup) or [port conflicts](faq.md#web-access-and-port-conflicts) if it fails.

## Local access and SSH tunnels

**Local host** — Open the [dashboard](http://127.0.0.1:8080). On Windows, use your Windows browser.

**Remote server** — Run this on your computer. Replace `user@server` with your SSH username and server address.

```sh
ssh -N -L 8080:127.0.0.1:8080 user@server
```

Keep the terminal open and visit [the local URL](http://127.0.0.1:8080). Closing the tunnel leaves trading running on the server.

| Change | SSH option | Browser URL |
| --- | --- | --- |
| Server uses 8081 | `-L 8080:127.0.0.1:8081` | http://127.0.0.1:8080 |
| Local 8080 is busy | `-L 8081:127.0.0.1:8080` | http://127.0.0.1:8081 |

**Keep the management port off the public internet.**

Next steps · [Lighter (Robinhood Chain)](lighter.md) · [Aftermath](aftermath.md) · [Configure a grid](grid-strategy.md#configure-a-market)

## Container management

Keep the Docker host online and awake. Quitting Docker Desktop may interrupt trading. [Orders on the exchange may still fill](faq.md#before-you-start).

| Task | Command |
| --- | --- |
| Check status | `docker ps -a` |
| Start | `docker start quantkit-grid` |
| Stop | `docker stop quantkit-grid` |
| Show recent logs | `docker logs --tail 100 quantkit-grid` |
| Follow logs | `docker logs -f quantkit-grid`. Press Ctrl+C to stop viewing |
| Show image tag | `docker inspect -f '{{.Config.Image}}' quantkit-grid` |
| Show host port | `docker port quantkit-grid 8080/tcp` while running |

**Start trading manually in Overview after starting the container.** Normal shutdown attempts to cancel entry orders. Closing orders stay open and positions are not automatically closed.

## Runtime files and logs

The host directory `~/quantkit-grid/runtime/` maps to `/data` in the container. Removing the container leaves these files on the host.

| Path | Contents |
| --- | --- |
| `runtime/private/accounts.json` | Accounts and recoverable signing keys |
| `runtime/config/` and `runtime/market_info/` | Settings and market data |
| `runtime/data/quantkit.db` | Grid and order history |
| `runtime/logs/` | Runtime logs |

If disk space runs low, stop the container before deleting obsolete logs. Keep the database and account files.

## Backups

Replace `~/quantkit-grid` throughout these instructions if you installed elsewhere.

1. Record the [image tag and port](#container-management). Stop the trading process in Overview and check open orders and positions on the exchange.
2. Stop the container and confirm its status is **Exited**.

```sh
docker stop quantkit-grid
docker ps -a
```

3. Back up the entire runtime directory. The command prints the backup path on success.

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

**Backups contain signing keys.** Restrict access and keep them out of public repositories. See [Migration](#migration) to move to another host.

## Upgrade

Check the [changelog](../../CHANGELOG.md) for data compatibility. Use one terminal and resolve any errors before continuing.

**1. Pull the new image.** Replace `TARGET_TAG` with your target version. Record the current version and host port.

```sh
cd ~/quantkit-grid
docker inspect -f '{{.Config.Image}}' quantkit-grid
docker port quantkit-grid 8080/tcp
docker pull quantkit/grid_strategy_by_quantkit:TARGET_TAG
```

**2. Stop and back up.** Stop the trading process in Overview and check orders and positions on the exchange.

```sh
docker stop quantkit-grid
docker ps -a
```

Once the status is **Exited**, run the backup and save the path for rollback.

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

**3. Replace the container.** Confirm the backup succeeded first. Keep the original `runtime/` directory.

```sh
docker rm quantkit-grid
```

Once the old container is gone, enter the same `TARGET_TAG` you just pulled and set `PORT` to the original host port.

```sh
PORT=8080
IMAGE=quantkit/grid_strategy_by_quantkit:TARGET_TAG
cd ~/quantkit-grid &&
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p "127.0.0.1:${PORT}:8080" \
  --stop-timeout 60 \
  "$IMAGE"
```

**4. Resume trading.** Check the version, accounts, markets and [Restore grid history](grid-strategy.md#restore-or-start-fresh) setting. Check fills during downtime, open orders and positions before starting trading manually.

## Rollback

<details>
<summary>Check compatibility and restore an earlier version</summary>

**Changing the image does not restore the database.** Check whether the previous release can read the current data. If unsure, preserve the files and avoid opening them with the older release.

1. Stop trading in Overview. Check open orders and positions. Replace `OLD_TAG` with the previous version.

```sh
cd ~/quantkit-grid
docker pull quantkit/grid_strategy_by_quantkit:OLD_TAG
```

Stop the container only after the pull succeeds. Skip the stop command if already stopped.

```sh
docker stop quantkit-grid
docker ps -a
```

2. Confirm the container has stopped and choose the appropriate recovery path.

| Compatibility | Action |
| --- | --- |
| Older release supports the current data | Keep `runtime/` and continue to step 3 |
| Incompatible | Preserve the current directory and restore a pre-upgrade backup below |

Replace `BACKUP_FILE.tar.gz` with your backup filename. Restore only your own trusted backups.

```sh
BACKUP=~/quantkit-grid/BACKUP_FILE.tar.gz
tar -tzf "$BACKUP" >/dev/null &&
  mv -T runtime "runtime-before-rollback-$(date +%Y%m%d-%H%M%S)" &&
  tar -xzf "$BACKUP" &&
  chmod 700 runtime
```

3. Check that the runtime directory is complete. Skip the removal command if the upgrade already removed the old container.

```sh
docker rm quantkit-grid
```

After removal, enter the same `OLD_TAG` you pulled and set `PORT` to the original host port.

```sh
PORT=8080
IMAGE=quantkit/grid_strategy_by_quantkit:OLD_TAG
cd ~/quantkit-grid &&
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p "127.0.0.1:${PORT}:8080" \
  --stop-timeout 60 \
  "$IMAGE"
```

4. Verify the version and accounts. **The backup excludes later fills.** Check exchange records, open orders and positions before resuming.

</details>

## Migration

<details>
<summary>Transfer and restore a backup on another host</summary>

**Old host** — [Stop and back up](#backups). Keep the old instance stopped so two instances cannot trade the same market on the same account.

**New host** — Install Docker and check that the original version supports the CPU architecture. Use an empty deployment directory. Replace `user@OLD_HOST` and `BACKUP_FILE.tar.gz` with your SSH destination and backup filename.

```sh
mkdir -p -m 700 ~/quantkit-grid
cd ~/quantkit-grid
scp user@OLD_HOST:quantkit-grid/BACKUP_FILE.tar.gz .
```

Confirm that the current directory contains no `runtime/` before restoring.

```sh
tar -xzf BACKUP_FILE.tar.gz &&
  chmod 700 runtime
```

Set `ORIGINAL_TAG` and `PORT` to the original version and host port. Start the container as the current user.

```sh
PORT=8080
IMAGE=quantkit/grid_strategy_by_quantkit:ORIGINAL_TAG
docker pull "$IMAGE" &&
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p "127.0.0.1:${PORT}:8080" \
  --stop-timeout 60 \
  "$IMAGE"
```

Check accounts, markets, proxy settings and [recovery options](grid-strategy.md#restore-or-start-fresh). Reconcile fills during downtime and current positions before starting trading.

</details>

## Uninstall

<details>
<summary>Remove the software and decide which data to keep</summary>

**Uninstalling does not close positions.** [Exit the strategy](grid-strategy.md#exit-the-strategy) and confirm the status of orders and positions on the exchange first.

| Action | Impact on host data |
| --- | --- |
| Remove container | Runtime directory and backups remain |
| Remove image | Runtime directory and backups remain |
| Delete runtime directory | Permanently removes the accounts, settings, database and logs in that directory |

```sh
IMAGE=$(docker inspect -f '{{.Config.Image}}' quantkit-grid)
docker stop quantkit-grid
docker rm quantkit-grid
```

If no other container needs the image, run `docker image rm "$IMAGE"` in the same terminal.

To erase local data, verify the path before manually deleting `~/quantkit-grid/runtime/`. Handle backups and preserved rollback directories separately.

</details>
