<div align="center">

# 👽 AlienOS

**Un escritorio Linux completo dentro de un notebook de Kaggle.**

**XFCE4 + Firefox + audio + portapapeles + `sudo` sin contraseña, servido desde Kaggle con Selkies y Cloudflare Tunnel.**
Abres el notebook, ejecutas las celdas y entrás desde el navegador.

[![Stars](https://img.shields.io/github/stars/MrAliencito/AlienOS-Kaggle-Notebook?style=flat-square&color=5EEAD4&label=stars)](https://github.com/MrAliencito/AlienOS-Kaggle-Notebook/stargazers)
[![GitHub](https://img.shields.io/badge/GitHub-AlienOS--Kaggle--Notebook-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MrAliencito/AlienOS-Kaggle-Notebook)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Selkies](https://img.shields.io/badge/Selkies-2.2.1-6C4CF1?style=flat-square)
![XFCE](https://img.shields.io/badge/XFCE-4-2284F2?style=flat-square)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Quick%20Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)
![Status](https://img.shields.io/badge/Status-experimental-F59E0B?style=flat-square)

[📸 Capturas](#-capturas) · [🚀 Inicio rápido](#-inicio-rápido-en-kaggle) · [🧯 Problemas](#-solución-de-problemas) · [🔐 Seguridad](#-seguridad-y-kaggle) · [🇬🇧 English](README.en.md)

![Demo de AlienOS: escritorio XFCE, terminal, nvidia-smi y CUDA corriendo dentro de un notebook de Kaggle](docs/media/demo.gif)

</div>

> [!WARNING]
> **Aviso de Kaggle:** este proyecto **no es un VPS gratuito** ni un servicio para terceros. La [Acceptable Use Policy](https://www.kaggle.com/aup) prohíbe el *server farming*, las actividades no relacionadas con ML/data science, las herramientas de circunvención/ofuscación y permitir que otras personas entren como tú. **Usarlo en Kaggle puede provocar la suspensión o el cierre de tu cuenta.**
>
> **Aviso de seguridad:** la URL pública + la contraseña dan acceso al escritorio, y el usuario `AlienOS` tiene `sudo` **sin contraseña**. Cualquiera con esas credenciales puede obtener root dentro del contenedor. No lo uses con datos sensibles ni publiques la contraseña o la URL.

---

## ✨ Qué es AlienOS

AlienOS monta un escritorio **XFCE4** dentro de una sesión de Kaggle, lo sirve con **Selkies** (WebSockets por defecto) y lo publica mediante un **Cloudflare Quick Tunnel**. No sustituye el sistema operativo de Kaggle: usa su userspace Ubuntu-compatible y una sesión aislada.

La idea es simple: abres el notebook en Kaggle, ejecutas las celdas, esperas la URL y entras desde el navegador como si fuera un escritorio Linux remoto.

### Por qué existe esto

Nació de una pregunta simple: **¿qué tan lejos se puede llevar una sesión de Kaggle antes de que deje de parecer un notebook?** La respuesta terminó siendo un escritorio XFCE completo, con audio, portapapeles, navegador y GPU.

Es un experimento de ingeniería, no un producto. Sirve para entender por dentro cómo funcionan los escritorios remotos en el navegador —Xvfb, WebSockets/WebRTC, códecs, túneles— usando hardware que ya tenés.

### Lo que incluye

| Componente | Qué aporta |
|---|---|
| 🖥️ **XFCE4** | Escritorio ligero, panel, Plank y terminal |
| 🎥 **Selkies 2.2.1** | Streaming por WebSocket; WebRTC opcional con TURN |
| 🔊 **PulseAudio** | Audio de salida con `output.monitor` y micrófono en modo `demand` |
| 🦊 **Firefox** | Instalación desde apt y fallback al binario oficial de Mozilla |
| 🧭 **Zen Browser** | Alternativa basada en Firefox como respaldo |
| ⚡ **NVENC / CPU** | H.264 por GPU si está disponible; si no, codificación por CPU |
| 🌐 **Cloudflare Tunnel** | URL HTTPS sin abrir puertos en Kaggle |
| 🔐 **Basic Auth** | Usuario `AlienOS` y contraseña generada en archivo privado |
| 🛡️ **Sudo sin contraseña** | `sudo -i` y lanzador “Terminal (root)” en Plank |
| 🧠 **Supervisor** | Reinicia componentes de XFCE si se caen, en el mismo bus D-Bus |
| 💾 **Persistencia opcional** | Lleva perfiles y datos a `/kaggle/working` para que Kaggle los conserve con **Persistence → Files** |

---

## 📸 Capturas

Capturas reales de una sesión de AlienOS en Kaggle. La URL del túnel y los datos sensibles están ocultos o recortados.

| Login de Selkies | Firefox en el escritorio |
|---|---|
| ![Login de Selkies con la URL difuminada](docs/screenshots/06-login.png) | ![Firefox con test de velocidad](docs/screenshots/01-firefox.png) |
| **Login (URL difuminada)** | **Firefox + test de velocidad** |

| Diagnóstico de hardware | GPU NVIDIA T4 |
|---|---|
| ![Terminal con informe de hardware](docs/screenshots/02-terminal.png) | ![nvidia-smi con dos Tesla T4](docs/screenshots/03-nvidia-smi.png) |
| **SO, CPU y RAM** | **Dos Tesla T4** |

| CUDA y PyTorch | Sesión de Kaggle |
|---|---|
| ![CUDA y PyTorch disponibles](docs/screenshots/04-cuda-pytorch.png) | ![Sesión de Kaggle con GPU T4 x2](docs/screenshots/05-kaggle-session.png) |
| **CUDA 13 y PyTorch** | **Sesión T4 x2** |

---

## 🚀 Inicio rápido en Kaggle

> La primera ejecución tarda: instala XFCE, Firefox, Zen, Selkies y cloudflared. Ten paciencia y no cierres la pestaña.

### 1. Crea y verifica tu cuenta

1. Entra en [kaggle.com](https://www.kaggle.com/) y crea la cuenta con **Google**.
2. Ve a tu **perfil**.
3. Pulsa **Verify account** y verifica con el código que llega a tu teléfono.

### 2. Crea el notebook

1. Pulsa **Create → New Notebook**.
2. En el menú del notebook, entra en **File → Upload Notebook**.
3. Selecciona **`AlienOS_Kaggle_Desktop.ipynb`**.
4. Pulsa **Import**.

### 3. Activa Persistence (recomendado)

Antes de encender la sesión, abre **Notebook options / Settings** y en **Persistence** elige **Files** (o **Variables & Files**).

Esto hace que `/kaggle/working` se conserve entre sesiones interactivas. El notebook mueve ahí Desktop, Documents, Downloads, Firefox, OpenCode y configuraciones.

### 4. Enciende la sesión

1. Pulsa **Start Session**.
2. Si hay cola, espera tu turno.
3. Cuando arranque, verás la especificación de la sesión: CPU, RAM, GPU y disco.

<img src="docs/screenshots/05-kaggle-session.png" alt="Sesión de Kaggle con GPU T4 x2" width="460">

> Recomendado: **GPU T4 x2**. También funciona sin GPU, pero con menos rendimiento.

### 5. Ejecuta todo

1. Pulsa **Run All**.
2. Espera a que terminen todas las celdas.
3. La primera vez puede tardar bastante por las instalaciones.

### 6. Abre el escritorio

Al final de la ejecución, en la salida de la celda 14/16, aparece una URL con este formato:

```text
https://<subdominio>.trycloudflare.com
```

Cópiala y ábrela en otra pestaña del navegador.

- **Usuario:** `AlienOS`
- **Contraseña:** se obtiene en el siguiente paso.

### 7. Obtén la contraseña

En una celda nueva del notebook de Kaggle, ejecuta:

```python
print(open("/home/AlienOS/.config/selkies/password").read().strip())
```

También puedes verla desde una terminal dentro del escritorio:

```bash
cat ~/.config/selkies/password
```

Copia la contraseña, pégala en el login y entra.

> No publiques esa contraseña ni la URL del túnel. Si compartes una captura, tapa ambas cosas.

### 8. Listo

Ya tienes el escritorio con Firefox, terminal, Plank y panel. Para root:

```bash
sudo -i
```

O usa el lanzador **Terminal (root)** de Plank.

---

## 🔑 Credenciales

| Dato | Cómo obtenerlo |
|---|---|
| 🌐 URL | Salida de la celda 14/16 |
| 👤 Usuario | `AlienOS` |
| 🔐 Contraseña | `print(open("/home/AlienOS/.config/selkies/password").read().strip())` |
| 🛡️ Root | `sudo -i` o **Terminal (root)** |
| 📁 Archivo de contraseña | `/home/AlienOS/.config/selkies/password` |

La contraseña se genera en la **celda 11** y se guarda con permisos `0600`. No se imprime en el panel final.

---

## 🛡️ Sudo sin contraseña

El usuario `AlienOS` puede ejecutar:

```bash
sudo -i
sudo apt update
sudo <comando>
```

Sin escribir contraseña, mediante:

```text
/etc/sudoers.d/90-alienos-nopasswd
```

> ⚠️ Esto da root dentro del contenedor a cualquiera que entre al escritorio. Es cómodo para una sesión efímera de Kaggle, pero no es seguro para producción. Si no lo necesitas, elimina ese archivo o cambia `NOPASSWD:ALL` por una política más restrictiva.

---

## 💾 Persistencia entre sesiones

Kaggle es **efímero** por diseño: al cerrar la sesión se destruye el contenedor. Kaggle ofrece una opción oficial de **Persistence** para sesiones interactivas; el notebook prepara las carpetas para aprovecharla.

### Actívala antes de que se cierre la sesión

En el editor de Kaggle:

**Notebook options / Settings → Persistence → Files** (o **Variables & Files**).

- **Files**: conserva `/kaggle/working`.
- **Variables & Files**: además guarda variables de Python.
- Debe estar activada **antes** de que la sesión se detenga.
- Es **best-effort**: si la sesión crashea, puede perderse igual.
- Solo aplica a sesiones interactivas, no a `Save & Run All`.

### Qué se conserva con este notebook

El notebook enlaza estas rutas a `/kaggle/working/AlienOS/persist/`:

| Ruta | Contenido |
|---|---|
| `~/Desktop`, `~/Documents`, `~/Downloads`, `~/Projects` | Archivos del escritorio |
| `~/.mozilla` | Perfil de Firefox (marcadores, cookies, sesión) |
| `~/.local` | Binarios, lanzadores y datos de usuario, incluido OpenCode |
| `~/.opencode` y `~/opencode` | Instalación/proyecto de OpenCode, si usas esas rutas |
| `~/.config/opencode` | Configuración de OpenCode |
| `~/.config/xfce4`, `~/.config/plank`, `~/.config/autostart` | Ajustes de XFCE, Plank y autostart |
| `~/Aplicaciones` | Apps instaladas, como RPCS3 |
| `~/.config/rpcs3` | Configuración, firmware y saves de RPCS3 |
| `~/.cache/rpcs3` | Caché PPU de RPCS3 (evita recompilar) |

Para RPCS3: dejá el AppImage en `~/Aplicaciones`, el firmware/config en `~/.config/rpcs3` y la caché en `~/.cache/rpcs3`. Con **Persistence → Files** sobreviven al reinicio, aunque la primera compilación de módulos PPU puede tardar varios minutos.

### Qué NO se conserva

- **Paquetes del sistema** instalados con `apt` (XFCE, Selkies, Firefox, cloudflared): cada sesión los vuelve a instalar.
- `/tmp`, `/kaggle/temp`, procesos y memoria.
- El home fuera de las rutas enlazadas.
- La contraseña de Selkies (`~/.config/selkies`) queda efímera a propósito.
- El límite es **20 GB** en `/kaggle/working`.

### Límites de sesión

- **12 horas** máximo para CPU/GPU; **9 horas** para TPU. No se puede extender.
- La sesión interactiva se detiene tras **~20 minutos de inactividad** (la documentación de GPU menciona hasta 60 min en algunos casos).
- Si ves el aviso **“Are you still there?”**, pulsa para continuar.
- Mantén la pestaña de Kaggle activa y ejecuta algo cada pocos minutos si necesitas que no se detenga por inactividad.
- Usar el escritorio en otra pestaña **no cuenta** como actividad para Kaggle: vuelve a la pestaña del notebook cada pocos minutos.
- No hay forma oficial de evitar el máximo de 12 h ni de convertir Kaggle en un servidor permanente.

### Google y Firefox

El perfil de Firefox se conserva, así que las cookies pueden sobrevivir. Aun así, **Google puede pedirte verificar de nuevo** porque la sesión de Kaggle cambia de IP/entorno. No guardes tu contraseña de Google en el notebook.

Para reducir riesgo de perfil corrupto, cierra Firefox antes de detener la sesión.

### OpenCode

Si instalaste OpenCode en `~/.local`, `~/.opencode` o `~/opencode`, debería persistir. Si lo instalaste en otra ruta, muévelo a una de esas o reinstálalo cada sesión.

### Si necesitas persistencia real

Kaggle no es un VPS. Para un escritorio persistente de verdad usa una máquina virtual, un VPS o un workspace que permita almacenamiento permanente. En Kaggle, lo máximo es **Persistence + Save Version** y aceptar que las instalaciones se repiten.

---

## 🦊 Firefox y Zen

La celda 6 intenta Firefox de dos formas:

1. `apt-get install firefox`.
2. Si Ubuntu 24.04 instala el stub de snap o falla, descarga el **binario oficial de Mozilla** en `/opt/firefox` y lo enlaza en `/usr/local/bin/firefox`.

Después crea el lanzador, lo añade a Plank y lo marca como navegador predeterminado. **Zen Browser** queda como alternativa.

Si el navegador predeterminado no cambia:

```bash
xdg-settings set default-web-browser firefox.desktop
```

---

## 🧠 Cómo funciona

1. **Kaggle** inicia una sesión con Internet y, opcionalmente, GPU.
2. **`selkies session`** crea su propio **Xvfb** y su propio bus **D-Bus** de sesión.
3. Se escribe la configuración de **XFCE** antes de arrancar el escritorio.
4. **PulseAudio** crea un `module-null-sink` llamado `output`, que expone `output.monitor`.
5. **Selkies** sirve el escritorio por WebSocket en el puerto `8080`.
6. **cloudflared** publica ese puerto con un Quick Tunnel HTTPS.
7. El **supervisor** vigila `xfwm4`, panel, escritorio, `xfsettingsd` y Plank.
8. La verificación final comprueba audio, procesos, compositing, DPMS, sudo, Firefox y túnel.

---

## ⚙️ Configuración

| Variable | Valores | Descripción |
|---|---|---|
| `MAQUINA7_TRANSPORT` | `auto`, `websockets`, `webrtc` | Fuerza el transporte de Selkies |
| `SELKIES_CLOUDFLARE_TURN_TOKEN_ID` | token | Activa Cloudflare TURN |
| `SELKIES_CLOUDFLARE_TURN_API_TOKEN` | token | Token de API de Cloudflare TURN |

| Ajuste | Valor |
|---|---|
| Puerto de Selkies | `8080` |
| Resolución objetivo | `1280x720` |
| FPS inicial | `30` |
| Bitrate inicial | `6000 kbps` |
| Contraseña | `/home/AlienOS/.config/selkies/password` |
| Estado | `/kaggle/working/AlienOS/Configs/state.json` |
| Persistencia | `/kaggle/working/AlienOS/persist/` |

---

## 🧯 Solución de problemas

<details>
<summary><strong>No aparece la URL pública</strong></summary>

- Comprueba que **Internet** está activado en Kaggle.
- Revisa `/kaggle/working/AlienOS/Logs/cloudflared.log`.
- Los Quick Tunnels pueden fallar por rate limit o bloqueo de red.
- Vuelve a ejecutar la celda 14.

</details>

<details>
<summary><strong>Pantalla negra o escritorio vacío</strong></summary>

- Revisa `/kaggle/working/AlienOS/Logs/selkies.log` y `supervisor.log`.
- Comprueba que `Xvfb`, `xauth` y `xset` están instalados (celda 6).
- Ejecuta la celda 15 para ver qué comprobación falla.
- Reinicia la sesión de Kaggle y ejecuta de nuevo en orden.

</details>

<details>
<summary><strong>No hay audio</strong></summary>

- Verifica que PulseAudio expone `output.monitor`:

```bash
pactl list short sources
```

- Revisa `Logs/pulseaudio.log`.
- La celda 13 crea el `module-null-sink` llamado `output`.

</details>

<details>
<summary><strong>Firefox no se instala</strong></summary>

- Mira el log de la celda 6.
- Si apt instala el stub de snap, el notebook intenta el binario oficial de Mozilla.
- Comprueba `firefox --version` y `/opt/firefox/firefox`.
- Si falla, Zen Browser queda como respaldo.

</details>

<details>
<summary><strong>sudo no funciona</strong></summary>

- Comprueba que existe `/etc/sudoers.d/90-alienos-nopasswd`.
- Valida con:

```bash
sudo visudo -cf /etc/sudoers.d/90-alienos-nopasswd
```

- Revisa la salida de las celdas 6 y 15.

</details>

<details>
<summary><strong>Se borra todo al reiniciar la sesión</strong></summary>

- Activa **Notebook options → Persistence → Files** antes de que se cierre la sesión.
- Sin Persistence, `/kaggle/working` también se pierde.
- Los paquetes de `apt` siempre se reinstalan; eso es normal.
- Firefox/OpenCode solo persisten si están en las rutas enlazadas (`~/.mozilla`, `~/.local`, `~/.opencode`, etc.).
- El límite de `/kaggle/working` es de 20 GB.

</details>

<details>
<summary><strong>La sesión se corta</strong></summary>

- Kaggle tiene límites de tiempo y puede cerrar la sesión por inactividad.
- El Quick Tunnel y el escritorio mueren al terminar la sesión.
- `/kaggle/working` no es almacenamiento permanente sin Persistence.

</details>

---

## 🔐 Seguridad y Kaggle

- **No publiques** la contraseña, la URL del túnel, tokens de Cloudflare, tu correo, tu usuario de Kaggle ni capturas con datos personales.
- El **sudo sin contraseña** es deliberadamente inseguro. Úsalo solo en una sesión efímera y sin datos sensibles.
- El **Quick Tunnel es público** (aunque la URL sea difícil de adivinar), no tiene SLA y cambia en cada ejecución.
- **Limpia los outputs** del notebook antes de compartirlo o publicarlo.
- No subas `state.json`, `selkies.env`, `password`, logs, `*.pid`, el binario `cloudflared` ni `.ipynb_checkpoints`.
- Si activas **Persistence**, `/kaggle/working` puede contener el perfil de Firefox (cookies), datos de OpenCode y archivos personales. No hagas público ese notebook ni compartas su output.
- Si alguna vez publicas una contraseña o un token, **rótalos** y borra el historial; no basta con un commit nuevo.
- Revisa la [Acceptable Use Policy](https://www.kaggle.com/aup) y los [Terms](https://www.kaggle.com/terms) de Kaggle. No uses este proyecto para ofrecer servicios a terceros.

Más detalles en [SECURITY.md](SECURITY.md).

---

## ⭐ Si te sirvió

Si este experimento te ahorró tiempo o te dio ideas, dejá una estrella en el repo: es lo que hace que más gente lo encuentre y lo pruebe.

[![Star this repo](https://img.shields.io/badge/⭐_Dejar_una_estrella-181717?style=for-the-badge&logo=github)](https://github.com/MrAliencito/AlienOS-Kaggle-Notebook)

¿Encontraste un bug o algo que no arranca? Abrí un [issue](https://github.com/MrAliencito/AlienOS-Kaggle-Notebook/issues) con el log de la celda que falló.

---

## 📄 Licencia y créditos

El notebook se publica bajo **MIT** (ver [LICENSE](LICENSE)). Los componentes de terceros mantienen sus licencias:

- **Selkies** — MPL 2.0 — https://github.com/selkies-project/selkies
- **cloudflared** — Apache 2.0 — https://github.com/cloudflare/cloudflared
- **XFCE** — GPL/LGPL — https://www.xfce.org/
- **Firefox** — MPL 2.0 — https://www.mozilla.org/firefox/
- **Zen Browser** — MPL 2.0 — https://github.com/zen-browser/desktop
- **PulseAudio** — LGPL — https://www.freedesktop.org/wiki/Software/PulseAudio/
- **Xvfb / X.Org** — MIT/X11 — https://www.x.org/

Ver también [THIRD_PARTY.md](THIRD_PARTY.md).

<div align="center">

Hecho con 👽 para experimentar con escritorios remotos.
No está afiliado a Kaggle, Google, Cloudflare, Mozilla ni a los proyectos mencionados.

</div>
