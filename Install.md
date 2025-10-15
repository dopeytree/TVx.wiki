## 💾 Install

<details>
<summary><strong>🐳 Docker</strong></summary>

<br>

## ⚠️ Required: Configure Your IPTV Sources

**Before running TVx, you MUST set your M3U playlist and XMLTV EPG URLs using environment variables:**

- `VITE_M3U_URL` - Your IPTV M3U playlist URL
- `VITE_XMLTV_URL` - Your XMLTV EPG guide URL

**Example:**
```bash
docker run -d \
  --name tvx \
  -p 8777:80 \
  --restart unless-stopped \
  -e VITE_M3U_URL="http://your-tunarr-ip-address:8000/api/channels.m3u" \
  -e VITE_XMLTV_URL="http://your-tunarr-ip-address:8000/api/xmltv.xml" \
  ghcr.io/dopeytree/tvx:latest
```

**If you change URLs later, clear your browser cache** (Ctrl+Shift+R) to see the updates.

### Run with Docker

```bash
docker run -d \
  --name tvx \
  -p 8777:80 \
  --restart unless-stopped \
  -e VITE_M3U_URL="http://your-tunarr-ip-address:8000/api/channels.m3u" \
  -e VITE_XMLTV_URL="http://your-tunarr-ip-address:8000/api/xmltv.xml" \
  ghcr.io/dopeytree/tvx:latest
```

Then open <http://localhost:8777>

### Run with Docker Compose

```yaml
services:
  tvx:
    image: ghcr.io/dopeytree/tvx:latest
    ports:
      - "8777:80"
    restart: unless-stopped
    environment:
      - TZ=UTC
      - VITE_M3U_URL=http://your-tunarr-ip-address:8000/api/channels.m3u
      - VITE_XMLTV_URL=http://your-tunarr-ip-address:8000/api/xmltv.xml
    volumes:
      - ./config:/config
```

Save as `docker-compose.yml` and run:
```bash
docker-compose up -d
```

### Build locally

```bash
# Build the image
docker build -t tvx .

# Run it
docker run -d \
  -p 8777:80 \
  --name tvx \
  -e VITE_M3U_URL="http://your-tunarr-ip-address:8000/api/channels.m3u" \
  -e VITE_XMLTV_URL="http://your-tunarr-ip-address:8000/api/xmltv.xml" \
  tvx
```

**Tiny Alpine-based image** — Production-ready with nginx, gzip compression, and health checks built in.

</details>

<details>
<summary><strong>🖥️ Unraid</strong></summary>

<br>

### ⚠️ Required: Set IPTV Source URLs

**Before installing, you MUST add environment variables for your M3U playlist and XMLTV EPG URLs:**

| Variable | Value |
|----------|-------|
| `VITE_M3U_URL` | `http://your-tunarr-ip-address:8000/api/channels.m3u` |
| `VITE_XMLTV_URL` | `http://your-tunarr-ip-address:8000/api/xmltv.xml` |

**If you change URLs later, clear your browser cache** (Ctrl+Shift+R) to see the updates.

1. Open **Docker** tab in Unraid
2. Click **Add Container**
3. Fill in the following:

| Field | Value |
|-------|-------|
| **Name** | `tvx` |
| **Repository** | `ghcr.io/dopeytree/tvx:latest` |
| **Registry URL** | `https://github.com/dopeytree/TVx/pkgs/container/tvx` |
| **Icon URL** | `https://raw.githubusercontent.com/dopeytree/TVx/main/public/logo.png` |
| **WebUI** | `http://[IP]:[PORT:8777]` |
| **Port** | Container: `80`, Host: `8777` (or your preferred port) |
| **Network Type** | `Bridge` |

4. **Add the following environment variables:**
   - `VITE_M3U_URL` = `http://your-tunarr-ip-address:8000/api/channels.m3u`
   - `VITE_XMLTV_URL` = `http://your-tunarr-ip-address:8000/api/xmltv.xml`
   - `TZ` = `America/New_York` (or your timezone)

5. Click **Apply**
6. Access at: `http://YOUR-UNRAID-IP:8777`

**Persistent Configuration** — Mount a volume to `/config` and place a `settings.json` file there for persistent settings across container restarts.

**Note**: An official Unraid Community Apps template is coming soon for one-click installation!

</details>