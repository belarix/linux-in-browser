# Run a Linux Distribution in the Browser using Docker

This document explains **multiple ways to run a Linux distribution directly in a web browser using Docker**, ranging from quick demos to secure, production‑ready setups.

---

## 1. Overview

Running Linux in a browser is useful for:
- Remote development environments
- Sandboxed demos or labs
- Training platforms
- Internal tooling
- Secure, clientless access (no SSH/VNC client required)

**Core idea:**
```
Browser → Web Interface → Docker Container → Linux OS
```

---

## 2. Method Comparison (Quick Decision Table)

| Requirement | Recommended Solution |
|------------|----------------------|
| Quick demo | noVNC Ubuntu container |
| CLI only | ttyd (Web Terminal) |
| Full GUI + production | Kasm Workspaces |
| SSH/VNC/RDP gateway | Apache Guacamole |
| Pure browser (no server) | WebAssembly Linux (demo only) |

---

## 3. Method 1: Ubuntu Desktop in Browser (noVNC + Docker)

### Description
Runs a lightweight Ubuntu desktop inside Docker and exposes it via **noVNC** (HTML5 VNC client).

### Features
- Full Linux GUI
- Mouse & keyboard support
- No client software required

### Run Container
```bash
docker run -d \
  -p 6080:80 \
  --name ubuntu-browser \
  dorowu/ubuntu-desktop-lxde-vnc
```

### Access
```
http://SERVER_IP:6080
```

### Pros / Cons
**Pros**
- Very fast setup
- Good for demos

**Cons**
- Weak authentication
- Not ideal for public exposure

---

## 4. Method 2: Linux Terminal in Browser (ttyd)

### Description
Provides a **web-based terminal** connected to a Linux shell inside Docker.

### Use Cases
- Admin tools
- Dev environments
- Secure CLI access

### Run Container
```bash
docker run -d \
  -p 7681:7681 \
  --name linux-terminal \
  tsl0922/ttyd \
  ttyd bash
```

### Access
```
http://SERVER_IP:7681
```

### Pros / Cons
**Pros**
- Lightweight
- Fast
- Easy to secure behind Nginx

**Cons**
- No GUI

---

## 5. Method 3: Kasm Workspaces (RECOMMENDED)

### Description
Kasm is an **enterprise‑grade browser workspace platform** that runs Linux desktops in Docker.

### Features
- Ubuntu, Debian, Kali, Fedora
- Full desktop GUI
- User authentication
- Clipboard support
- HTTPS
- Session isolation
- Production ready

### Installation
```bash
curl -O https://kasm-static-content.s3.amazonaws.com/kasm_release_1.15.0.tar.gz
tar -xf kasm_release_1.15.0.tar.gz
cd kasm_release
sudo ./install.sh
```

### Access
```
https://SERVER_IP
```

### Why Kasm?
- Secure by default
- Multi-user
- Scales well
- Actively maintained

---

## 6. Method 4: Apache Guacamole (Clientless Remote Desktop)

### Description
A **web-based remote desktop gateway** supporting:
- SSH
- VNC
- RDP

### Architecture
```
Browser → Guacamole → Linux Container (VNC / SSH)
```

### Best Use Cases
- Existing SSH/VNC servers
- Mixed OS environments
- Central access portal

---

## 7. Method 5: WebAssembly Linux (Browser-only)

### Examples
- JSLinux
- v86
- WebVM

### Characteristics
- Runs entirely in browser
- No Docker
- No backend server

### Limitations
- Slow
- No persistence
- Demo only

---

## 8. Security Considerations (IMPORTANT)

Never expose Linux-in-browser setups publicly without:
- Authentication
- HTTPS
- Reverse proxy (Nginx)
- Firewall rules
- User isolation

### Recommended Security Stack
```
Internet → Nginx (HTTPS/Auth) → Docker Service → Linux Container
```

---

## 9. Recommended Architecture (Production)

```
Browser
   ↓
Nginx (HTTPS, Auth)
   ↓
Kasm Workspaces
   ↓
Docker Containers (Linux Distros)
```

---

## 10. Final Recommendation

For **serious or long‑term use**:

✅ **Use Kasm Workspaces**

For **quick testing or demos**:
- noVNC Ubuntu container
- ttyd for CLI

---

## 11. Next Steps (Optional Enhancements)
- Integrate with LDAP / SSO
- Add per-user containers
- Limit CPU/RAM per session
- Add persistent volumes
- Deploy behind Cloudflare

---

## 12. Summary

You can successfully run Linux in a browser using Docker in multiple ways. The correct choice depends on **security, scale, and user experience requirements**.

If you need:
- A **copy‑paste Docker Compose** setup
- **Nginx reverse proxy config**
- **Domain-based access**
- **Multi-user isolation**

You can extend this setup easily.

---

**End of document**

