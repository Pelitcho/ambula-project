## 2026-12-22 — Remote access to the Jetson Nano via PuTTY

**Objective**: set up SSH access from Windows to the Jetson Nano to avoid
plugging in a monitor and keyboard for every session.

**Context**: Jetson Nano connected to the local network, headless setup.

**What I tried**
- Found the Jetson using Harware ID on Windows.
- Connected with PuTTY on port 11520, using the default `jetson` user.
- Disabled password auth in `/etc/ssh/sshd_config` after setting up an
  SSH key pair, to avoid typing the password at every session.

**Next step**
- Step 1 continued: swap, dependencies, Python 3.10 compilation.

## 2026-12-23 — Dive into the project 

**Objective**: Now that the Jetson Nano is prepared. We want to start PiEEG-server and understand the EGG basics (step 2 and 3 of phase 1)

**What I will try to do**
- Starting the project step 1 to 3

**What I encounter**
“apt upgrade interrupted at the nvidia-l4t-kernel trigger → dpkg --configure -a completed the configuration → system is stable; only tensorrt remains selected (normal behavior on Jetson Nano)”