---
title: "Self-Hosting Lavalink (NodeLink)"
description: "A complete guide to self-hosting a high-performance NodeLink audio server on Local PC, Linux VPS, Pterodactyl, and Docker, and linking it to Razor Bot."
icon: "volcano"
"og:image": "/Public/img/razor-banner.png"
"twitter:image": "/Public/img/razor-banner.png"
---

To power Razor's high-fidelity music engine without relying on unpredictable public Lavalink servers, you can self-host your own dedicated audio node. 

In this guide, we use **[NodeLink](https://github.com/PerformanC/NodeLink)** — an ultra-lightweight, high-performance, drop-in replacement for Lavalink built entirely in **Node.js**.

---

## ⚡ Why Choose NodeLink?

Traditional Lavalink runs on Java (JVM), which can consume 300MB–1GB+ of RAM and require complex Java runtime setups. **NodeLink** completely solves this:

| Feature | NodeLink | Traditional Lavalink |
| :--- | :--- | :--- |
| **Runtime** | **Node.js (v22+)** — zero extra Java installation needed | Java 17 / 21 JVM required |
| **RAM Consumption** | **~40MB – 80MB** (super lightweight) | 300MB – 1GB+ |
| **Startup Speed** | **< 1 second** | 10 – 30 seconds |
| **Compatibility** | **100% Lavalink v4 / Kazagumo compatible** | Native Lavalink |
| **Built-in Sources** | YouTube, Spotify, SoundCloud, Deezer, Apple Music, Twitch, Bandcamp | Requires third-party plugins |

<Tip>
  Because **Razor Bot** already runs on Node.js, your system already has everything needed to run NodeLink without installing any additional runtimes!
</Tip>

---

## 📋 Prerequisites

Before setting up NodeLink, ensure your system meets these basic requirements:

- **[Node.js v22 LTS (or higher)](https://nodejs.org/)** — Verify by executing `node -v` in your terminal.
- **[Git](https://git-scm.com/)** — Used to clone the NodeLink repository.
- An open network port (default is `2333` or `3000`).

---

## 🛠️ Installation & Hosting Methods

Choose the hosting environment where you want to deploy NodeLink:

<Tabs>
  <Tab title="Option 1: Local System (Windows / macOS / Linux)">
    Running NodeLink locally on the same computer as Razor is the easiest way to test your bot without needing a VPS.

    <Steps>
      <Step title="Clone the NodeLink Repository">
        Open your terminal or PowerShell and clone the official repository:
        ```bash
        git clone https://github.com/PerformanC/NodeLink.git
        cd NodeLink
        ```
      </Step>

      <Step title="Install Node.js Dependencies">
        Install the necessary packages:
        ```bash
        npm install
        ```
      </Step>

      <Step title="Create Configuration File">
        Copy the default configuration template:
        
        **On Windows (PowerShell or CMD):**
        ```powershell
        copy config.default.ts config.ts
        ```
        
        **On Linux / macOS:**
        ```bash
        cp config.default.ts config.ts
        ```
      </Step>

      <Step title="Configure Port and Password">
        Open `config.ts` in your code editor (e.g., VS Code). Locate the `server` configuration section:

        ```typescript
        server: {
          host: "0.0.0.0",
          port: 2333, // Default is 2333, or change to 3000
          password: "youshallnotpass", // Set your preferred secure password
        },
        ```
        Save the file.
      </Step>

      <Step title="Start NodeLink">
        Run the launch command:
        ```bash
        npm run start
        ```

        Once started, you will see a confirmation log in your console:
        ```text
        [NodeLink] Ready to accept connections on 0.0.0.0:2333
        ```
        Leave this terminal window open while Razor is running.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Option 2: Linux VPS (24/7 PM2 Hosting)">
    Deploying NodeLink to a Linux Virtual Private Server (Ubuntu/Debian) ensures your audio stream stays online 24/7 with zero interruption.

    <Steps>
      <Step title="Install Node.js v22 and Git">
        Connect to your VPS via SSH and install the official NodeSource Node.js 22 LTS packages:
        ```bash
        # Add NodeSource repository
        curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -

        # Install Node.js and Git
        sudo apt update && sudo apt install -y nodejs git
        ```
      </Step>

      <Step title="Clone and Build NodeLink">
        Clone NodeLink into `/opt/nodelink` (or your preferred directory) and install dependencies:
        ```bash
        sudo git clone https://github.com/PerformanC/NodeLink.git /opt/nodelink
        cd /opt/nodelink
        sudo npm install
        ```
      </Step>

      <Step title="Setup Configuration">
        Generate your configuration file:
        ```bash
        sudo cp config.default.ts config.ts
        sudo nano config.ts
        ```

        Configure your host, port, and a secure password:
        ```typescript
        server: {
          host: "0.0.0.0",
          port: 2333,
          password: "your_super_secret_password_here",
        },
        ```
        Press `Ctrl + O` then `Enter` to save, and `Ctrl + X` to exit `nano`.
      </Step>

      <Step title="Configure Firewall (UFW)">
        If you run UFW on your VPS, open the NodeLink port so Razor can connect remotely:
        ```bash
        sudo ufw allow 2333/tcp
        sudo ufw reload
        ```

        <Note>
          If your VPS is hosted on **AWS EC2**, **Oracle Cloud**, **Google Cloud**, or **Azure**, remember to also open port `2333` in your cloud provider's **Security Groups / Ingress Firewall Rules**.
        </Note>
      </Step>

      <Step title="Daemonize with PM2 (24/7 Background Process)">
        Use PM2 to keep NodeLink running indefinitely and restart automatically upon VPS reboot:
        ```bash
        # Install PM2 globally if not already installed
        sudo npm install -g pm2

        # Launch NodeLink under PM2
        pm2 start npm --name "nodelink" -- run start

        # Save PM2 process list and configure system startup
        pm2 save
        pm2 startup
        ```
        Copy and run any command output by `pm2 startup` to finish configuring automatic system boot persistence.
      </Step>

      <Step title="(Optional) Add SSL & Domain with Nginx">
        If you have a domain pointing to your VPS (e.g. `lavalink.yourdomain.com`) and wish to connect securely via SSL (`secure: true` on port `443`):

        1. Install Nginx and Certbot:
           ```bash
           sudo apt install -y nginx certbot python3-certbot-nginx
           ```
        2. Create an Nginx site configuration (`/etc/nginx/sites-available/nodelink`):
           ```nginx
           server {
               server_name lavalink.yourdomain.com;

               location / {
                   proxy_pass http://127.0.0.1:2333;
                   proxy_http_version 1.1;
                   proxy_set_header Upgrade $http_upgrade;
                   proxy_set_header Connection "upgrade";
                   proxy_set_header Host $host;
                   proxy_set_header X-Real-IP $remote_addr;
                   proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
               }
           }
           ```
        3. Enable the site and request a free Let's Encrypt certificate:
           ```bash
           sudo ln -s /etc/nginx/sites-available/nodelink /etc/nginx/sites-enabled/
           sudo nginx -t && sudo systemctl reload nginx
           sudo certbot --nginx -d lavalink.yourdomain.com
           ```
      </Step>
    </Steps>
  </Tab>

  <Tab title="Option 3: Pterodactyl Panel">
    If you use a game or bot hosting service running the **Pterodactyl** panel, you can easily deploy NodeLink using a standard Node.js egg.

    <Steps>
      <Step title="Select or Create a Server with Node.js 22+">
        1. In your Pterodactyl panel, create or open a server utilizing the **Generic Node.js Egg**.
        2. In the server's **Configuration / Startup** settings, make sure the Docker image points to Node.js 22 (e.g. `ghcr.io/pterodactyl/yolks:nodejs_22`).
      </Step>

      <Step title="Note Your Allocated Port">
        1. Navigate to the **Network** or **Allocations** tab in your Pterodactyl panel.
        2. Note your server's **IP/Hostname** and **Assigned Port** (e.g., `192.168.1.100` and port `25580`).
        
        <Warning>
          On Pterodactyl, you **must** use the specific port assigned to your server allocation. You cannot use `2333` unless that port has been explicitly allocated to your server.
        </Warning>
      </Step>

      <Step title="Upload or Clone NodeLink Files">
        - **Option A (Git):** If your egg supports Git cloning on startup, provide the repository URL `https://github.com/PerformanC/NodeLink.git`.
        - **Option B (File Manager):** Download the [NodeLink Repository ZIP](https://github.com/PerformanC/NodeLink/archive/refs/heads/main.zip), extract it, and upload all files directly into the root directory of your Pterodactyl server via SFTP or the built-in web File Manager.
      </Step>

      <Step title="Configure config.ts">
        1. In the **Files** manager, make a copy of `config.default.ts` and name it `config.ts`.
        2. Open `config.ts` and set:
           - `port`: Replace the default port with your **Allocated Port** from Step 2 (e.g. `25580`).
           - `password`: Set your connection password.
        3. Save your changes.
      </Step>

      <Step title="Set Startup Command and Launch">
        1. In the **Startup** tab, ensure the Startup Command is set to:
           ```bash
           npm run start
           ```
        2. Go to the **Console** tab and click **Start**.
        3. Pterodactyl will run `npm install` and boot NodeLink. Verify the console displays that NodeLink is listening on your allocated port.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Option 4: Docker & Docker Compose">
    If you manage your infrastructure with Docker, you can run NodeLink inside an isolated container with a single command.

    ### Running with Docker CLI
    ```bash
    docker run -d \
      --name nodelink \
      --restart unless-stopped \
      -p 2333:2333 \
      ghcr.io/performanc/nodelink:latest
    ```

    ### Running with Docker Compose
    Create a `docker-compose.yml` file:

    ```yaml
    version: "3.8"

    services:
      nodelink:
        image: ghcr.io/performanc/nodelink:latest
        container_name: nodelink
        restart: unless-stopped
        ports:
          - "2333:2333"
        environment:
          NODELINK_SERVER_HOST: "0.0.0.0"
          NODELINK_SERVER_PORT: "2333"
          NODELINK_SERVER_PASSWORD: "youshallnotpass"
    ```

    Launch the container in the background:
    ```bash
    docker compose up -d
    ```

    To inspect live logs:
    ```bash
    docker compose logs -f nodelink
    ```
  </Tab>
</Tabs>

---

## 🔗 Linking NodeLink in `config.js` of Razor Bot

Once your NodeLink instance is running, you must configure Razor Bot to connect to it.

Razor supports a **multi-node failover array**. Nodes listed in the `lavalink` array are tried in sequence. If a primary node disconnects or goes offline, Razor automatically fails over to the next available backup node with zero downtime.

### Opening `config.js`

Open `config.js` in your Razor Bot root directory and locate the `lavalink` array configuration:

```javascript
  // ── Lavalink Music Servers ─────────────────────────────────────────────────
  // Nodes are tried in order. Automatic failover occurs on disconnect.
  lavalink: [
    {
      name: "Primary Public Node",
      url: process.env.LAVALINK_URL || "lavalink.jirayu.net:443",
      auth: process.env.LAVALINK_AUTH || "youshallnotpass",
      secure: true,
    },
    {
      name: "Backup Local NodeLink",
      url: "localhost:3000", // or localhost:2334 / localhost:2333
      auth: "youshallnotpass",
      secure: false,
    },
  ],
```

---

### Configuration Fields Explained

Each node object in the `lavalink` array contains the following properties:

| Property | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `name` | `string` | A friendly display label for this node in console startup logs and diagnostic screens. | `"My Private NodeLink"` |
| `url` | `string` | The hostname/IP and port of your node in `host:port` format. **Do not include `http://` or `ws://` protocols.** | `"localhost:2333"` or `"144.24.10.5:2333"` |
| `auth` | `string` | The authorization password configured in NodeLink's `config.ts` (`server.password`). | `"youshallnotpass"` |
| `secure` | `boolean` | Set to `true` **only** if the node uses an SSL/TLS encrypted connection (`wss://`, port `443` with a domain). Set to `false` for raw IPs, localhost, or unencrypted ports. | `false` (or `true` if using domain SSL) |

---

### Common Setup Scenarios

Here is how to configure `config.js` depending on where your NodeLink instance is hosted:

<Tabs>
  <Tab title="Scenario A: Local NodeLink on Same Machine">
    If Razor Bot and NodeLink are running on the same local computer or VPS:

    ```javascript
    lavalink: [
      {
        name: "Local NodeLink",
        url: "localhost:2333", // or localhost:3000
        auth: "youshallnotpass",
        secure: false,
      },
    ],
    ```
  </Tab>

  <Tab title="Scenario B: Remote VPS / Dedicated Server (Raw IP)">
    If NodeLink runs on an external VPS without an SSL reverse proxy:

    ```javascript
    lavalink: [
      {
        name: "Dedicated VPS NodeLink",
        url: "YOUR_VPS_IP:2333", // e.g. "123.45.67.89:2333"
        auth: "your_super_secret_password_here",
        secure: false,
      },
    ],
    ```
  </Tab>

  <Tab title="Scenario C: Domain with SSL (Nginx / Cloudflare)">
    If you configured a domain with SSL reverse proxy (port 443):

    ```javascript
    lavalink: [
      {
        name: "Production Secure NodeLink",
        url: "lavalink.yourdomain.com:443",
        auth: "your_super_secret_password_here",
        secure: true, // Must be true for SSL / wss://
      },
    ],
    ```
  </Tab>

  <Tab title="Scenario D: Pterodactyl Server">
    If NodeLink runs on a Pterodactyl panel:

    ```javascript
    lavalink: [
      {
        name: "Pterodactyl NodeLink",
        url: "node1.yourpanelhost.com:25580", // Replace with your node address & assigned port
        auth: "your_super_secret_password_here",
        secure: false,
      },
    ],
    ```
  </Tab>

  <Tab title="Scenario E: Multi-Node Primary + Backup Failover">
    Make your self-hosted NodeLink the primary server, with a public node as an automatic backup fallback if your node ever restarts:

    ```javascript
    lavalink: [
      {
        name: "Primary Self-Hosted NodeLink",
        url: process.env.LAVALINK_URL || "localhost:2333",
        auth: process.env.LAVALINK_AUTH || "youshallnotpass",
        secure: false,
      },
      {
        name: "Backup Public Node",
        url: "lavalink.jirayu.net:443",
        auth: "youshallnotpass",
        secure: true,
      },
    ],
    ```
  </Tab>
</Tabs>

---

## 🔒 Using Environment Variables (`.env`)

For maximum security and to avoid hardcoding sensitive passwords into source files, you can configure your primary node using environment variables.

In your Razor Bot `.env` file, add:

```env
# LAVALINK / NODELINK CONFIGURATION
LAVALINK_URL=123.45.67.89:2333
LAVALINK_AUTH=your_super_secret_password_here
```

Your `config.js` will automatically read these variables via `process.env.LAVALINK_URL` and `process.env.LAVALINK_AUTH`!

---

## 🚀 Verifying the Connection

After configuring `config.js`, start (or restart) Razor Bot:

```bash
npm start
# or on VPS with PM2:
pm2 restart razor-bot
```

Monitor your terminal console. When Razor initializes the Kazagumo music client, you will see the successful connection confirmation:

```text
[SUCCESS] Lavalink Backup Local NodeLink: Ready!
```

### Discord Verification Test
1. Join any voice channel in your Discord server.
2. Type `/music play: lofi hip hop` or play any track URL.
3. Razor should immediately join your voice channel and begin streaming audio smoothly.
4. Test voice controls like `/music queue`, `/music pause`, `/music resume`, and `/music skip`.

---

## 🔍 Troubleshooting & FAQs

<AccordionGroup>
  <Accordion title="Error: connect ECONNREFUSED">
    Razor cannot reach the specified host and port.
    
    - **Check NodeLink Status**: Ensure NodeLink is actually running in its terminal or via `pm2 status`.
    - **Check Port & Host**: In NodeLink's `config.ts`, verify that `host` is set to `"0.0.0.0"` (listening on all interfaces), not `"127.0.0.1"`, if connecting from an external server.
    - **Check Firewall / Cloud Ports**: On a VPS, ensure port `2333` is opened in UFW (`sudo ufw allow 2333/tcp`) and in your cloud provider's Security Groups (AWS, Oracle, etc.).
  </Accordion>

  <Accordion title="Error: 401 Unauthorized">
    The authorization password provided in Razor's `config.js` (`auth`) does not match the password specified in NodeLink's `config.ts` (`server.password`). Verify that both strings match exactly (case-sensitive).
  </Accordion>

  <Accordion title="WebSocket connection failed / SSL Error">
    - If you are connecting using a raw IP address (e.g. `123.45.67.89:2333`) or `localhost`, ensure `secure: false`. Setting `secure: true` on an unencrypted port will cause the WebSocket handshake to fail.
    - If you are using `secure: true`, ensure you specified port `443` and that your Nginx/Caddy reverse proxy has a valid SSL certificate with WebSocket headers (`Upgrade: $http_upgrade`, `Connection: "upgrade"`).
  </Accordion>

  <Accordion title="Pterodactyl: EADDRINUSE (Address already in use)">
    In NodeLink's `config.ts`, make sure you changed the port to the **exact port allocated** to your Pterodactyl container by the panel under **Network / Allocations**. If you keep the default `2333`, another container or the host may block it.
  </Accordion>

  <Accordion title="NodeLink fails to start: SyntaxError / Unsupported Node.js version">
    NodeLink requires **Node.js v22 or higher**. If you are running Node.js 18 or 20, you will encounter syntax errors during startup. Update your Node.js runtime to version 22 LTS or newer using NodeSource or `nvm`.
  </Accordion>
</AccordionGroup>

