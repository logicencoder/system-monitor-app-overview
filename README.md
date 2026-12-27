# System Monitor App

![System Monitor App overview tab: status line with CPU, RAM, disk, network, load, uptime and alert count; nine tabs; CPU and RAM panel with a bar for each of 56 cores; processes sorted by CPU; disk, CPU, memory, swap and service alerts; network with interfaces; four mounted disks; services; NVIDIA graphics card; temperature sensors](assets/system-monitor-app-desktop.png)

I did not want seven terminals open just to watch the hardware. I wanted to work more efficiently, so I put everything in one place.

System Monitor App is one window in the terminal, and in it you see the processor, memory, processes, alerts, network, disks, systemd services, an NVIDIA graphics card and temperatures. The first tab has all of it together, and the others go deeper into one area; there are nine and you switch them by number. Each panel refreshes at its own pace. The screen never freezes.

> **About the screenshot:** the names, addresses and alerts in it are invented. The app itself is fully working.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python |
| Interface | Textual, Rich |
| System data | psutil, systemd, NVIDIA tools |
| Configuration | YAML |
| Packaging | Nuitka one-file build for Linux x86_64 |

## Status line

Often one line is enough. At the top you have the host name, kernel and architecture, then how full the CPU, RAM and the root disk are, how fast you are downloading and uploading, the load average, how long the machine has been running and how many alerts there are. It refreshes every 2 seconds.

## Tabs and panels

Under it are the tabs: **Overview**, **Processes**, **CPU & RAM**, **Network**, **Disks**, **Services**, **Alerts**, **GPU** and **Sensors**. **Tab** takes you to the next one. On the overview you walk through the panels with the up arrow, and **Enter** folds the one you do not need, so the others get more room.

## CPU and RAM

A machine can look idle while one core is running flat out. That is why the **CPU & RAM** panel gives every core its own numbered bar, under the total with the split into user, system and iowait, the three load averages, the clock speed and a small history graph. **RAM** shows what is used, available, in cache and in buffers. **Swap** shows how much is used, or "no swap configured". The processor model and the number of cores are at the bottom of the panel.

The colours mean the same everywhere in the app: green is fine, yellow is over the warning limit, red is over the critical one. The used part of a bar is drawn in full blocks and the free part in dots, so you can tell an empty bar at a glance.

## Processes

When something eats the computer, look into **Processes**. You see the PID, name, user, CPU%, share of memory and size in memory. Click a column header or press **C** or **M** to sort by CPU or memory. **V** changes how the names are written, and it helps a lot with Python: instead of ten lines that all say "python" you see which script it is. The list holds the top 200 processes and shows 10 rows at once. You scroll it with the mouse wheel, **Page Up** and **Page Down**, and **Home** takes you back to the top.

## Alerts

**Alerts** tells you what went over a limit, whether CPU, memory, swap or a disk, and which service failed. The newest is on top, with its age. The same alert comes at most once a minute, so it does not flood you. Alerts are kept only in memory, and when nothing is wrong, the panel says "All clear".

## Network

**Network** shows how fast you are downloading and uploading right now, with a history graph, how much it has been since boot, how many connections are established, listening or in time-wait, and which DNS servers you use. Every interface has its address, link speed and its own rates. The virtual ones made by Docker, bridges, libvirt and Kubernetes are hidden, and the bottom line says how many there are.

## Disks

In **Disks** every mounted file system is listed once, without bind mounts, snap and loop devices. You see how full it is, used and free space, the file system type and the device, and how fast each disk is reading and writing. The total is in the header, and what the filters hid is counted at the bottom. A disk turns yellow at 80% and red at 90%.

## Firewall and services

**Firewall** is a panel of the build you can download. It reads the filter table from `iptables-save -c`, or from `nft` when iptables is not there, and shows the policies of the chains, how many rules there are and how many packets were dropped. If you have ufw, you see its `ufw` status too. Without root it tries `sudo -n`, which never asks for a password, and if that does not work, it tells you that access is missing.

**Services** watches the systemd services from a list you can change: by default ssh, cron, rsyslog, journald, logind, timesyncd, dbus, ufw, fail2ban, docker, nginx, apache2, mysql, mariadb and postgresql. You see their state and how long they have been running. Those you do not have installed are hidden and only counted.

## GPU and temperatures

**GPU** asks each NVIDIA card through `nvidia-smi` how busy and how hot it is, and shows the fan, the core and memory clocks, VRAM and the power draw, if the card tells it. **Temperatures & battery** draws the sensors as bars, and on a laptop the battery charge too. And if you want to know what the monitor itself costs you, switch on **This app usage**: it shows its own CPU, memory and number of threads.

## Settings

![Settings window over the dashboard: left column with CPU + RAM, Processes (10 rows) and Alerts (6 rows) switched on; right column with Network, Disks, Firewall and Services on and GPU, Temperatures & battery and This app usage off; help line with the keys](assets/system-monitor-app-settings.png)

Everybody watches something else, so you can put the panels together your way. Press **S** to open **Settings**. Choose a panel with the arrow keys, switch it on or off with **Space**, send it to the other column with **Left** and **Right**, and move it with **U** and **D**. **+** and **-** set how many rows a list has. You see every change at once, without a restart. **S** saves it, **R** brings back the defaults and **Esc** takes back everything since you opened the window.

## Configuration file

If you prefer to edit a file, there is one: the program writes `~/.config/system_monitor/config.yaml` when it first starts. Each panel has its **enabled** switch and a refresh **interval** (2 to 15 seconds). There are the warning and critical limits (75 and 90, for disks 80 and 90), the row **limit** of the lists and the list of services, and the `ui` section holds the two columns. A file from an older version is kept as `config.yaml.bak` and a fresh one is written. With `--off self,gpu` you hide panels just for this one run. The log is in `system_monitor.log` next to the configuration and starts again at 500 KB.

## Keys

| Key | Action |
|---|---|
| Tab | Next tab |
| Up | Move between panels |
| Enter | Collapse or expand a panel |
| S | Settings |
| C, M | Sort processes by CPU or memory |
| V | Change process names |
| Page Up, Page Down, Home | Scroll the process list |
| Ctrl+P | Textual command palette |
| Q, Ctrl+C | Quit |

## Prebuilt binary

You do not have to build anything. In this repository is `system_monitor_app`, a ready program for Linux x86_64 made with Nuitka. It is an older build: one page with the same panels, without the tabs. Download it, make it executable with `chmod +x system_monitor_app` and start it in a terminal. Make the terminal full screen, so that all the panels fit.

---

Private code: [system-monitor-app](https://github.com/logicencoder/system-monitor-app)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
