# System Monitor App

![System Monitor App full screen: status line with CPU, RAM, disk, network and alert count; CPU and RAM panel with 32 per-core bars, RAM and swap; processes sorted by CPU; three disk and memory alerts; network with down and up rates and interfaces; four mounted disks with read, write, IOPS and busy; firewall; eight systemd services running](assets/system-monitor-app-desktop.png)

System Monitor App is a terminal dashboard for Linux that shows the processor, memory, processes, alerts, network, disks, firewall and systemd services in one window, for anyone who watches a workstation or server from a terminal. An NVIDIA graphics card, temperature sensors with the battery, and the app's own resource use can be switched on as extra panels. The panels sit in two columns, each one refreshes on its own timer, and slow sources (systemctl, iptables or nft, nvidia-smi) are read in a background thread, so the screen never freezes.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python, one process |
| Interface | Textual 8.2.8, Rich 15.0.0 |
| System data | psutil 7.2.2, `/proc` files, `systemctl`, `iptables-save` or `nft`, `ufw`, `nvidia-smi` |
| Configuration | YAML file (PyYAML 6.0.3), created on first start |
| Packaging | Nuitka one-file build for Linux x86_64 |

## Read the whole machine in the status line

The line at the top shows the host name, kernel and architecture, then CPU, RAM and the root file system in percent, the current download and upload rate, the load average, the uptime and the number of alerts. It refreshes every 2 seconds, so a glance is enough before opening any panel.

## Spot a busy core in the CPU & RAM panel

The **CPU & RAM** panel opens with a total CPU bar, the user, system and iowait split, the three load averages, the clock speed and a small history graph. Below it every core gets its own bar, up to 32 cores, with a "+N more cores" line on bigger machines. **RAM** shows used, available, cache and buffers, and **Swap** shows its use or "no swap configured". The panel footer names the processor model and the core count.

Bars use one colour scale across the app: green below the warning threshold, yellow below the critical one and red above. Bars are drawn as full blocks for the used part and dots for the free part, so an empty bar is clear at a glance.

## Find the process behind the load

**Processes** lists PID, name, user, CPU%, memory share and resident size. Click a column header or press **C** or **M** to sort by CPU or memory. The list keeps the top 200 processes and shows 10 rows; the mouse wheel, **Page Up** and **Page Down** scroll it, and **Home** goes back to the top.

## Review alerts as they happen

**Alerts** collects warnings and critical states from the CPU, memory, swap and disk thresholds, newest first, with the age of each one. The same alert repeats at most once a minute, alerts live only in memory, and with nothing wrong the panel says "All clear".

## Watch traffic and connections

**Network** shows the current download and upload rate with a history graph, the totals since boot, the number of established, listening and time-wait connections, and the DNS servers. Each interface gets its link speed and its own rates; virtual interfaces of Docker, bridges, libvirt and Kubernetes networks are hidden and counted in the footer.

## Follow every mounted disk

**Disks** lists every mounted file system once (bind mounts and snap or loop devices are skipped) with a usage bar, used and free space, the file system type and the device. The header line shows read and write rates, IOPS and how busy the disks are. A disk turns yellow at 80% and red at 90%.

## Check the firewall and services

**Firewall** reads the filter table from `iptables-save -c`, or from `nft` when iptables is missing, and shows the chain policies, rule counts and dropped packets, plus the `ufw` status when ufw is installed. Without root it first tries `sudo -n`, which never asks for a password, and otherwise says that access is missing.

**Services** shows the systemd services from the configured list (ssh, cron, rsyslog, journald, logind, timesyncd, dbus, ufw, fail2ban, docker, nginx, apache2, mysql, mariadb and postgresql by default) with their state and uptime. Units that are not installed are hidden and counted.

## Add the GPU, sensors and the app's own cost

Three panels are off by default. **GPU** reads each NVIDIA card through `nvidia-smi` (usage, VRAM, temperature, power draw) and says so when no card or driver is found. **Temperatures & battery** shows up to 10 sensors and the battery charge with plugged-in or on-battery state. **This app usage** shows the dashboard's own CPU, memory and thread count.

## Arrange the panels in Settings

![Settings window over the dashboard: left column with CPU + RAM, Processes (10 rows) and Alerts (6 rows) switched on; right column with Network, Disks, Firewall and Services on and GPU, Temperatures & battery and This app usage off; help line with the keys](assets/system-monitor-app-settings.png)

Press **S** to open **Settings**. Arrow keys select a panel, **Space** switches it on or off, **Left** and **Right** move it to the other column, **U** and **D** change its order, and **+** and **-** set how many rows a list panel shows. Every change is applied at once without a restart; **S** saves the layout, **R** restores the defaults and **Esc** undoes everything since the window opened.

## Configuration file

On first start the program writes `~/.config/system_monitor/config.yaml`. For each panel it holds an **enabled** switch and a refresh **interval** (2 to 15 seconds), the warning and critical thresholds (75 and 90, disks 80 and 90), the row **limit** of list panels and the service list; the `ui` section holds the two columns. A file from an older version is moved to `config.yaml.bak` and a fresh one is written. `--off self,gpu` hides panels for one run without changing the file. The log goes to `system_monitor.log` next to the configuration and rotates at 500 KB.

## Keys

| Key | Action |
|---|---|
| S | Settings |
| C, M | Sort processes by CPU or memory |
| Page Up, Page Down, Home | Scroll the process list |
| Ctrl+P | Textual command palette |
| Q, Ctrl+C | Quit |

## Run the prebuilt binary

This repository holds `system_monitor_app`, a Linux x86_64 executable built with Nuitka from the current code. Download it, make it executable with `chmod +x system_monitor_app` and start it in a terminal; a full-screen terminal shows every panel.

---

Private code: [system-monitor-app](https://github.com/logicencoder/system-monitor-app)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
