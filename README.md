# Foundry VTT Stack (N100)

[Foundry VTT](https://foundryvtt.com) virtual tabletop running on the N100
(`192.168.1.10`, Fedora) via Komodo — moved here for its stronger single-thread
CPU. Migrated from the NUC's `utilities_stack` in July 2026 (the last service in
that stack; utilities_stack is now retired).

| Service | Port | URL |
|---|---|---|
| Foundry VTT | 30000 | https://foundry.apps.hematic.net |

## Data

| Mount | Contents |
|---|---|
| `/mnt/containers/foundryvtt/config` → `/data` | Foundry data: worlds (LevelDB), systems, modules, config (shared NAS mount — no copy needed between hosts) |
| `/mnt/dnd` → `/dndFiles` | D&D asset files (NAS share) |

## Environment (`stack.env`)

| Variable | Description |
|---|---|
| `TZ` | Timezone |
| `FOUNDRY_USER` / `FOUNDRY_PASS` | foundryvtt.com account (used by the felddy image to fetch the release) |
| `FOUNDRY_UID` / `FOUNDRY_GID` | User/group the Foundry process runs as |

Same variable names as the old utilities_stack deployment — copy the values over
in Komodo.

## Traefik

`foundry.apps.hematic.net` → `http://192.168.1.10:30000` in
`traefik_stack/config/dynamic/combined-services.yml` (middlewares: `default-headers`).

## Migration runbook (NUC → N100)

> Never run both instances at once — `/data` is LevelDB on the shared NAS mount;
> two writers will corrupt worlds.

1. **Pre-checks on the NUC** (no downtime):
   ```bash
   docker inspect foundry --format '{{json .Mounts}}' | python3 -m json.tool
   # expect /data <- /mnt/containers/foundryvtt/config and /dndFiles <- /mnt/dnd
   findmnt /mnt/dnd    # note the NFS source
   ```
2. **Pre-checks on the N100**:
   ```bash
   ss -tlnp | grep 30000 || echo "30000 free"
   findmnt /mnt/dnd || echo "need to mount /mnt/dnd"
   # If missing (adjust source from pre-check 1; ro + soft is fine for assets):
   mkdir -p /mnt/dnd
   echo "<NFS_SOURCE> /mnt/dnd nfs defaults,_netdev,nofail 0 0" >> /etc/fstab
   mount /mnt/dnd
   ```
3. **Stop on the NUC + backup** (worlds are irreplaceable prep work):
   ```bash
   docker stop foundry
   tar czf /mnt/containers/foundry-backup-$(date +%Y%m%d).tgz -C /mnt/containers/foundryvtt/config .
   ```
4. **Deploy** this stack via Komodo on the N100 (env vars above), then verify:
   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' http://192.168.1.10:30000   # expect 200/302
   ```
   First start may take a minute — the felddy image re-downloads the Foundry
   release if the cached install isn't preserved in `/data`.
5. **Flip Traefik** (staged uncommitted in `traefik_stack`):
   `foundry` service `http://foundry:30000` → `http://192.168.1.10:30000`.
   Commit, push, redeploy traefik.
6. **Verify**: https://foundry.apps.hematic.net loads, log in, launch a world,
   connect as a player from a second browser (exercises websockets through Traefik).
7. **Decommission**: utilities_stack is now empty — delete the NUC deployment in
   Komodo and archive the repo. Remove the NUC's `/mnt/dnd` fstab entry if nothing
   else uses it. Keep the backup tarball.

## Notes

- The N100's NFS mounts are split soft/hard deliberately (media = soft, writable
  `/mnt/containers` = hard) — see the jellyfin migration notes. Foundry's `/data`
  rides the existing hard mount, which is what LevelDB needs.
- Websockets are proxied by Traefik with no extra config (same as on the NUC).
