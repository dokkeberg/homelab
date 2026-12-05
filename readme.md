# Homelab

This repository defines a Kubernetes homelab running on Talos Linux VMs in Proxmox. OpenTofu bootstraps the cluster and its foundational services; Argo CD continuously reconciles the remaining application manifests from Git.

The legacy k3s and Ansible configuration remains under `infrastructure/ansible/` during the migration. New infrastructure work belongs in the Talos and Argo CD configuration.

## Layout

| Path | Purpose |
| --- | --- |
| `infrastructure/talos/` | OpenTofu for Proxmox VMs, Talos bootstrap, Cilium, bootstrap secrets, and Argo CD |
| `infrastructure/talos/README.md` | Talos OpenTofu and optional VPN gateway operations |
| `infrastructure/applications/app-of-apps/` | Infrastructure Argo CD app-of-apps |
| `infrastructure/applications/` | Helm charts and manifests for infrastructure services |
| `servarr/` | Argo CD application configuration for the Servarr/yarr stack |

## Bootstrap

OpenTofu creates the Talos control plane and worker, then installs Cilium, its LoadBalancer IP pool and L2 policy, and Argo CD. The `infrastructure` Argo CD application subsequently reconciles the infrastructure app-of-apps.

Set the required OpenTofu environment variables in your terminal before running commands:

```powershell
Set-Location infrastructure\talos
tofu init
tofu apply -target=local_file.kubeconfig
tofu apply '-target=helm_release.argocd'
tofu apply
```

The first targeted apply creates the Talos VMs, bootstraps the cluster, and writes the generated kubeconfig. The second installs Cilium and Argo CD, including Argo CD's `Application` CRD. The full apply then creates the infrastructure app-of-apps. Kubernetes, Helm, and kubectl providers require the generated kubeconfig before they can manage cluster resources.

The generated `kubeconfig`, OpenTofu state, `.env` files, and credentials are intentionally ignored by Git.

## Networking and DNS

Cilium provides kube-proxy replacement, cluster-pool IPAM, LoadBalancer IPAM, and L2 announcements. Pod addresses use `10.244.0.0/16` to avoid overlapping the node networks.

Envoy Gateway exposes HTTPS through a Cilium LoadBalancer Service. Configure the UniFi wildcard DNS record for `*.talos.home` to the Gateway LoadBalancer address, not to a Talos worker IP. The Cilium pool reserves `192.168.1.224/32` for the Gateway; reserve that address outside the UniFi DHCP pool.

Gateway API CRDs are managed by the `gateway-api-crds` Argo CD application. Envoy Gateway manages only its own CRDs and controller resources.

## Teardown

Destroy the cluster from the same terminal that has the required OpenTofu environment variables:

```powershell
Set-Location infrastructure\talos
tofu destroy
```

The dependency graph removes Argo CD applications and their managed workloads before namespaces and Cilium. Do not remove Cilium directly while application controllers or namespace finalizers remain.

## Access

Until Gateway routing is available, access Argo CD through a port forward and `argocd login`. Once Envoy Gateway is healthy, use `https://argocd.talos.home`.

After this RBAC policy is synced, all authenticated Keycloak users receive Argo CD admin access; the `readonly` group mapping is defined separately in Argo CD's RBAC policy.

## Servarr bootstrap checklist (per app)

Most Servarr apps require first-run configuration in the app UI after deployment.

### SABnzbd

1. Start with a port-forward so you can open SAB before hostname whitelist is configured:
   ```powershell
   kubectl -n sabnzbd port-forward svc/sabnzbd 8080:8080
   ```
2. Open `http://localhost:8080`.
3. Set **Config > Special > `host_whitelist`** to include:
   - `sabnzbd.talos.home`
   - `sabnzbd.sabnzbd`
   - `sabnzbd.sabnzbd.svc.cluster.local`
4. Register Usenet provider credentials (for example NewsDemon): server, port, username, password, SSL.
5. Set download folders:
   - **Completed Download Folder**: `/downloads`
   - **Temporary Download Folder**: `/downloads-incomplete`
6. After bootstrap, use `https://sabnzbd.talos.home`.

### Prowlarr

1. Add indexers and API keys (for example **NZBFinder** with URL `https://nzbfinder.ws` and your NZBFinder API key).
2. Register **Sonarr** app in Prowlarr with:
   - Prowlarr URL: `http://prowlarr.prowlarr.svc.cluster.local:9696`
   - Sonarr URL: `http://sonarr.sonarr.svc.cluster.local:8989`
   - Sonarr API key
3. Register **Radarr** app in Prowlarr with:
   - Prowlarr URL: `http://prowlarr.prowlarr.svc.cluster.local:9696`
   - Radarr URL: `http://radarr.radarr.svc.cluster.local:7878`
   - Radarr API key
4. Keep UI access via `https://prowlarr.talos.home`.

### Sonarr

1. In **Media Management**, set root folder to `/tv`.
2. Add SABnzbd as Download Client.
3. Set Host to `sabnzbd.sabnzbd.svc.cluster.local`.
4. Set Port to `8080`.
5. Disable SSL for this SAB Download Client entry.
6. Set SAB API key.

### Radarr

1. In **Media Management**, set root folder to `/movies`.
2. Add SABnzbd as Download Client.
3. Set Host to `sabnzbd.sabnzbd.svc.cluster.local`.
4. Set Port to `8080`.
5. Disable SSL for this SAB Download Client entry.
6. Set SAB API key.

### Seerr

1. Complete initial Seerr onboarding in `https://seerr.talos.home`.
2. In Seerr settings, add **Sonarr** integration with:
   - URL/Host: `sonarr.sonarr.svc.cluster.local`
   - Sonarr API key
3. In Seerr settings, add **Radarr** integration with:
   - URL/Host: `radarr.radarr.svc.cluster.local`
   - Radarr API key
4. Configure Seerr defaults to use Sonarr for TV requests and Radarr for movie requests.

### DLNA (LAN discovery)

DLNA discovery uses SSDP (UDP/1900 multicast), which requires the DLNA pod to run with hostNetwork enabled or an alternative multicast bridge. The chart in `servarr/applications/dlna` exposes an opt-in `dlna.hostNetwork` value. To enable LAN discovery:

1. Set `dlna.hostNetwork: true` in `servarr/applications/dlna/values.yaml` (or set the value via Helm/Argo CD application parameters).
2. Deploy/sync the `dlna` application. When `hostNetwork` is enabled, SSDP packets will be visible on the node's LAN and DLNA clients on the same network will discover the server automatically.

Notes and caveats:
- hostNetwork exposes UDP/TCP ports on the node network interface; ensure you understand the local network exposure and security implications.
- If you cannot use hostNetwork, consider a network-level multicast bridge or using the host's DLNA service instead.

### Music (slskd, Lidarr, Soularr and Navidrome)

Lidarr does not natively use slskd as a download client, so Soularr bridges Lidarr's wanted albums to slskd and reports completed downloads back to Lidarr. Music is stored on the NAS at `/mnt/hdd1/multimedia/music`; Lidarr writes there, while Navidrome reads it.

1. The `slskd-volumes` app syncs automatically. Create the Soulseek credentials and a private API key before manually syncing `slskd`:
   ```sh
   kubectl -n slskd create secret generic slskd-credentials --from-literal=SLSKD_SLSK_USERNAME='<soulseek-username>' --from-literal=SLSKD_SLSK_PASSWORD='<soulseek-password>' --from-literal=SLSKD_WEB__AUTHENTICATION__API_KEYS__SOULARR='<random-api-key>'
   ```
2. Manually sync `slskd` in Argo CD. The web UI is at `https://slskd.talos.home`.
3. slskd listens on TCP/30500 via a NodePort. For active Soulseek peer connectivity, configure the router to forward TCP/30500 to a Kubernetes node on port 30500.
4. Configure Lidarr's root folder as `/music`; its downloads folder and slskd's downloads folder are both `/downloads`.
5. Get the Lidarr API key:
   ```sh
   kubectl -n lidarr exec statefulset/lidarr -- sh -c "sed -n '/<ApiKey>/{s:.*<ApiKey>\\(.*\\)<\\/ApiKey>.*:\\1:;p;q}' /config/config.xml"
   ```
6. Copy the [Soularr example config](https://raw.githubusercontent.com/mrusse/soularr/main/config.ini) to a private local `config.ini`. Set its `[Lidarr]` values to the Lidarr API key, `http://lidarr.lidarr.svc.cluster.local:8686`, and `/downloads`. Set its `[Slskd]` values to the API key used above, `http://slskd.slskd.svc.cluster.local:5030`, and `/downloads`.
7. Create the config Secret, then manually sync `soularr`:
   ```sh
   kubectl -n soularr create secret generic soularr-config --from-file=config.ini=./config.ini
   ```
   Keep this file and both Secrets out of Git. Soularr runs without its optional web UI.
8. The TrueNAS NFS export must allow the Kubernetes node addresses to mount `/mnt/hdd1/multimedia/music`. Lidarr needs read/write access; Navidrome and Jellyfin only need read access. Verify the export's allowed hosts/networks when Kubernetes reports `access denied by server while mounting`.
9. Navidrome runs as UID/GID `1000:1000`; its `ssd1/csi/navidrome` dataset must allow that UID/GID to write. Set the dataset ACL/owner in TrueNAS accordingly. Navidrome's `ND_UID`/`ND_GID` settings are not used to select its process identity. Its database uses SQLite's rollback journal (`ND_DBPATH` sets `_journal_mode=DELETE`) rather than WAL because the database is stored on NFS. Let Navidrome stop cleanly when applying this change so SQLite can checkpoint the existing WAL before switching modes; do not delete `navidrome.db-wal` or `navidrome.db-shm` manually.
10. Use `https://navidrome.talos.home` to access the music library.

### Recyclarr (manual sync app)

1. `recyclarr` is intentionally configured as an Argo CD app with **manual sync**.
2. Get Sonarr API key: `kubectl -n sonarr exec statefulset/sonarr -- sh -c "sed -n '/<ApiKey>/{s:.*<ApiKey>\\(.*\\)<\\/ApiKey>.*:\\1:;p;q}' /config/config.xml"`
3. Get Radarr API key: `kubectl -n radarr exec statefulset/radarr -- sh -c "sed -n '/<ApiKey>/{s:.*<ApiKey>\\(.*\\)<\\/ApiKey>.*:\\1:;p;q}' /config/config.xml"`
4. Delete old secret: `kubectl delete secret recyclarr-keys --namespace=recyclarr --ignore-not-found=true`
5. Create new secret: `kubectl create secret generic recyclarr-keys --namespace=recyclarr --from-literal=SONARR_API_KEY='<sonarr-api-key>' --from-literal=RADARR_API_KEY='<radarr-api-key>'`
6. In Argo CD, sync `recyclarr` manually after the secret exists.
7. Recyclarr then syncs TRaSH-based quality/custom formats on schedule:
   - Sonarr profile: `WEB-2160p`
   - Radarr profile: `Remux + WEB 2160p` (with Atmos/DTS:X priorities)

### Plex

1. Generate a temporary claim token from `https://www.plex.tv/claim`.
2. In Argo CD GUI, open **Applications > plex > Parameters**, add `plex.claim=<claim-token>`, and sync the app.
3. Complete Plex claim in the web UI, then remove `plex.claim` again and sync once more.
4. Add libraries from `/data/movies` and `/data/tv`.

### Jellyfin

Jellyfin is deployed alongside Plex for evaluation and reads the same movies and TV folders plus `/data/music`, all read-only. Its web UI is available at `https://jellyfin.talos.home`. Jellyfin uses UID/GID `1000:3002`; its config dataset must be writable and traversable by that user/group.

### qBittorrent

1. Complete first login and set permanent WebUI credentials.
2. Verify category/save paths for `/downloads`, `/downloads-incomplete`, and `/seed`.
3. Use `https://qbittorrent.talos.home`.

### Homepage API keys (manual Secret)

Homepage now reads widget credentials from a Kubernetes Secret named `homepage-api-keys` in namespace `homepage`.
Optional infrastructure widgets are configured in `servarr/applications/homepage/values.yaml`:

- `homepage.services.proxmox.enabled`
- `homepage.services.truenas.enabled`

Set either to `false` if you do not want that widget rendered.

Get Argo CD token (for `HOMEPAGE_VAR_ARGOCD_TOKEN`):

1. Log in as admin (or another account with permission to mint tokens):
   ```powershell
   $ARGOCD_ADMIN_PASSWORD = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | %{ [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($_)) }
   argocd login argocd.talos.home --username admin --password $ARGOCD_ADMIN_PASSWORD --grpc-web
   ```
2. Generate token for the preconfigured `readonly` account (this account has `apiKey` capability in this repo):
   ```powershell
   argocd account generate-token --account readonly --grpc-web
   ```

Get Plex token (for `HOMEPAGE_VAR_PLEX_TOKEN`):

1. Read token from Plex preferences inside the pod:
   ```powershell
   kubectl -n plex exec statefulset/plex-media-server -- sh -c "sed -n 's/.*PlexOnlineToken=\"\\([^\"]*\\)\".*/\\1/p' '/config/Library/Application Support/Plex Media Server/Preferences.xml' | head -n1"
   ```
2. If the command above does not work, get token from Plex Web UI:
   - Open Plex in browser, press `F12`, go to **Network**, and refresh.
   - Open a request to `plex.tv` or `:/status/sessions`.
   - Copy `X-Plex-Token` from query params or request headers.
3. Optional token reference from Homepage docs: https://www.plexopedia.com/plex-media-server/general/plex-token/

Get Proxmox API token (for `HOMEPAGE_VAR_PROXMOX_TOKEN_ID` and `HOMEPAGE_VAR_PROXMOX_TOKEN_SECRET`):

1. In Proxmox UI, create an API token for a user with read-only role (`PVEAuditor`) and token permission on `/`.
2. Use token ID format `user@pam!tokenid` as `HOMEPAGE_VAR_PROXMOX_TOKEN_ID`.
3. Use token secret as `HOMEPAGE_VAR_PROXMOX_TOKEN_SECRET`.
4. Reference: https://gethomepage.dev/configs/proxmox/#create-token

Get TrueNAS Scale API key (for `HOMEPAGE_VAR_TRUENAS_API_KEY`):

1. In TrueNAS Scale UI, open profile/top bar and manage API keys.
2. Create a new API key and copy the generated value.
3. Use that value as `HOMEPAGE_VAR_TRUENAS_API_KEY`.
4. Reference: https://www.truenas.com/docs/scale/scaletutorials/toptoolbar/managingapikeys/

1. Create or update the Secret manually:
   ```powershell
   kubectl -n homepage create secret generic homepage-api-keys `
     --from-literal=HOMEPAGE_VAR_RADARR_API_KEY='<radarr-api-key>' `
     --from-literal=HOMEPAGE_VAR_SONARR_API_KEY='<sonarr-api-key>' `
     --from-literal=HOMEPAGE_VAR_SABNZBD_API_KEY='<sabnzbd-api-key>' `
     --from-literal=HOMEPAGE_VAR_PROWLARR_API_KEY='<prowlarr-api-key>' `
     --from-literal=HOMEPAGE_VAR_SEERR_API_KEY='<seerr-api-key>' `
     --from-literal=HOMEPAGE_VAR_PLEX_TOKEN='<plex-token>' `
     --from-literal=HOMEPAGE_VAR_PROXMOX_TOKEN_ID='<user@pam!tokenid>' `
     --from-literal=HOMEPAGE_VAR_PROXMOX_TOKEN_SECRET='<proxmox-token-secret>' `
     --from-literal=HOMEPAGE_VAR_TRUENAS_API_KEY='<truenas-scale-api-key>' `
     --from-literal=HOMEPAGE_VAR_QBITTORRENT_PASSWORD='<qbittorrent-webui-password>' `
     --from-literal=HOMEPAGE_VAR_ARGOCD_TOKEN='<argocd-token>' `
     --dry-run=client -o yaml | kubectl apply -f -
   ```
   qBittorrent widget uses username `admin` (hardcoded in values) and reads only `HOMEPAGE_VAR_QBITTORRENT_PASSWORD` from this Secret.
2. Sync/restart the `homepage` app after updating Secret values.
3. `kubectl create secret generic` reference: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_secret_generic/
