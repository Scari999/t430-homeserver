# T430 Home Server: Operations Guide (SOP)

## 1. Overview

| Item | Value |
|---|---|
| Server | Lenovo ThinkPad T430, hostname `akmon` |
| OS | Debian 13, headless (no desktop) |
| IP | `192.168.1.32` (reserved on the router by MAC address) |
| User | `boss` (sudo). SSH is key-only, root login disabled |
| Control machine | Linux Mint desktop (Ansible, kubectl, git live here) |
| Repo | GitHub `t430-homeserver` (private), local copy `~/t430-homeserver` on Mint |

Rule: a VPN on Mint blocks access to the home network. Disconnect it or enable "allow local network" before using anything below.

## 2. Services and addresses

| Service | Address | Notes |
|---|---|---|
| Jellyfin | `http://192.168.1.32:8096` | Use the IP on TVs. Movies `/data/movies`, music `/data/music` |
| Samba share | `smb://akmon.local/media` | User `boss`. Password is in `~/homeserver/.env` and your password manager |
| Grafana | `http://akmon.local:3000` | Dashboard "Node Exporter Full" (ID 1860), Telegram alerts |
| Prometheus | `http://akmon.local:9090` | Targets page: `/targets` |
| Portainer | `https://akmon.local:9443` | Docker and k3s in one UI. LAN only, never port-forward |
| Nginx Proxy Manager | `http://akmon.local:81` | Installed, not in active use |
| k3s API | `https://192.168.1.32:6443` | Used by `kubectl` on Mint |
| Pi-hole | `http:/akmon.local:8081/admin` | DNS on port 53. Devices are pointed at `192.168.1.32` by hand |
| FreshRSS | `http://192.168.1.32:8082` | RSS reader. Phone and tablet apps use `http://192.168.1.32:8082/api/greader.php` with the API password. LAN only |

Containers (9): jellyfin, samba, npm, node-exporter, prometheus, grafana, portainer, pi-hole, freshrss.

## 3. Where things live

| What | Path (on the T430) |
|---|---|
| Main compose file and `.env` | `~/homeserver/` |
| Portainer compose file | `~/homeserver/portainer/` |
| Media | `/srv/media/movies`, `/srv/media/music`, `/srv/media/anime` |
| Jellyfin config | `/srv/jellyfin/config` |
| Prometheus config and data | `/srv/prometheus/config/prometheus.yml`, `/srv/prometheus/data`. Repo copy of the config: `ansible/files/prometheus.yml` |
| Grafana data | `/srv/grafana/data` (owned by UID 472, do not change) |
| k3s kubeconfig | `/etc/rancher/k3s/k3s.yaml` (on Mint: `~/.kube/config`) |
| Playbooks (on Mint) | `~/t430-homeserver/ansible/` (`site.yml`, `k3s.yml`, `portainer.yml`, `freshrss.yml`) |
| Pi-hole compose file and '.env' | `~/homeserver/pihole/` |
| Pi-hole data | `/srv/pihole/etc-pihole` |
| FreshRSS compose file and `.env` | `~/homeserver/freshrss/` |
| FreshRSS data | `/srv/freshrss/data` (owned by www-data, UID 33; the `cache` folder inside is rebuilt automatically) and `/srv/freshrss/extensions` |
| Backup repository (on the G72) | `/srv/backup/akmon` |
| Backup password and settings | `/etc/restic/` (`password`, `restic.env`), SSH key `/root/.ssh/akmon-backup` |
| Backup script and units | `/usr/local/sbin/restic-backup.sh`, `/etc/systemd/system/restic-backup.service` and `.timer` |
| Backup status for monitoring | `/var/lib/node_exporter/textfile/backup.prom` |

## 4. Everyday commands

Connect: `ssh boss@akmon.local` (or `ssh boss@192.168.1.32` if the name does not resolve).

### System

| Command | What it does |
|---|---|
| `uptime` | Time since last boot, load average |
| `free -h` | RAM and swap usage |
| `df -h /srv` | Free disk space (SSD is 224 GB) |
| `ip -4 a` | Shows the server's IP address |
| `sudo reboot` | Restart the server |
| `sudo poweroff` | Safe shutdown. Always use this, never hold the power button |
| `sudo apt update && sudo apt upgrade -y` | Install OS updates. Reboot after kernel updates |
| `sudo systemctl status docker` | Is a service running? (also `k3s`, `ssh`, `fail2ban`) |
| `sudo journalctl -u k3s --since "1 hour ago"` | Recent logs of a service |
| `sudo fail2ban-client status sshd` | Banned IPs and failed SSH attempts |
| `sudo fail2ban-client set sshd unbanip IP` | Unban an IP (for example yourself) |

### Docker (run in `~/homeserver` for the main stack)

| Command | What it does |
|---|---|
| `docker ps` | Running containers and their status |
| `docker ps -a` | All containers, including stopped or crashed ones |
| `docker logs NAME --tail 50` | Last 50 log lines of a container |
| `docker restart NAME` | Restart one container |
| `docker compose up -d` | Start everything in the compose file, apply file changes |
| `docker compose down` | Stop and remove containers (data in `/srv` is kept) |
| `docker compose pull` | Download newer images (then run `up -d`) |
| `docker stats --no-stream` | CPU and RAM per container |
| `docker system df` | Disk used by Docker |
| `docker image prune` | Delete unused images to free space |
| `docker exec pihole pihole -g` | Update Pi-hole's blocklists (gravity) |
| `nslookup doubleclick.net 192.168.1.32` | Test Pi-hole from another machine. A blocked domain returns `0.0.0.0` |

### FreshRSS (on the T430, in `~/homeserver/freshrss`)

| Command | What it does |
|---|---|
| `docker compose up -d` | Start, or apply a changed compose file (normally done by `freshrss.yml`) |
| `docker exec --user www-data freshrss php ./app/actualize_script.php` | Refresh all feeds now |
| `docker exec freshrss crontab -l` | Show the refresh schedule (minutes 13 and 43 of every hour) |
| `docker logs --tail 30 freshrss` | Read the recent log. Feed warnings are marked `[warning]` |

### Kubernetes (on Mint; on the T430 prefix with `sudo k3s`)

| Command | What it does |
|---|---|
| `kubectl get nodes` | Node status (expect `Ready`) |
| `kubectl get pods -A` | All pods in all namespaces |
| `kubectl describe pod NAME` | Details and events for a pod |
| `kubectl logs NAME` | Pod logs |
| `kubectl delete deployment NAME` | Remove a deployment |

### Ansible and git (on Mint, in `~/t430-homeserver/ansible`)

| Command | What it does |
|---|---|
| `ansible homeserver -i hosts.ini -m ping` | Test the connection to the server |
| `ansible-playbook -i hosts.ini site.yml -K --check --diff` | Dry run: shows what would change, changes nothing |
| `ansible-playbook -i hosts.ini site.yml -K` | Apply. `-K` asks for the `boss` sudo password |
| `git add . && git commit -m "message" && git push` | Save changes to GitHub |

Playbooks: `site.yml` (OS, Docker, fail2ban, lid-closing setting, stack), `k3s.yml` (Kubernetes), `portainer.yml` (Portainer and k3s agent), `freshrss.yml` (FreshRSS), `backup-target.yml` (backup computer) and `backup.yml` (backups on the server).

### Backup and restore (on Mint unless noted)

| Command | What it does |
|---|---|
| `~/t430-homeserver/scripts/backup-and-shutdown.sh` | Run a backup (power the G72 on first, VPN off). Shuts the G72 down when the backup succeeds |
| `ssh -t boss@akmon.local "sudo systemctl start restic-backup.service"` | Run a backup without shutting the G72 down |
| `ssh -t boss@akmon.local "sudo journalctl -u restic-backup.service -n 40 --no-pager"` | Read the log of the last backup |
| `sudo bash -c 'set -a; . /etc/restic/restic.env; restic snapshots'` (on the T430) | List the backup copies |
| `sudo bash -c 'set -a; . /etc/restic/restic.env; restic restore latest --target /var/tmp/restore-test'` (on the T430) | Restore everything to a temporary folder. Delete it afterwards, it contains secrets |
| `sudo bash -c 'set -a; . /etc/restic/restic.env; restic restore latest --target /var/tmp/restore-file --include /path/to/file'` (on the T430) | Restore one file. It lands under `/var/tmp/restore-file/path/to/file` |
| `ansible-playbook -i hosts.ini backup-target.yml -K` | Set up the backup computer (G72) |
| `ansible-playbook -i hosts.ini backup.yml -K` | Set up backups on the server (the G72 must be on) |

Test results: `docs/restore-test-report.md`.

## 5. Power loss or reboot: bring everything back

Docker, k3s, ssh, fail2ban and avahi start at boot, and containers use `restart: unless-stopped`, so most things return on their own.

1. Power on. If the laptop stayed off after the outage, press the power button.
2. Wait about 3 minutes. From Mint (VPN off): `ping 192.168.1.32`.
3. `ssh boss@akmon.local`
4. Check services: `systemctl is-active docker k3s ssh fail2ban avahi-daemon` (all should say `active`).
5. Check containers: `docker ps`. Expect 8 running.
6. If any are missing:
   - `cd ~/homeserver && docker compose up -d`
   - `cd ~/homeserver/portainer && docker compose up -d`
   - `cd ~/homeserver/pihole && docker compose up -d`
7. Check Kubernetes from Mint: `kubectl get nodes` (`Ready`). If not, on the T430: `sudo systemctl restart k3s`.
8. Verify:
   - Prometheus targets page: both `prometheus` and `node` are UP
   - Jellyfin loads and plays
   - Samba share mounts
   - Grafana alerts will message you if something is still down

Prevent surprises (not confirmed as configured in this build, check them):
- **Lid close (configured):** the lid can be closed without the server suspending. The setting is in '/etc/system.md/login.conf.d/lid.conf' and in 'site.yml'. (By default a Debian laptop suspends when the lid closes. Set `HandleLidSwitch=ignore` and `HandleLidSwitchExternalPower=ignore` in `/etc/systemd/logind.conf`, then reboot.)
- **BIOS power-on after AC loss: not configured (optional)** After a long outage that drains the battery, the server stays off until the power button is pressed. The "Host down" alert singals this.
- The battery acts as a short backup. A long outage that drains it needs the manual power-on above.

## 6. Updates

- **OS:** `sudo apt update && sudo apt upgrade -y`, then `sudo reboot` if the kernel changed.
- **Containers:** `cd ~/homeserver && docker compose pull && docker compose up -d`. Images use `latest`, so an update can change behavior. Check `docker ps` and Grafana afterwards.
- **Changing the stack:** edit `~/t430-homeserver/ansible/files/docker-compose.yml` on Mint, run the playbook, commit and push. Do not edit the file by hand on the server.

## 7. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Nothing on the server reachable from Mint | VPN is on. Disconnect or allow local network. Then `ping 192.168.1.32` |
| `akmon.local` does not resolve (TVs, phones) | Use the IP `192.168.1.32` instead |
| `Permission denied (publickey)` on SSH | Wrong key or different user. Test `ssh -v boss@akmon.local`. Try the IP |
| Samba: cannot write to `movies` or `music` | Run `docker restart samba` (re-applies ownership). The playbook must not set owner or mode on those folders |
| Samba login fails | Wrong password. Clear the saved one in the Mint keyring and retype |
| Jellyfin does not show new files | Dashboard, Libraries, Scan All Libraries. Check the folder is mounted: `docker exec jellyfin ls /data` |
| Jellyfin "fatal error" with subtitles | Image-based or `.ass` subtitles force a burn-in transcode. Use a text `.srt` track, or play with subtitles off |
| Video stutters | HEVC cannot be hardware-decoded on this GPU (HD4000: H.264 only). Prefer H.264 files |
| Grafana shows no data | Prometheus `/targets` page: if `node` is down, check `docker ps` for node-exporter |
| Grafana data source error "http server gave http response to https client" | The URL must start with `http://`, not `https://` |
| No Telegram alert | Grafana, Alerting, Contact points, press Test. Check the bot token and chat ID |
| Portainer setup token or 403 | `docker restart portainer`, then `docker logs portainer 2>&1 \| grep setup_token`, use the new token within 5 minutes |
| Disk nearly full | `df -h /srv`, `docker system df`, `docker image prune` |
| A device has no internet after settings its DNS to Pi-hole | The server is off or Pi-hole is down. Set the device's DNS back to automatic, then check `docker pss --filter name=pi-hole` |
| Ads still show on device | The device's DNS s not set to `192.168.1.32`, or its browser uses its own encrypted DNS. Youtube ads cannot be blocked by DNS |
| A container keeps restarting | `docker logs NAME --tail 50` and read the last error |
| `curl` download from paste.rs is 435 bytes | That is the 404 page. Good to know if you are using paste.rs |
| TV or monitor cannot connect to Jellyfin | Use `http://192.168.1.32:8096` (IP, `http`, port 8096) and make sure the device is on the same network as the server |

## 8. Rebuild from scratch (SSD failure or reinstall)

1. Install Debian 13 netinst, headless: hostname `akmon`, user `boss` with sudo, root password blank, SSH server selected.
2. The router reservation for `192.168.1.32` is tied to the laptop's MAC, so it stays the same.
3. From Mint: `ssh-copy-id boss@akmon.local`. If a host key warning appears: `ssh-keygen -R akmon.local`.
4. On the T430, recreate `~/homeserver/.env` containing `SAMBA_PASSWORD=...` (password from your password manager).
4a. Recreate `~/homeserver/pihole/.env` containing `PIHOLE_PASSWORD=...`, copy `ansible/files/pihole-compose.yml` to `~/homeserver/pihole/docker-compose.yml`, create `/srv/pihole/etc-pihole`, and run `docker compose up -d` there.
4b. Recreate `~/homeserver/freshrss/.env` containing `ADMIN_PASSWORD=...` and `ADMIN_API_PASSWORD=...` (letters and digits only, from your password manager), then on Mint run `ansible-playbook -i hosts.ini freshrss.yml -K`. FreshRSS starts empty: sign in and re-import your feeds from an OPML export, or restore `/srv/freshrss` from the backup (see section 10, the backup script change must be deployed first).
5. On Mint: `cd ~/t430-homeserver/ansible`, then run `site.yml`, `k3s.yml` and `portainer.yml` in that order.
5a. Backup computer: power on the G72. The backup repository is still on it. On the T430, put the saved backup password (password manager entry `Restic repository password - akmon backups (G72)`) into `/etc/restic/password`, root only. Never let Ansible create a new one for an existing repository: `sudo install -d -m 700 /etc/restic && sudo bash -c 'umask 077; read -rsp "Backup password: " p; echo; printf "%s" "$p" > /etc/restic/password'`
5b. On Mint, in `~/t430-homeserver/ansible`, with the G72 on: `ansible-playbook -i hosts.ini backup.yml -K --tags keys` (creates a new SSH key and saves its public half to `files/akmon-backup.pub`), then `ansible-playbook -i hosts.ini backup-target.yml -K` (lets the G72 accept that key), then `ansible-playbook -i hosts.ini backup.yml -K`. Commit the new `files/akmon-backup.pub`.
6. Copy `prometheus.yml` from the repo to the server, then restart Prometheus. From `~/t430-homeserver` on Mint: `scp ansible/files/prometheus.yml boss@akmon.local:/tmp/` then on the T430 `sudo cp /tmp/prometheus.yml /srv/prometheus/config/prometheus.yml && docker restart prometheus`.
7. On Mint, re-fetch the kubeconfig: `ssh boss@akmon.local "sudo cat /etc/rancher/k3s/k3s.yaml"`, save as `~/.kube/config`, change `127.0.0.1` to `192.168.1.32`, then `chmod 600 ~/.kube/config`.
8. Restore the service data from the backup (G72 on). Grafana, Jellyfin, Nginx Proxy Manager, Pi-hole and Portainer are restored from the backup. On the T430:
   - Restore the latest backup to a temporary folder: `sudo bash -c 'set -a; . /etc/restic/restic.env; restic restore latest --target /var/tmp/restore-rebuild'`
   - Stop the services: `docker stop grafana jellyfin portainer npm pihole`
   - Copy the data into place, keeping the owners: `sudo cp -a /var/tmp/restore-rebuild/srv/. /srv/`
   - Start the services: `docker start grafana jellyfin portainer npm pihole`
   - k3s has no real workloads, so `k3s.yml` rebuilds it. Its backed-up data is in the temporary folder if it is ever needed.
   - Delete the temporary folder, it contains secrets: `sudo rm -r -- /var/tmp/restore-rebuild`
   - Copy the media back by hand. Restore test results: `docs/restore-test-report.md`.

## 9. Alert rules (Grafana, Telegram)

| Rule | Condition | Pending |
|---|---|---|
| Host down | node target `up` below 1 | 2m |
| Disk usage | root filesystem above 85% | 5m |
| Memory usage | above 90% | 5m |
| CPU temperature | above 85 C | 5m |

For "Host down" the test method: `docker stop node-exporter`, wait about 4 minutes, then `docker start node-exporter`.
Similarly can be done for the other rules.

## 10. Known gaps and pending items

- **`prometheus.yml` is in the repo but not deployed by a playbook.** It is stored as `ansible/files/prometheus.yml`. A future task in `site.yml` should copy it to `/srv/prometheus/config/`. Until then, step 6 of section 8 is manual. Update the repo copy whenever the live file changes.
- **Container alerts** (container down) are not possible with node-exporter alone and would need cAdvisor.
- **Pihole is deployed by hand, with no playbook.** Add a task or playbook for it.
- **DNS depends on one machine.** If the T430 is off, devices pointed at Pi-hole lose name resolution. A second Pi-hole on another machine  would fix this.
- **Router DNS is locked.** Devices are pointed at Pi-hole individually.
- **FreshRSS data is not in the backup yet.** `ansible/files/restic-backup.sh` lists the `freshrss` container and `/srv/freshrss` (the `cache` folder is excluded), but `backup.yml` has not been run since that change. Until then only the compose file and `.env` are covered, through `~/homeserver`. After deploying: add `freshrss` to the stop and start commands in section 8 step 8, run a small restore test and record it in `docs/restore-test-report.md`.
- **The FreshRSS feed list exists only inside FreshRSS.** Keep an OPML export (Subscription management, Import / export) until the backup is deployed.
- **No alert if FreshRSS goes down.** An HTTP check would need a blackbox exporter, which is not installed.
- **No keyword filters are set up in FreshRSS yet.**
- **The FreshRSS API is plain HTTP and works only on the home network.** Remote access (Tailscale) is not set up.

Passwords and tokens (Samba, Grafana admin, Portainer, Telegram bot token, Restic backup password) are not stored in this document or in git. Keep them in a password manager.
