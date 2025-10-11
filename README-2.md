# Part 2 — AWS EC2 + Docker (Static Site)

**Live URL:** http://34.205.208.149  
**Docker Hub:** https://hub.docker.com/r/sahil0708/static-site (current tag: `v2`)  
**Repo:** (add your Part 2 repo URL here)

This repository contains the production build of the Part 1 website and an Nginx-based Docker image deployed on an Ubuntu EC2 instance.

---

## Architecture

- **Nginx on Alpine** serves static files from `/usr/share/nginx/html`.
- Docker image is built **multi-architecture** (`linux/amd64` + `linux/arm64`) so it runs on both laptops and EC2 x86.
- Container runs with `--restart unless-stopped` so it comes back after a reboot.
- Public access is via an **Elastic IP**: **34.205.208.149** (static address).

```
part2/
├─ site/                      # index.html + assets (built from Part 1)
└─ DockerContainer/
   ├─ Dockerfile
   └─ nginx.conf              # SPA routing fallback (try_files ... /index.html)
```

---

## Local Usage

### A) Run the Vite dev server (from Part 1 repo)
```bash
npm ci || npm install
npm run dev
# open the printed http://localhost:5173
```

### B) Serve this repo’s production files (no backend)
```bash
# site/ already contains the built assets
npx serve -s site -l 8080     # or: npx http-server site -p 8080 --spa
# http://localhost:8080
```

### C) Run via Docker (matches EC2)
```bash
docker build -f DockerContainer/Dockerfile -t static-site:local .
docker run -d --name static-site -p 8080:80 static-site:local
# http://localhost:8080
```

---

## Build & Push the Multi‑Arch Image

Replace `sahil0708` if your Docker Hub username is different.

```bash
docker login
docker buildx create --use 2>/dev/null || true

# Build and push both amd64 (EC2) and arm64 (Apple Silicon) variants
docker buildx build   -f DockerContainer/Dockerfile   -t sahil0708/static-site:v2   --platform linux/amd64,linux/arm64   --push .
```

To publish a new version later, bump the tag (e.g., `v3`) and repeat.

---

## Deploy on AWS EC2 (Ubuntu 22.04, t2.micro, x86)

**Security Group (Inbound):**
- HTTP TCP 80: `0.0.0.0/0`, `::/0`
- SSH TCP 22: your IP (or lab default)

**First‑time install (if user‑data didn’t do it):**
```bash
sudo apt-get update -y
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt-get update -y
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
sudo systemctl enable --now docker
```

**Run the container (current live tag `v2`):**
```bash
sudo docker pull sahil0708/static-site:v2
sudo docker run -d --restart unless-stopped -p 80:80 --name static-site sahil0708/static-site:v2
```

**Verify on the instance:**
```bash
docker ps
curl -I http://localhost    # expect HTTP/1.1 200 OK
```

**Public access:** open `http://34.205.208.149`

**Update to a new image later:**
```bash
sudo docker pull sahil0708/static-site:v3
sudo docker rm -f static-site
sudo docker run -d --restart unless-stopped -p 80:80 --name static-site sahil0708/static-site:v3
```

---

## Special Issues (as required in the brief)

### 1) What happens when the instance **Stops/Starts**?
- The **public IP changes** unless you use an **Elastic IP**.  
- Running processes stop; on Start, Docker restarts the container thanks to `--restart unless-stopped`.

**Mitigation:** Create an **AMI** to snapshot the instance.
- EC2 → your instance → **Actions → Image and templates → Create image (AMI)**.
- You can later launch a new instance from this AMI with Docker preinstalled.

### 2) What happens on **Reboot**?
- Reboot typically keeps the IP within the same run, but **Stop/Start** assigns a new public IP.
- **Solution:** attach an **Elastic IP** (we use **34.205.208.149**) so your URL stays the same.

> In AWS Academy / Learner Lab, Elastic IPs may be limited. If allowed, associate it to keep a static address.

---

## Screenshot / Evidence Checklist (for Wiki & grading)

- EC2 instance details page (shows AMI, instance type, public IP / Elastic IP).
- Security Group inbound rules (HTTP 80 + SSH 22).
- Docker Hub repository showing `static-site` tag **v2** as **multi‑arch**.
- Shell on EC2: `docker ps` and `curl -I http://localhost` (200 OK).
- Browser: `http://34.205.208.149` (home + any JS/Bootstrap interactions).
- AMI creation flow + AMIs list.
- Elastic IP allocation & association (and before/after Stop/Start to show IP change).

---

## Troubleshooting

- **404 on routes like `/signin` (SPA):** ensure `DockerContainer/nginx.conf` contains:
  ```nginx
  events {}
  http {
    server {
      listen 80;
      root /usr/share/nginx/html;
      index index.html;
      location / {
        try_files $uri $uri/ /index.html;
      }
    }
  }
  ```
  And the Dockerfile copies it to `/etc/nginx/nginx.conf`.

- **EC2 reachable locally but not publicly:** check Security Group ingress for TCP 80 and confirm the instance has a public or Elastic IP.

- **“no matching manifest for linux/amd64” when pulling:** rebuild and push a **multi‑arch** image with `--platform linux/amd64,linux/arm64`.

---

## License
Add your preferred license here (MIT, Apache‑2.0, etc.).
