<div align="center">

# 👽 AlienOS

### A full Linux desktop inside a Kaggle notebook

[![GitHub](https://img.shields.io/badge/GitHub-AlienOS--Kaggle--Notebook-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MrAliencito/AlienOS-Kaggle-Notebook)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Selkies](https://img.shields.io/badge/Selkies-2.2.1-6C4CF1?style=flat-square)
![XFCE](https://img.shields.io/badge/XFCE-4-2284F2?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)
![Status](https://img.shields.io/badge/Status-experimental-F59E0B?style=flat-square)

**XFCE4 + Firefox + audio + clipboard + passwordless `sudo`, served from Kaggle with Selkies and a Cloudflare Quick Tunnel.**

[📸 Screenshots](#-screenshots) · [🚀 Quickstart](#-quickstart) · [🧯 Troubleshooting](#-troubleshooting) · [🔐 Security](#-security-and-kaggle) · [🇪🇸 Español](README.md)

![AlienOS demo: XFCE desktop, terminal, nvidia-smi and CUDA running inside a Kaggle notebook](docs/media/demo.gif)

</div>

> [!WARNING]
> **Kaggle notice:** this project **is not a free VPS** and not a service for third parties. Kaggle's [Acceptable Use Policy](https://www.kaggle.com/aup) forbids *server farming*, non-ML/data-science workloads, circumvention or obfuscation tooling, and letting other people access your account. **Using this on Kaggle can get your account suspended or terminated.**
>
> **Security notice:** the public URL + password grant desktop access, and the `AlienOS` user has **passwordless `sudo`**. Anyone with those credentials gets root inside the container. Do not use it with sensitive data and never publish the password or the tunnel URL.

---

## ✨ What AlienOS is

AlienOS runs an **XFCE4** desktop inside a Kaggle session, streams it with **Selkies** (WebSockets by default) and exposes it through a **Cloudflare Quick Tunnel**.

It does not replace Kaggle's OS: it uses the Ubuntu-compatible userspace and an isolated session. Open the notebook in Kaggle, run the cells, wait for the URL and log in from your browser.

### What you get

| Component | What it adds |
|---|---|
| 🖥️ **XFCE4** | Lightweight desktop, panel, Plank dock and terminal |
| 🎥 **Selkies 2.2.1** | WebSocket streaming; optional WebRTC with TURN |
| 🔊 **PulseAudio** | Output audio via `output.monitor`, microphone in `demand` mode |
| 🦊 **Firefox** | Installed from apt, with official Mozilla binary as fallback |
| 🧭 **Zen Browser** | Firefox-based alternative as a backup |
| ⚡ **NVENC / CPU** | H.264 on the GPU when available, CPU encoding otherwise |
| 🌐 **Cloudflare Tunnel** | HTTPS URL without opening ports on Kaggle |
| 🔐 **Basic Auth** | `AlienOS` user and a password generated into a private file |
| 🛡️ **Passwordless sudo** | `sudo -i` and a "Terminal (root)" launcher in Plank |
| 🧠 **Supervisor** | Restarts XFCE components if they die, on the same D-Bus |
| 💾 **Optional persistence** | Moves profiles and data to `/kaggle/working` so **Persistence → Files** keeps them |

---

## 📸 Screenshots

Real captures from an AlienOS session on Kaggle. Tunnel URLs and sensitive data are hidden or cropped.

| Selkies login | Firefox on the desktop |
|---|---|
| [![Selkies login with the URL blurred](docs/screenshots/06-login.png)](docs/screenshots/06-login.png) | [![Firefox with a speed test](docs/screenshots/01-firefox.png)](docs/screenshots/01-firefox.png) |
| **Login (URL blurred)** | **Firefox + 3.5 Gbps speed test** |

| Hardware report | NVIDIA T4 GPU |
|---|---|
| [![Terminal with a hardware report](docs/screenshots/02-terminal.png)](docs/screenshots/02-terminal.png) | [![nvidia-smi with two Tesla T4](docs/screenshots/03-nvidia-smi.png)](docs/screenshots/03-nvidia-smi.png) |
| **OS, CPU and RAM** | **Two Tesla T4** |

| CUDA and PyTorch | Kaggle session |
|---|---|
| [![CUDA and PyTorch available](docs/screenshots/04-cuda-pytorch.png)](docs/screenshots/04-cuda-pytorch.png) | [![Kaggle session with T4 x2](docs/screenshots/05-kaggle-session.png)](docs/screenshots/05-kaggle-session.png) |
| **CUDA 13 and PyTorch** | **T4 x2 session** |

---

## 🚀 Quickstart

> First run takes a while: it installs XFCE, Firefox, Zen, Selkies and cloudflared. Be patient and keep the tab open.

### 1. Create and verify your account

1. Go to [kaggle.com](https://www.kaggle.com/) and sign up with **Google**.
2. Open your **profile**.
3. Click **Verify account** and confirm with the SMS code.

### 2. Create the notebook

1. Click **Create → New Notebook**.
2. In the notebook menu, go to **File → Upload Notebook**.
3. Select **`AlienOS_Kaggle_Desktop.ipynb`**.
4. Click **Import**.

### 3. Enable Persistence (recommended)

Open **Notebook options / Settings** and set **Persistence** to **Files** (or **Variables & Files**).

That makes `/kaggle/working` survive between interactive sessions. The notebook moves Desktop, Documents, Downloads, Firefox, OpenCode and config files there.

### 4. Start the session

1. Click **Start Session**.
2. Wait in the queue if there is one.
3. Once it boots you will see the session specs: CPU, RAM, GPU and disk.

> Recommended: **GPU T4 x2**. It also works without a GPU, just slower.

### 5. Run everything

1. Click **Run All**.
2. Wait for every cell to finish. The first run is the slowest because of all the installs.

### 6. Open the desktop

At the end of the run, the output of cell 14/16 prints a URL like:

```
https://<subdomain>.trycloudflare.com
```

Copy it and open it in a new browser tab.

- **User:** `AlienOS`
- **Password:** see the next step.

### 7. Get the password

In a new cell inside the Kaggle notebook:

```python
print(open("/home/AlienOS/.config/selkies/password").read().strip())
```

Or from a terminal inside the desktop:

```bash
cat ~/.config/selkies/password
```

Paste it in the login form and you are in.

> Never publish that password or the tunnel URL. If you share a screenshot, blur both.

### 8. Done

You now have Firefox, a terminal, Plank and a panel. For root:

```bash
sudo -i
```

Or use the **Terminal (root)** launcher in Plank.

---

## 🔑 Credentials

| Item | How to get it |
|---|---|
| 🌐 URL | Output of cell 14/16 |
| 👤 User | `AlienOS` |
| 🔐 Password | `print(open("/home/AlienOS/.config/selkies/password").read().strip())` |
| 🛡️ Root | `sudo -i` or **Terminal (root)** |
| 📁 Password file | `/home/AlienOS/.config/selkies/password` |

The password is generated in **cell 11** and stored with `0600` permissions. It is never printed in the final panel.

---

## 🛡️ Passwordless sudo

The `AlienOS` user can run:

```bash
sudo -i
sudo apt update
sudo <command>
```

Without a password, via `/etc/sudoers.d/90-alienos-nopasswd`.

> ⚠️ This gives root inside the container to anyone who reaches the desktop. Handy for an ephemeral Kaggle session, unsafe for production. If you do not need it, delete that file or replace `NOPASSWD:ALL` with a stricter policy.

---

## 💾 Persistence between sessions

Kaggle is **ephemeral** by design: the container is destroyed when the session ends. Kaggle offers an official **Persistence** option for interactive sessions, and the notebook prepares the folders to use it.

Enable it **before** the session stops, under **Notebook options / Settings → Persistence → Files** (or **Variables & Files**).

- **Files**: keeps `/kaggle/working`.
- **Variables & Files**: also keeps Python variables.
- Best effort: a crash can still lose it.
- Only applies to interactive sessions, not to `Save & Run All`.
- Limit: **20 GB** in `/kaggle/working`.

The notebook symlinks `~/Desktop`, `~/Documents`, `~/Downloads`, `~/Projects`, `~/.mozilla`, `~/.local`, `~/.config/xfce4`, `~/.config/plank`, `~/.config/autostart`, `~/Aplicaciones` and the RPCS3 config/cache into `/kaggle/working/AlienOS/persist/`.

**What is not kept:** system packages installed with `apt`, `/tmp`, processes, memory, and the Selkies password (intentionally ephemeral).

### Session limits

- **12 hours** max for CPU/GPU, **9 hours** for TPU. No extensions.
- The interactive session stops after **~20 minutes of inactivity** (up to 60 in some cases).
- Using the desktop in another tab **does not count** as activity for Kaggle.
- There is no official way to bypass the 12 h cap or turn Kaggle into a permanent server.

---

## 🦊 Firefox and Zen

Cell 6 tries Firefox twice: `apt-get install firefox`, and if Ubuntu 24.04 installs the snap stub or fails, it downloads the **official Mozilla binary** to `/opt/firefox` and links it in `/usr/local/bin/firefox`. Then it creates the launcher, adds it to Plank and sets it as the default browser. **Zen Browser** stays as an alternative.

If the default browser does not change:

```bash
xdg-settings set default-web-browser firefox.desktop
```

---

## 🧠 How it works

1. **Kaggle** starts a session with internet and, optionally, a GPU.
2. **`selkies session`** creates its own **Xvfb** and its own session **D-Bus**.
3. **XFCE** configuration is written before the desktop starts.
4. **PulseAudio** creates a `module-null-sink` called `output`, which exposes `output.monitor`.
5. **Selkies** serves the desktop over WebSocket on port `8080`.
6. **cloudflared** publishes that port with an HTTPS Quick Tunnel.
7. The **supervisor** watches `xfwm4`, the panel, the desktop, `xfsettingsd` and Plank.
8. A final check verifies audio, processes, compositing, DPMS, sudo, Firefox and the tunnel.

```mermaid
flowchart LR
    K[Kaggle session] --> X[Xvfb + D-Bus]
    X --> F[XFCE4]
    F --> S[Selkies :8080]
    S --> C[cloudflared]
    C --> B[Your browser]
```

---

## ⚙️ Configuration

| Variable | Values | Description |
|---|---|---|
| `MAQUINA7_TRANSPORT` | `auto`, `websockets`, `webrtc` | Forces the Selkies transport |
| `SELKIES_CLOUDFLARE_TURN_TOKEN_ID` | token | Enables Cloudflare TURN |
| `SELKIES_CLOUDFLARE_TURN_API_TOKEN` | token | Cloudflare TURN API token |

| Setting | Value |
|---|---|
| Selkies port | `8080` |
| Target resolution | `1280x720` |
| Initial FPS | `30` |
| Initial bitrate | `6000 kbps` |
| Password | `/home/AlienOS/.config/selkies/password` |
| State | `/kaggle/working/AlienOS/Configs/state.json` |
| Persistence | `/kaggle/working/AlienOS/persist/` |

---

## 🧯 Troubleshooting

<details>
<summary><strong>The public URL never shows up</strong></summary>

Check that the session has internet enabled and read the cloudflared output in the cell logs. Quick Tunnels can be rate limited; wait a minute and re-run the last cells.
</details>

<details>
<summary><strong>Black screen or empty desktop</strong></summary>

Run `ps aux | grep -E "xfwm4|xfce4-panel|selkies"` and look at the supervisor log. Usually a crashed window manager: restart it with `xfwm4 --replace &`.
</details>

<details>
<summary><strong>No audio</strong></summary>

Check `pactl list short sinks` for `output` and pick `output.monitor` as the source in Selkies. Audio needs the PulseAudio module from the notebook, so re-run that cell if you restarted the session.
</details>

<details>
<summary><strong>Firefox does not install</strong></summary>

apt may fail on the snap stub. The notebook falls back to the official Mozilla tarball in `/opt/firefox`; if that also fails, download it manually and link it in `/usr/local/bin`.
</details>

<details>
<summary><strong>sudo does not work</strong></summary>

Verify `/etc/sudoers.d/90-alienos-nopasswd` exists and is readable. Re-run the sudo cell.
</details>

<details>
<summary><strong>Everything is gone after restarting</strong></summary>

That is Kaggle being ephemeral. Enable **Persistence → Files** before stopping the session and keep data under the paths the notebook links to `/kaggle/working`.
</details>

<details>
<summary><strong>The session keeps disconnecting</strong></summary>

Kaggle stops idle sessions (~20 min). Go back to the notebook tab and interact every few minutes. 12 hours is a hard cap.
</details>

---

## 🔐 Security and Kaggle

- **Never publish** the password, the tunnel URL, Cloudflare tokens, your email, your Kaggle username or screenshots with personal data.
- **Passwordless sudo** is deliberately insecure. Use it only in an ephemeral session without sensitive data.
- The **Quick Tunnel is public** (even if the URL is hard to guess), has no SLA and changes on every run.
- **Clear notebook outputs** before sharing or publishing.
- Do not commit `state.json`, `selkies.env`, `password`, logs, `*.pid`, the `cloudflared` binary or `.ipynb_checkpoints`.
- With **Persistence** on, `/kaggle/working` may hold the Firefox profile (cookies), OpenCode data and personal files. Do not make that notebook public.
- If you ever leak a password or token, **rotate it** and clean the history; a new commit is not enough.
- Read Kaggle's [Acceptable Use Policy](https://www.kaggle.com/aup) and [Terms](https://www.kaggle.com/terms). Do not use this project to serve third parties.

More details in [SECURITY.md](SECURITY.md).

---

## 📄 License and credits

The notebook is released under **MIT** (see [LICENSE](LICENSE)). Third-party components keep their own licenses:

- **Selkies** — MPL 2.0 — https://github.com/selkies-project/selkies
- **cloudflared** — Apache 2.0 — https://github.com/cloudflare/cloudflared
- **XFCE** — GPL/LGPL — https://www.xfce.org/
- **Firefox** — MPL 2.0 — https://www.mozilla.org/firefox/
- **Zen Browser** — MPL 2.0 — https://github.com/zen-browser/desktop
- **PulseAudio** — LGPL — https://www.freedesktop.org/wiki/Software/PulseAudio/
- **Xvfb / X.Org** — MIT/X11 — https://www.x.org/

See also [THIRD_PARTY.md](THIRD_PARTY.md).

Made with 👽 to experiment with remote desktops. Not affiliated with Kaggle, Google, Cloudflare, Mozilla or the projects above.
