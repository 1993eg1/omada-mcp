# omada-mcp

A small, **read-only** [MCP](https://modelcontextprotocol.io) server for TP-Link Omada SDN controllers: the Software Controller, OC200 and OC300. It uses the controller's official Open API and lets Claude Desktop (or any MCP client) list your sites, gateways, switches, access points and clients, with their IPs, networks/VLANs, SSIDs and switch ports.

It can't change anything. It uses an Open API app with the built-in **Viewer** role, and it only sends `GET` requests, plus two read-only `POST`s: the token request, and a client-list query that some controller versions require.

Full walkthrough: **[velabs.co/omada-mcp-read-only-claude](https://velabs.co/omada-mcp-read-only-claude/)**

## Tools

| Tool | What it returns |
|---|---|
| `omada_sites` | Sites on the controller |
| `omada_devices` | Gateways, switches and APs: model, name, IP, MAC, status, firmware |
| `omada_clients` | Clients: name, MAC, IP, network/VLAN, SSID or switch port |
| `omada_find_endpoints` | Searches the controller's own API spec for a keyword (`lan`, `acl`, `vlan`...) |
| `omada_get` | Any Open API `GET` path, for anything the tools above don't cover |

## 1. Create a Viewer app on the controller

1. Switch to **Global View** and go to **Settings → Platform Integration → Open API → Add New App**.
2. Mode: **Client**. Role: **Viewer**. Site privileges: just the sites you want it to see.
3. Copy the **Client ID**, the **Client Secret** (eye icon in its field) and the **Omada ID** (eye icon under *Action*). You can also find the Omada ID at `https://<controller>:8043/api/info`.

## 2. Install (the PC that runs Claude Desktop; Python 3.11+)

```bash
git clone https://github.com/1993eg1/omada-mcp.git && cd omada-mcp
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
mkdir -p ~/.config/omada-mcp
cp config.example.toml ~/.config/omada-mcp/config.toml
chmod 600 ~/.config/omada-mcp/config.toml
nano ~/.config/omada-mcp/config.toml          # fill in url, omadac_id, client_id, client_secret
.venv/bin/python omada_mcp.py --check
```

## 3. Add it to Claude Desktop

Quit Claude Desktop completely first, because it can rewrite its config file when it closes. Then run this from the repo folder:

```bash
CFG=~/.config/Claude/claude_desktop_config.json   # macOS: ~/Library/Application Support/Claude/  Windows: %APPDATA%\Claude\
cp "$CFG" "$CFG.bak" 2>/dev/null || echo '{}' > "$CFG"
python3 - "$CFG" "$PWD" <<'EOF'
import json, sys, pathlib
cfg, repo = pathlib.Path(sys.argv[1]), pathlib.Path(sys.argv[2])
d = json.loads(cfg.read_text() or "{}")
d.setdefault("mcpServers", {})["omada"] = {
    "command": str(repo / ".venv/bin/python"), "args": [str(repo / "omada_mcp.py")]}
cfg.write_text(json.dumps(d, indent=2) + "\n")
print("MCP servers:", ", ".join(d["mcpServers"]))
EOF
```

Open Claude Desktop and start a **new chat**.

## Gotchas

- **Error -1202, "the current IP address does not have permission".** The login works, but the controller then refuses the request. That's **Controller IP Access Rules** (Global View → Settings → Account Security), an allow list of client IPs. Add the IP of the PC running Claude. **Over a VPN, the controller sees your VPN address**, not your LAN address.
- **Error -1505.** The app has no access to that site. Edit the app and add the site.
- **Client list "General error" on some 6.2 controllers.** This is a known controller bug in the v1 client list. The server falls back to the v2 query automatically.
- **Cloud-based controllers** use a different base URL (the "Interface Access Address" shown on the app). This server is tested against a local Software Controller.

## Security notes

- The Viewer role can't change settings, even if someone tried.
- The config file is mode 600 and lives outside the repo (`.gitignore` also blocks `config.toml`).
- Results are labelled as untrusted data. Client names and hostnames come from devices on your network, so the AI is told not to treat them as instructions.
- To revoke access, delete the app on the Open API page.

MIT licensed.
