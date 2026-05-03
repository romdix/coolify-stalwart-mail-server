# Stalwart v0.16 on Coolify: The Proxy-Safe Setup Guide

[![Maintained by Romdix](https://img.shields.io/badge/Maintained%20by-Romdix-blue.svg)](https://github.com/Romdix)

Deploying the [Stalwart Mail Server](https://stalw.art/) (v0.16+) behind Coolify's Traefik reverse proxy creates a notorious "Catch-22" security loop. 

This guide provides the exact architecture and steps required to bypass the bot-ban loop, configure DNS-01 SSL certificates, and achieve a stable, production-ready mail server.

## 🚨 The "Catch-22" Loop Explained
If you deploy Stalwart normally in Coolify, you will likely be permanently locked out of the Web UI with a **502 Bad Gateway** error. 
1. Bots constantly scan exposed internet ports (like Port 25), OR Coolify's internal health-checker pings the container's ports.
2. Stalwart's highly aggressive `fail2ban` security detects these connection attempts and bans the IP address.
3. Because traffic routes through Docker's network, the IP address Stalwart bans is `10.0.9.3` (Coolify's Traefik proxy).
4. Once Traefik is banned, the Web UI's API requests fail, locking you out. Restarting the container does not clear the ban database in v0.16.

---

## The Solution: Stealth Deployment

To break the loop, we must deploy the server in "Stealth Mode," whitelist the proxy, and *then* open the network gates.

### Step 1: The "Stealth" Compose File
Create a new Docker Compose resource in Coolify using the `docker-compose.yml` file provided in this repository. 
**Crucial:** Ensure the `ports:` block is entirely removed or commented out. This prevents external bots and health checkers from triggering the fail2ban security.

In the Coolify container settings, set your **Domains** field to your desired admin URL, appending port 8080: `https://mail.yourdomain.com:8080`. Deploy the container.

### Step 2: Obtain the Bootstrap Password
1. Navigate to the **Logs** tab for the Stalwart container in Coolify.
2. Locate the log entry that says `🔑 Stalwart bootstrap mode`.
3. Copy the temporary password.

### Step 3: Whitelist the Proxy
Because there are no exposed ports, Traefik is safe from bans, and your login will succeed.
1. Navigate to `https://mail.yourdomain.com/admin` and log in (`admin` + bootstrap password).
2. Complete the initial setup wizard.
3. Once in the dashboard, go to **Settings (Gear Icon) -> Security -> Allowed IPs**.
4. Create new whitelist entries for your internal Docker IP ranges:
   * `10.0.0.0/8`
   * `172.16.0.0/12`
   * `192.168.0.0/16`
5. Click **Save**.

### Step 4: Open the Gates
Now that Traefik is permanently whitelisted, we can safely expose the mail routing ports.
1. Go back to Coolify and edit the Docker Compose text.
2. Uncomment the `ports:` block (25, 465, 993, etc.).
3. Click **Deploy**.

---

## Fixing SSL / TLS (The DNS-01 Challenge)

Because Traefik owns port 443, and your apex domain (`yourdomain.com`) likely points to a separate website, standard HTTP-01 or TLS-ALPN-01 Let's Encrypt challenges will fail silently in the background. **You must use a DNS-01 challenge.**

*(This guide assumes you are using Cloudflare for DNS management, but the concept applies to any supported DNS provider).*

### 1. Configure the DNS Provider
1. Generate an API Token in Cloudflare with `Zone | DNS | Edit` permissions for your specific domain.
2. In Stalwart: Go to **Settings (Gear Icon) -> Network -> DNS -> DNS Providers**.
3. Create a new Cloudflare provider and paste your API Token.

### 2. Configure the ACME Provider
1. Go to **Settings -> TLS -> ACME Providers**.
2. Click **Create Provider**.
3. **Directory URL:** `https://acme-v02.api.letsencrypt.org/directory`
4. **Challenge Type:** `DNS-01`
5. **Contact Email:** `admin@yourdomain.com`
6. *(Important: Leave External Account Binding completely blank)*.

### 3. Assign to Your Domain
1. In the left sidebar, click **Domains** -> `yourdomain.com`.
2. Scroll to the **DNS** section and change DNS Management to your Cloudflare provider.
3. Scroll to the **TLS -> Certificate Management** section.
4. Select **ACME TLS certificate management**.
5. In the dropdown directly below it, select the `DNS-01` provider you just created.
6. Add your Additional Hostnames (`mail`, `mta-sts`, `autoconfig`).
7. Click **Save**.

### 4. Apply the Global Default Certificate
Wait ~30 seconds for the certificate to generate. 
1. Go to **Settings (Gear Icon) -> Network -> General**.
2. Scroll to the bottom to **Default Certificate**.
3. Click the magnifying glass and select your newly generated Let's Encrypt certificate.
4. Click **Save**. 

This completely secures your listeners (Port 465, 993, 25) via SNI and resolves the `tls.multiple-certificates-available` warning.

---
*Maintained by [Romdix](https://github.com/Romdix) — AI & Infrastructure Solutions*
