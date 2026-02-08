## What we run in production (VPS)
- **VPS / Server**
  - Has **Docker** + **Docker Compose**
  - Has **NGINX** installed and running (reverse proxy + TLS termination)
  - App files live in: **`/opt/borsibaar`**

## Domain, DNS, and HTTPS
- **Domain (DDNS):** `vanemarendajaks-007.ddns.net`
  - Dynamic DNS points the domain to the VPS public IP (DDNS updates if IP changes)
- **Ports**
  - VPS must allow inbound **80 (HTTP)** and **443 (HTTPS)**
- **TLS / HTTPS**
  - **Let’s Encrypt** certificates managed by **Certbot** on the VPS
  - Certificates are stored on the VPS (typically under `/etc/letsencrypt/`)
  - Renewal is handled automatically by Certbot (scheduled renewal)

## Main components (where they live)

### GitHub Actions (CI/CD pipeline)
- Repo path: **`.github/workflows/<workflow>.yml`**
- Responsibilities:
  - Build Docker images (backend + frontend)
  - Push images to **GitHub Container Registry (GHCR)**
  - Create a deployment package (nginx config + docker-compose + env file)
  - Copy package to VPS and restart the stack

### Container images (GHCR)
- Registry: **`ghcr.io`**
- Images:
  - `ghcr.io/vanemarendajaks-007/borsibaar-backend`
  - `ghcr.io/vanemarendajaks-007/borsibaar-frontend`
- Tags:
  - `:latest` (used for deployment)
  - `:<git sha>` (traceability / rollback)

### Docker Compose (production)
- Repo file: **`docker-compose.prod.yaml`**
- Server file: **`/opt/borsibaar/docker-compose.prod.yaml`**
- Pulls images from GHCR and runs containers

### NGINX config
- Repo folder: **`nginx/`**
- Server folder: **`/opt/borsibaar/nginx/`**
- NGINX on the VPS uses these configs to reverse proxy traffic to containers

### Environment file
- Generated in CI: **`.env.production`**
- Deployed on server as: **`/opt/borsibaar/.env`**
- Contains app configuration (DB creds, OAuth creds, JWT secret, URLs, CORS)

## Rough flow (high level)

### CI/CD flow (build → push → deploy)
1. Developer **pushes to `main`** (or starts workflow manually via `workflow_dispatch`)
2. **GitHub Actions: build-and-push**
   - Builds backend & frontend Docker images
   - Pushes images to GHCR (`:latest` and `:<sha>`)
3. **GitHub Actions: deploy**
   - Creates `.env.production`
   - Packages `nginx/`, `docker-compose.prod.yaml`, `.env.production` into a tarball
   - Copies tarball to the VPS (`/tmp/`)
   - SSH into VPS and deploys:
     - Extracts config into `/opt/borsibaar`
     - Copies `.env.production` → `.env`
     - Runs:
       - `docker compose -f docker-compose.prod.yaml down`
       - `docker compose -f docker-compose.prod.yaml pull`
       - `docker compose -f docker-compose.prod.yaml up -d`

### Runtime traffic flow (user → DNS → NGINX → containers)
1. User opens **`https://vanemarendajaks-007.ddns.net`**
2. DNS resolves domain → **VPS public IP**
3. Request arrives at VPS on **443**
4. **NGINX terminates TLS** (Let’s Encrypt certs via Certbot)
5. NGINX reverse-proxies to the correct Docker container (frontend/backend)

## Where to look when something breaks

### GitHub Actions
- GitHub → **Actions** → open the latest run → inspect logs

### VPS / Docker
- Container status:  
  `docker compose -f /opt/borsibaar/docker-compose.prod.yaml ps`
- Logs (tail):  
  `docker compose -f /opt/borsibaar/docker-compose.prod.yaml logs -f --tail=200`

### VPS / NGINX + HTTPS
- NGINX status:  
  `systemctl status nginx`
- NGINX logs:  
  `/var/log/nginx/`
- Certbot (renewal check):  
  `sudo certbot renew --dry-run`
