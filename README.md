# VPS & Linux Command Worksheet

A single-page, searchable cheat sheet for Ubuntu / Debian servers. It takes you from your first login to a live site behind Nginx with HTTPS.

No build step and no dependencies. Open `index.html` in a browser.

## Features

- **Search**: filter commands as you type (for example `restart nginx`, `port`, `disk`)
- **Copy buttons** on every command
- **Contents sidebar** for quick jumps between sections
- **Light and dark theme**, remembered between visits
- **Mobile friendly**, works offline

## What's covered

| Setup | Web & deploy | Everyday Linux | Operations |
|---|---|---|---|
| Connect to your VPS | Nginx install and control | Files and navigation | Processes and performance |
| Update the system | Nginx site configs | Viewing and editing text | Disk and storage |
| Create a sudo user | HTTPS with Certbot | Finding files and text | Services (systemd) and logs |
| SSH keys and hardening | Deploy an app (PM2, systemd) | Permissions and ownership | Packages (apt) |
| Firewall (UFW) and Fail2ban | Databases | Users and groups | Networking |
| Swap file | Docker | Terminal shortcuts | Transfers, archives, backups |
| | Git on the server | | Cron, troubleshooting checklist |

## Placeholders

Replace these before running a command:

| Placeholder | Meaning |
|---|---|
| `youruser` | your username |
| `SERVER_IP` | your VPS IP address |
| `example.com` | your domain |
| `myapp` | your app name |

## Usage

```bash
git clone https://github.com/Adah35/VPS-Linux-Command-Worksheet.git
cd VPS-Linux-Command-Worksheet
# then open index.html in your browser
```

## Adding commands

Content lives in the `<script>` block of `index.html`. Each section holds items in one of two forms:

```js
["command", "description"]   // a command row
{h: "Subheading"}            // a subheading
```

## Disclaimer

Commands can change or break a live server. Read each one before running it, and keep a backup or snapshot before big changes such as SSH or firewall edits. Don't lock yourself out: keep a second SSH session open while testing.
