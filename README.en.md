# Cloudflare One-Click Tunnel

**English** ｜ [中文](README.md)

**English build:** `en/cf-tunnel-en.cmd` ｜ **中文版:** `zh/cf-tunnel-zh.cmd`

> 中文文档请见 [README.md](README.md)（默认）。

Expose any local HTTP port to the public internet in seconds — **no Cloudflare account, no domain, no configuration required**.

## Usage (three steps)

1. Open the `en` folder and double-click `cf-tunnel-en.cmd` (the Chinese build is `zh/cf-tunnel-zh.cmd`)
2. Type your local port (press Enter for the default `8080`)
3. Wait 2–10 seconds. When `https://xxxx.trycloudflare.com` appears, that is your public URL (already copied to the clipboard)

To stop the tunnel, press `Ctrl + C` in the window.

## Command line

```bat
cd en
cf-tunnel-en.cmd                 :: interactive mode, prompts for a port
cf-tunnel-en.cmd 8080            :: tunnel http://localhost:8080
cf-tunnel-en.cmd 3000            :: tunnel http://localhost:3000
cf-tunnel-en.cmd 0 http://127.0.0.1:5000   :: custom full URL (pass 0 as the first argument)
cf-tunnel-en.cmd 8080 -Protocol quic       :: switch transport protocol
```

Arguments:

| Argument | Description |
| --- | --- |
| `Port` (1st) | Local port; Enter defaults to 8080; pass `0` to ignore it and use a full URL instead |
| `Url` (2nd) | Full local address, e.g. `http://localhost:3000` |
| `-Protocol` | `http2` (default, TCP 7844, more firewall-friendly) / `quic` (UDP, usually faster) / `auto` |

## What it does for you

- Installs `cloudflared` automatically when missing: it probes several mirrors (`gh-proxy.com` / `ghproxy.net` / GitHub official / `ghfast.top` / `github.moeyy.xyz`), downloads from the fastest one, and falls back to `winget`. It installs to `%LOCALAPPDATA%\cf-tunnel\bin\cloudflared.exe` and **only downloads once**.
- Checks whether something is actually listening on the port, and warns you early (otherwise you would just see a 502 in the browser).
- Starts the tunnel, extracts the public URL from the logs, highlights it, and copies it to the clipboard.
- Suggests retrying with another protocol when the tunnel fails.

## Security notes

**Anything you tunnel becomes public.** A Quick Tunnel exposes your local service to the entire internet, and the random URL is not a password — anyone who has it can reach your service, and there is no login in front of it.

- Do not post the URL in group chats, forums, or anywhere public — while it is alive, treat it like a temporary password.
- Do not tunnel sensitive things: admin panels, databases, file shares, remote-desktop-like endpoints, or any service that has no authentication of its own. If you need access control, build it into the service (or use a named tunnel with Cloudflare Access).
- Keep your local service bound to `127.0.0.1` (the default). If it listens on `0.0.0.0`, it is already reachable from your LAN before this tool is involved.
- Traffic is decrypted at Cloudflare's edge and re-encrypted to your machine. Do not send data you would not hand to a third party.
- The address is disposable: press `Ctrl + C` when you are done. The next run issues a new URL and the old one stops working.
- Do not use it for anything that violates Cloudflare's terms or local law.

**About the download mirrors.** On the first run the script downloads `cloudflared.exe`. Because GitHub is slow or blocked on some networks, it probes several GitHub mirrors (`gh-proxy.com` / `ghproxy.net` / `ghfast.top` / `github.moeyy.xyz`), downloads from the fastest one, and falls back to `winget`. Mirrors are third parties, so if you care about supply-chain risk, verify the file against Cloudflare's published checksums:

```bat
certutil -hashfile "%LOCALAPPDATA%\cf-tunnel\bin\cloudflared.exe" SHA256
```

Or download `cloudflared` yourself from <https://github.com/cloudflare/cloudflared/releases> and put it on `PATH` — the script prefers an existing `cloudflared` and only downloads when it cannot find one.

**Privileges.** No administrator rights are needed. The binary is installed to `%LOCALAPPDATA%\cf-tunnel\bin\`; nothing is added to `PATH`, the registry, or the system.

## FAQ

**The URL shows 502 / Bad Gateway**
Your local service is not running, or the port is wrong. First confirm `http://localhost:<port>` works in a browser.

**`failed to dial to edge` / cannot reach Cloudflare edge**
Your network is blocking port 7844. Retry with another protocol: `cf-tunnel-en.cmd 8080 -Protocol quic` (or `-Protocol http2`), and use a proxy if necessary.

**Is the URL temporary?**
Yes. Quick Tunnels are free and temporary: **a new address is issued on every restart** and long-term availability is not guaranteed. They are a good fit for demos, integration testing, or reaching a local service from your phone.
For a stable hostname, use a named tunnel instead (`cloudflared tunnel login` → `tunnel create` → `tunnel route dns`) — that is a different workflow.

**I want a fixed address / access control**
That requires a Cloudflare account and your own domain. This tool does not cover that scenario.

## Requirements

- Windows 10 / 11
- Windows PowerShell 5.1 or PowerShell 7 (the built-in 5.1 is enough)
- Internet access; if your network blocks TCP 7844 or UDP, bring your own proxy

## Files

Two builds, identical in behaviour — only the console language differs. Each build lives in its own folder and is self-contained, so you can copy a single folder anywhere and double-click the `.cmd` inside it:

| Build | Folder | Entry point | Logic |
| --- | --- | --- | --- |
| English | `en/` | `cf-tunnel-en.cmd` | `cf-tunnel-en.ps1` |
| 中文 | `zh/` | `cf-tunnel-zh.cmd` | `cf-tunnel-zh.ps1` |

The `.cmd` file is the double-click entry point (it forwards to PowerShell, so you never have to change the execution policy). Both `.ps1` files run on Windows PowerShell 5.1 and PowerShell 7.

## License

MIT + NO CLAUDE License (MITNC-1.0, see [LICENSE](LICENSE))