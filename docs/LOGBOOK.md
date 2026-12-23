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
- “apt upgrade interrupted at the nvidia-l4t-kernel trigger → dpkg --configure -a completed the configuration → system is stable; only tensorrt remains selected (normal behavior on Jetson Nano)”
- USB Wifi always turn off, so i used this command sudo iw dev wlan0 set txpower fixed 2000

**Exploration** : I started the pieeg server and document what i have done and analysis [PiEEG-Server](.docs/Pieeg-server.md)

**Understanding** : To understand the PiEEG what's the relation between the signals and the brain i used the slides from Radboud University "Introduction to EEG, MEG and analysis with the FieldTrip toolbox" by Robert Oostenveld

**What I Learn** : Important step about the project is to understand the brain. So we need to answer to a few questions.

- What kind of signals are generated in the brain ?
We measure the scalp potentials or field associated with post-synaptic potentials in pyramidal neurons.
- How to analyze those signals ? 
1. Oscillations : What is the dominant feature? Classified by frequancy band, [Delta (0.5–4 Hz), Theta (4–8 Hz), Alpha (8–13 Hz), Beta (13–30 Hz), Gamma (30–100 Hz)]. Each band reflects a different regime of synchronized cortical activity. In a resting state, alpha is usually the most visible.
2. Event-related potentials (ERPs) : small, time-locked deflections that appear after a stimulus or an event. They are buried in the ongoing oscillations and only become visible by averaging many trials
3. Event-related desynchronization synchronization (ERD/ERS) : a decrease (ERD) or increase (ERS) of power in alpha/beta bands over the sensorimotor cortex when a person imagines or performs a movement. This is the signature your project will eventually need to detect.
- What the mock actually stimulates
1. alpha rythm as the main component
2. a slow drift
3. white noise
4. blink artefacts (sudden high-amplitude bursts)
- What generates the currents and fields
EEG mainly reflects summed postsynaptic potentials of pyramidal neurons. These form current dipoles that can be radial or tangential relative to the scalp, depending on cortical folding. The currents reach the scalp by volume conduction. The associated magnetic fields are measured by MEG, not EEG
