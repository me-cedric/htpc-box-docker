# Troubleshooting notes

Incident write-ups with evidence, fix, host commands and verification.
Placeholders only: never commit real credentials.

Host: Debian 12 VM `htpc` on TrueNAS. NAS share `//192.168.1.52/smb` mounted at `/mnt/nas-share`.

## 1. Chromium killed by the kernel (memory cgroup OOM)

### Evidence

```bash
sudo journalctl -b -1 -k | grep -i -E "oom|out of memory"
```

- 9 kills on Dec 5, between 17:36 and 21:50.
- Every kill: `oom-kill:constraint=CONSTRAINT_MEMCG`, task `chromium`, inside one Docker scope.
- Chromium RSS at kill time: about 140 to 170 MB. The container limit was small, and page cache plus shared memory count toward it.
- Triggers included `runc:[INIT]`: a browser was spawned again and again inside a size-limited container.
- The container did not survive the restart, so the ID could not be matched. The suspect is **inferred, not confirmed**.

### Suspect

`flaresolverr` (headless Chromium proxy). Limit was `mem_limit: 512m`. It is called on demand by prowlarr, sonarr, radarr and bazarr during searches.
`homeassistant` was also near its cap (about 800 MiB of 1 GiB).

### Fix (`docker-compose.yml`)

| Service | Change | Why |
|---|---|---|
| `flaresolverr` | `mem_limit: 1536m`, `shm_size: 512m` | Chromium needs more than the Docker default `/dev/shm` of 64 MB |
| `homeassistant` | `mem_limit: 1g` to `1536m` | Headroom against the same kind of kill |

No other service runs Chromium.

### Host fix (run by hand): persistent journal

Kernel logs now survive reboots.

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

### Verify

```bash
docker stats --no-stream --format '{{.Name}}  {{.MemUsage}}'
sudo journalctl -k | grep -i "oom-kill"
```

No new `oom-kill` lines after a day of normal use means it is fixed.

## 2. NAS share not mounted when containers start (Plex "transcode error")

### Symptom

After a reboot, Plex gave a "transcode error" because `/mnt/nas-share` was empty or dead. Recovery was: stop Docker, reboot, confirm the mount, `docker compose up -d`. `sudo mount -a` later did not fix running containers.
VM log also showed: `CIFS: VFS: \\192.168.1.52 has not responded in 180 seconds. Reconnecting...`

### Root causes

1. The fstab line had `noauto`: systemd skipped the mount at boot.
2. Docker started before the network mount was ready, so containers bound the empty directory.
3. A container started on the empty directory does not see a later host mount. It must be restarted, or the bind must use `rslave` propagation.

### Fix: host (run by hand, nothing here is automated)

fstab before:

```text
//192.168.1.52/smb /mnt/nas-share cifs username=,password=,uid=1000,gid=1000,rw,iocharset=utf8,file_mode=0777,dir_mode=0777,_netdev,noauto,vers=3.1.1,cache=strict,actimeo=86400,x-systemd.automount 0 0
```

fstab after:

```text
//192.168.1.52/smb /mnt/nas-share cifs credentials=/root/.smbcreds,uid=1000,gid=1000,rw,iocharset=utf8,file_mode=0777,dir_mode=0777,vers=3.1.1,cache=strict,actimeo=86400,_netdev,nofail,x-systemd.automount,x-systemd.requires=network-online.target,x-systemd.mount-timeout=30,x-systemd.idle-timeout=0 0 0
```

Changes: removed `noauto`. Added `nofail`, `x-systemd.requires=network-online.target`, `x-systemd.mount-timeout=30`, `x-systemd.idle-timeout=0`. Credentials moved to a file.
Optional hardening: use `dir_mode=0775,file_mode=0664` instead of `0777`.

Credentials file (placeholders):

```bash
sudo nano /root/.smbcreds
# username=YOURUSER
# password=YOURPASS
sudo chmod 600 /root/.smbcreds
```

Make Docker wait for the mount:

```bash
sudo systemctl edit docker
```

```ini
[Unit]
RequiresMountsFor=/mnt/nas-share
After=network-online.target
Wants=network-online.target
```

```bash
sudo systemctl daemon-reload
sudo reboot
```

Exact unit name, if needed: `systemd-escape -p --suffix=mount /mnt/nas-share`

Create the guard marker once, after a good mount:

```bash
touch /mnt/nas-share/.mounted
```

### Fix: `docker-compose.yml`

- Every bind mount under `${ROOT}` uses the long syntax with `bind.propagation: rslave`. Services: radarr, sonarr, bazarr, decluttarr, qbittorrent, cross-seed, plex-server, tdarr, kavita, nextcloud. A host remount now reaches the container.
- `plex-server` also bind-mounts `${ROOT}/.mounted` to `/media/.mounted` with `create_host_path: false`. If the share is missing, the container does not start. Its healthcheck runs `test -f /media/.mounted`.
- No `depends_on` for host mounts: Compose cannot see them. The systemd drop-in handles the ordering.

### Verify

```bash
findmnt /mnt/nas-share
ls /mnt/nas-share
docker ps
docker logs plex-server --tail 50
```

After a full VM reboot, the share must be mounted before any container shows `Up`.

### Known remaining risk

If TrueNAS boots after the VM, the share is not ready yet. `nofail` prevents a boot hang and automount retries on first access, but containers may start on an empty folder (Plex is protected by the marker; the others are not).
Recovery:

```bash
sudo systemctl restart mnt-nas\\x2dshare.mount
docker compose restart
```

Fallback: switch the share from SMB to NFS, which reconnects more cleanly on Linux.

## Not a bug

- Plex log line `Critical: libusb_init failed` is harmless.
- GPU render device permissions (`/dev/dri/renderD128`, `/dev/dri/card1`) were good.
