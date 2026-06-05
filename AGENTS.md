# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

DNA-Scanner is a Vue 2 + Flask web app for comparing DNA synthesis feasibility, price, and turnaround across vendors (Twist, IDT, GeneArt). The standard dev workflow is **Docker Compose** via `./deploy.sh` (see root `README.md`).

### Services (dev)

| Service | Container | Port | Required |
|---------|-----------|------|----------|
| Frontend (nginx + Vue build) | `dnafrontend` | 80 | Yes |
| Backend (Flask API) | `dnabackend` | 8080 (direct), `/api/*` via nginx | Yes |
| MariaDB | `review` | 3306 (internal) | Started by compose; app code does not use it today |

### Docker prerequisites

Docker is not in the base VM image. On first setup, install Docker CE and start `dockerd` (see cloud-agent setup notes). Ensure the socket is usable (`sudo chmod 666 /var/run/docker.sock` if needed).

Create the MariaDB data directory before first deploy:

```bash
sudo mkdir -p /srv/dnascanner/db
```

Start the stack:

```bash
chmod +x deploy.sh
./deploy.sh
```

Force rebuild: `./rebuild.sh`

### BOOST mock (required for DNA upload/search in dev)

The backend calls the JGI BOOST API on every upload session (`getBoostClient()` → `login()`), even for pure DNA files. Default `Backend/config.yml` placeholders (`YOUR_USERNAME` / `YOUR_PASSWORD`) cause upload to fail with `"File format not supported"`.

For local dev without real BOOST credentials:

1. Start a minimal mock on port 9999 (host):

```bash
python3 - <<'PY'
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
class H(BaseHTTPRequestHandler):
    def log_message(self, *a): pass
    def _j(self, c, p):
        b = json.dumps(p).encode()
        self.send_response(c); self.send_header("Content-Type","application/json"); self.end_headers(); self.wfile.write(b)
    def do_POST(self):
        self._j(200, {"boost-jwt": "dev-mock-jwt-token"}) if self.path.endswith("/rest/auth/login") else self._j(404, {})
    def do_GET(self):
        self._j(200, {"predefined-hosts": []}) if self.path.endswith("/rest/files/predefined_hosts") else self._j(404, {})
HTTPServer(("0.0.0.0", 9999), H).serve_forever()
PY
```

Run this in a **tmux** session so it stays up.

2. Point the **running** `dnabackend` container at the host gateway (find gateway with `docker network inspect workspace_backnet -f '{{range .IPAM.Config}}{{.Gateway}}{{end}}'`), then restart:

```bash
GW=$(docker network inspect workspace_backnet -f '{{range .IPAM.Config}}{{.Gateway}}{{end}}')
docker exec dnabackend sed -i "s|https://boost.jgi.doe.gov|http://${GW}:9999|g" /src/backend/config.yml
docker restart dnabackend
```

This container-only config change is lost on image rebuild; repeat after `./rebuild.sh` or re-run `deploy.sh` with a fresh backend image.

### Lint

```bash
cd Frontend && npm install && npm run lint
```

### Tests

Host Python 3.12 **cannot** install `pysbol` (backend targets Python 3.6 in Docker). Run tests inside the backend image:

```bash
docker run --rm \
  -v "$PWD/tests:/tests" -v "$PWD/Backend:/src/backend" \
  -w /tests -e PYTHONPATH=/src/backend \
  dnabackend:latest bash -c \
  "pip install coverage -q && coverage run -m unittest discover -p '*test.py' && coverage report --include='*Backend*' -m"
```

Expect some failures without real vendor/BOOST credentials and due to test/code drift (e.g. `VendorOffers.messages`). Core mock-vendor tests (`entitiestest`, parts of `compositepingertest`) pass.

### Verify the stack

```bash
curl http://localhost/api/ping          # pong
curl http://localhost/api/vendors       # JSON vendor list
```

E2E smoke (after BOOST mock + backend restart): upload `Example_Sequence_Files/easy_johannes.fasta`, POST `/api/results`, confirm mock vendor prices.

### Frontend hot-reload (optional)

Docker serves the production Vue build. For UI dev with HMR: `cd Frontend && npm run serve` (proxies API to backend on :8080 if configured in `vue.config.js`).
