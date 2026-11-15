# LINUX
תיעוד מלא של כל מה שרלוונטי לדרך והשימוש בלינוקס 

## Yana remote access (from nogi's main rig)

Opens Yana's PC through a Cloudflare Access SSH tunnel (`ssh.yana-sr.com`). Tunnels start **on demand**; nothing runs at login.

| File | Does |
|---|---|
| `bin/yana-desktop` | Her XFCE desktop (xrdp, port 3390). Starts the tunnel if needed, then opens `sdl-freerdp` |
| `bin/yana-screen` | Her real screen (Plasma, KRdp, port 3389). She sees a "screen is shared" indicator |
| `systemd/yana-xrdp-tunnel.service`, `systemd/yana-krdp-tunnel.service` | The SSH tunnels. `Restart=on-failure`, max 3 starts per 5 min |

Install: copy `bin/*` to `~/.local/bin`, `systemd/*` to `~/.config/systemd/user`, run `systemctl --user daemon-reload`. Do not `enable` the services.

If a script says "login required": `cloudflared access login https://ssh.yana-sr.com` (once).

**Why on demand:** the xrdp tunnel was once enabled with `Restart=always`. When the Access login expired, `cloudflared` opened the login page in the browser every ~15 s (101 restarts).

## FortiVPN (lap)

Saved as a **system** unit (not `~/.config/systemd/user`), because `openfortivpn` needs root to bring up the `tun` device and routes. Started **on demand**; not enabled at boot.

| File | Does |
|---|---|
| `systemd/fortivpn.service` | Runs `openfortivpn -c /etc/openfortivpn/config`. `Restart=on-failure`, max 3 starts per 5 min |

`/etc/openfortivpn/config` (root:root, mode 600, **not in this repo**) holds the host, port, username, trusted cert and password:

```
host = 62.90.190.13
port = 10443
username = nogi
password = ...
trusted-cert = 473d2050c67f9520c2ee5975c49547d3582f3d27c8118d23dc86575a946a2001
```

Install:

```bash
sudo install -d -m 700 /etc/openfortivpn
sudo sudoedit /etc/openfortivpn/config   # paste the block above, fill in password, save
sudo chmod 600 /etc/openfortivpn/config
sudo cp systemd/fortivpn.service /etc/systemd/system/fortivpn.service
sudo systemctl daemon-reload
```

Use: `sudo systemctl start fortivpn` / `stop` / `status`. Logs: `journalctl -u fortivpn -f`.
