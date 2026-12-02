---
description: Execution environment is Raspberry Pi OS (Debian ARM) - use Linux commands and paths, mind the ARM architecture.
---
# Execution environment: Raspberry Pi (Linux)
This environment runs on a **Raspberry Pi with Raspberry Pi OS (Debian-based Linux, ARM)**.
- Always use **Debian/Linux** commands and syntax (bash/zsh): `ls`, `rm`, `mkdir -p`, `apt`, paths with `/`.
- Target the **ARM architecture** (`arm64`/`armhf`): pick ARM-compatible packages, binaries, and container images (`linux/arm64`).
- Linux-style absolute paths (`/home/pi/...`), not `C:\`.
This avoids retries and unnecessary token consumption.
