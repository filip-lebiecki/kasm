# Remote Browser Isolation for Homelabs

Give visitors controlled access to your self-hosted apps — **without giving them access to your network** — using **KASM**, **Authentik**, and **Cloudflare Tunnel**.

---

## How It Works

The core idea is an inversion of Remote Browser Isolation. Normally RBI protects *you* from the web. Here it protects *your homelab from visitors*. Each user gets a disposable Chrome session, locked to a single URL via kiosk mode, sandboxed inside its own Docker network, and governed by `iptables` rules that allow traffic to exactly one service and nothing else.

```
User → Cloudflare Edge (no open ports, no exposed IPs)
            ↓  (encrypted tunnel)
        Authentik (identity + MFA enforcement)
            ↓  (signed OIDC token with group claims)
        KASM (spins up a per-user Chrome container)
            ↓
        iptables DOCKER-USER chain (packet-level firewall)
            ↓  (only matching source/dest/port passes)
        Internal application (Open WebUI, Beszel, etc.)
```

**Three independent enforcement layers:**

| Layer | What it does |
|---|---|
| Authentik | Verifies identity — username, password, MFA |
| KASM | Reads group claims, spins up the correct workspace |
| iptables | Drops all packets not matching an explicit allow rule |

**Docker networks used:**

- `kasm_guest_net` — isolated network for guest Chrome containers
- `kasm_power_net` — isolated network for power-user Chrome containers

---

## Prerequisites

- Ubuntu host with Docker installed
- A domain managed on Cloudflare
- Authentik instance reachable via Cloudflare Tunnel (see the [authentik repo](https://github.com/filip-lebiecki/authentik))
- ~8 GB RAM available per five concurrent sessions (each Chrome container uses 1–2 GB)

```bash
lsb_release -a
docker version
```

---

## 1. Install KASM

Download the release tarball, extract it, and run the installer:

```bash
cd /tmp
curl -O https://kasm-static-content.s3.amazonaws.com/kasm_release_1.17.0.7f020d.tar.gz
tar -xf kasm_release_1.17.0.7f020d.tar.gz
sudo bash kasm_release/install.sh
```

The installer prints admin credentials at the end — **copy them before the terminal scrolls**. KASM itself runs as a set of Docker containers:

```bash
docker ps
```

You'll see a database, proxy, API, agent, and manager — all working together to schedule and stream isolated browser sessions.

Log in to the management dashboard at `https://<kasm-host-ip>`.

### Install the Chrome workspace image

**Registry → Install Chrome**

KASM pulls the Docker image in the background. Verify it landed:

```bash
docker image ls
```

---

## 2. Expose KASM via Cloudflare Tunnel

Add a new route to your existing Cloudflare Tunnel:

**Networks → Connectors → [your tunnel] → Published application routes → Add**

| Field | Value |
|---|---|
| Domain | `kasm.yourdomain.com` |
| Service | `https://192.168.x.x` (KASM host IP) |
| No TLS Verify | ✅ (KASM uses a self-signed cert internally) |

Verify the route is live by navigating to `https://kasm.yourdomain.com`.

---

## 3. Create the Guest Workspace

### 3a. Add the workspace

**Workspaces → Add Workspace**

| Field | Value |
|---|---|
| Workspace Type | Container |
| Container Image | `chrome` |
| Friendly Name | `Open WebUI` |

Save. Launch the workspace and confirm the browser loads.

### 3b. Set the launch URL

Close the session. **Edit the workspace → Docker Run Config** — add the `LAUNCH_URL` environment variable so Chrome navigates automatically on startup:

```json
{
  "environment": {
    "LAUNCH_URL": "--ignore-certificate-errors http://192.168.x.x:6080/"
  }
}
```

### 3c. Enable kiosk mode

Add the `--kiosk` flag to the launch arguments to strip the address bar and lock the browser full-screen. This turns a general-purpose browser into a single-purpose appliance — no navigation, no tabs, no user error.

---

## 4. Network Isolation — Guest

Each user group gets its own Docker network. Containers on different networks cannot talk to each other unless explicitly bridged.

### Create the guest network

```bash
docker network create --driver bridge kasm_guest_net
```

Note the subnet Docker assigns — you will need it for the firewall rules:

```bash
docker network inspect kasm_guest_net | jq .[].IPAM
```

Example output: `172.20.0.0/16`. **Substitute your actual subnet below.**

### Add iptables rules

Docker preserves one chain that it will never overwrite: `DOCKER-USER`. All custom rules belong here.

```bash
sudo iptables -nvL DOCKER-USER
```

Build the chain rule by rule:

**Rule 1 — allow established and related connections** (standard; prevents return traffic from being dropped):

```bash
sudo iptables -A DOCKER-USER -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

**Rule 2 — allow the guest subnet to reach the target application only:**

```bash
sudo iptables -A DOCKER-USER -s 172.20.0.0/16 -d 192.168.x.x -p tcp --dport 6080 -j ACCEPT
```

**Rule 3 — drop everything else from the guest subnet:**

```bash
sudo iptables -A DOCKER-USER -s 172.20.0.0/16 -j DROP
```

**Rule 4 — return non-guest traffic to normal Docker handling:**

```bash
sudo iptables -A DOCKER-USER -j RETURN
```

### Attach the workspace to the guest network

**Edit the Open WebUI workspace → Restrict Image to Docker Network → `kasm_guest_net`**

Save. Launch the workspace — the app loads. Try navigating to an external site — the connection is refused. Confirm at the packet level:

```bash
sudo iptables -nvL DOCKER-USER
```

The DROP rule counter increments with each blocked request.

---

## 5. Create the Power User Workspace

Repeat the pattern for a second group, exposing a different application (e.g., a monitoring dashboard at port `7001`).

### Create the power network

```bash
docker network create --driver bridge kasm_power_net
docker network inspect kasm_power_net | jq .[].IPAM
```

Example subnet: `172.21.0.0/16`.

### Update iptables

List the current rules with line numbers before making changes:

```bash
sudo iptables -nvL DOCKER-USER --line-numbers
```

The `RETURN` rule must always be last. Remove it temporarily:

```bash
sudo iptables -D DOCKER-USER 4
```

Add the power-user allow rule:

```bash
sudo iptables -A DOCKER-USER -s 172.21.0.0/16 -d 192.168.x.x -p tcp --dport 7001 -j ACCEPT
```

Drop everything else from the power subnet:

```bash
sudo iptables -A DOCKER-USER -s 172.21.0.0/16 -j DROP
```

Re-append `RETURN`:

```bash
sudo iptables -A DOCKER-USER -j RETURN
```

Verify the final order:

```bash
sudo iptables -nvL DOCKER-USER --line-numbers
```

### Add the Beszel workspace in KASM

**Workspaces → Add Workspace**

| Field | Value |
|---|---|
| Workspace Type | Container |
| Container Image | `chrome` |
| Friendly Name | `Beszel` |
| Docker Run Config | `{"environment": {"LAUNCH_URL": "--ignore-certificate-errors http://192.168.x.x:7001/"}}` |
| Docker Network | `kasm_power_net` |
| Kiosk Mode | ✅ |

---

## 6. Connect KASM to Authentik via OIDC

OpenID Connect lets KASM delegate authentication entirely to Authentik. The user logs in once; Authentik issues a signed token containing their identity and group memberships; KASM reads those claims to decide which workspaces to display.

### Create the Authentik application

**Authentik → Applications → Create with Provider**

| Field | Value |
|---|---|
| Name | `kasm` |
| Provider type | OpenID Connect |
| Authorization flow | Implicit consent |
| Redirect URI | `https://kasm.yourdomain.com/api/oidc_callback` |

Under **Advanced Protocol Settings → Scopes**, add `groups` alongside the defaults (`openid`, `profile`, `email`). This is what gives KASM visibility into group membership.

Copy the **Client ID**, **Client Secret**, **Authorize URL**, **Token URL**, **Userinfo URL**, and **OpenID Configuration Issuer** from the provider detail page.

### Configure OIDC in KASM

**Access Management → Authentication → OpenID Connect → Add Configuration**

| Field | Value |
|---|---|
| Name | `authentik` |
| Default | ✅ |
| Client ID | (from Authentik) |
| Client Secret | (from Authentik) |
| Authorize URL | (from Authentik) |
| Token URL | (from Authentik) |
| Userinfo URL | (from Authentik) |
| Issuer | (OpenID Configuration Issuer from Authentik) |
| Scopes | `openid email profile groups` |
| Username Attribute | `email` |
| Group Attribute | `groups` |
| Logout with OIDC Provider | ✅ |

Save. The Authentik login option now appears on KASM's login screen.

---

## 7. Create Users and Groups

### In Authentik

**Directory → Groups → New Group** — create `guest`, then `power`.

**Directory → Users → New User** — create `guest` and `power` users. Email is mandatory because we use it as the KASM username identifier.

| User | Email | Group |
|---|---|---|
| `guest` | `guest@yourdomain.com` | `guest` |
| `power` | `power@yourdomain.com` | `power` |

Set passwords for both users. Assign each user to their group via **Groups → [group name] → Users → Add**.

### In KASM

**Access Management → Groups → Add Group** — create `guest` and `power` groups.

**Map SSO groups** — edit each KASM group, go to **SSO Group Mappings → Add**:

| KASM Group | SSO Provider | Group Attribute |
|---|---|---|
| `guest` | `authentik` | `guest` |
| `power` | `authentik` | `power` |

The group attribute value must match the literal group name on the Authentik side.

**All Users group** — edit it, go to **SSO Group Mappings → Add**, select `authentik`, and tick **Assign All Users**. This ensures every SSO-authenticated user inherits the baseline configuration.

---

## 8. Control Workspace Visibility

**All Users → Workspaces** — remove all entries so the default logged-in state is an empty desktop.

**Guest group → Workspaces → Add** — add `Open WebUI`.

**Power group → Workspaces → Add** — add `Beszel`.

### Test

Open `https://kasm.yourdomain.com` → choose Authentik → log in as `guest` → only Open WebUI is visible → launch it → AI chat loads. Delete the session and log out.

Log back in as `power` → only Beszel is visible → launch it → monitoring dashboard loads. External navigation is blocked.

> **Quality-of-life tweak:** Edit the OpenID Connect configuration in KASM and enable **auto-login** to skip the local-user/Authentik choice screen and redirect straight to Authentik on every visit.

---

## 9. Persist iptables Rules Across Reboots

Standard `iptables` commands do not survive a reboot. Install `iptables-persistent` to save your rules:

```bash
sudo apt-get install iptables-persistent
sudo netfilter-persistent save
```

Verify the saved rules:

```bash
cat /etc/iptables/rules.v4
```

To reload after a manual change:

```bash
sudo netfilter-persistent reload
```

> **Critical:** Without this step your security model silently disappears the next time the host restarts.

---

## Tradeoffs

| | This setup | VPN (Tailscale) | Reverse proxy (NPM / Cloudflare Access) |
|---|---|---|---|
| Network access granted | None — user stays in container | Full tunnel to your network | Direct path to the proxied app |
| Compromise blast radius | Browser → container escape → iptables bypass — three independent barriers | Network-wide if VPN key is stolen | Direct to the app if session is hijacked |
| Resource cost | High — 1–2 GB RAM per session | Minimal | Minimal |
| Operational complexity | High — KASM + Authentik + Cloudflare + Docker networks + iptables | Low | Low–medium |
| Best for | Untrusted visitors, apps with weak built-in auth | Trusted users needing broad access | Trusted users needing access to specific apps |

**Use this setup when** you are sharing access with people you do not fully trust — contractors, extended family, friends — or when you are exposing internal-only dashboards that were never designed to face the public internet.

**Use Tailscale or Cloudflare Access** when your users are trusted and your needs are simple. More power means more to maintain.

---

## Security Considerations

| Risk | Mitigation |
|---|---|
| Guest escapes the container | Requires browser exploit + container escape + iptables bypass — three independent exploit classes |
| User navigates to unauthorized apps | iptables DROP rule blocks at the packet level; kiosk mode removes the address bar entirely |
| Compromised Authentik account | Enforce MFA — non-negotiable |
| iptables rules lost on reboot | Install `iptables-persistent`; verify with `netfilter-persistent save` |
| High memory usage | Plan for 1–2 GB RAM per concurrent session; monitor with `docker stats` |
| Input lag | Acceptable for dashboards; not suitable for high-motion content or interactive apps |

---

## Repository Structure

```
.
└── README.md
```

No secrets are stored in this repository. All sensitive values (KASM admin credentials, Authentik client secrets) stay on the host or in `.env` files that are never committed.
