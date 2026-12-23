
---
# Ambula Project
## Work plan — Phase 1: simulation on Jetson Nano

**Author:** Hippolyte INTHIVONG
**Date:** 22 December 2026
**Version:** 1.0
**Technical code name:** `ambula`

> **Important warning**
> This document describes a personal research and learning project. It is not a medical device and does not replace medical advice. No test on any person, and in particular on my brother, may be carried out without the supervision of a doctor, a physiotherapist or a rehabilitation professional. The phase described here is exclusively a **computer simulation** phase.

---

## 1. Introduction and project context

### 1.1 Personal context

The project stems from a personal situation: my little brother is paralysed in the lower part of his body. The long-term objective is to explore technologies that can assist or promote the recovery of walking: brain-computer interfaces (BCI), functional electrical stimulation (FES), exoskeletons or motorised orthoses.

### 1.2 Long-term objective

To build, step by step, a solid understanding of neural signals and assistive devices, so as to be able to collaborate usefully with healthcare professionals and, eventually, consider a supervised prototype.

### 1.3 Phase 1 objective

Phase 1 is a **simulation and training** phase. It aims to:

- install and configure the Jetson Nano;
- discover simulated EEG acquisition with PiEEG-server in `--mock` mode;
- learn to process real EEG signals from public datasets;
- train and evaluate a first motor-intention decoding model;
- measure performance and latency on the Jetson Nano;
- document each step.

### 1.4 Phase 1 scope

**Included:** simulation, public datasets, signal processing, machine learning, documentation.

**Excluded:** purchase of EEG hardware, electrical stimulation, exoskeleton, tests on a person, medical diagnosis.

### 1.5 Why start with simulation?

Simulation makes it possible to acquire the fundamental skills without risk and without hardware investment: signal processing, feature extraction, machine learning, deployment on Jetson Nano. It directly prepares the next phase, which may involve an EEG shield such as the JNEEG, only after medical validation.

---

## 2. Tools I will use

### 2.1 Hardware

| Item | Role |
|---|---|
| Jetson Nano | Main computing platform |
| 128 GB Lexar 633x microSD card | Operating system and data |
| Official power supply | Stable power |
| Computer | microSD card preparation, documentation |

### 2.2 Operating system and Python environment

- **Base image:** jetson-nano-jp461-sd-card-image (JetPack 4.6.1, Ubuntu 18.04)
- **Provided natively:** Python 3.6, CUDA, TensorRT and OpenCV.
- **Manual addition:** Python 3.10 compiled from source and installed with make altinstall (/usr/local/bin/python3.10), so as not to replace Python 3.6, on which the NVIDIA tools depend.
- **Working environment:** dedicated Python 3.10 venv (~/ambula/.venv), activated at each session.
- **Note:** in simulation, enabling the SPI bus and GPIOs is **not** necessary. Those steps only concern real acquisition with the JNEEG shield.

### 2.3 Software and libraries

| Tool | Use |
|---|---|
| **PiEEG-server** | Simulated EEG acquisition with --mock, dashboard, recording. To be installed in the Python 3.10 venv. |
| **MNE-Python** | Downloading, visualising and preprocessing EEG datasets. |
| **NumPy / SciPy** | Scientific computing and signal processing |
| **scikit-learn** | Reference classifiers: LDA, random forest, SVM |
| **PyTorch** | Neural networks, CNN, more advanced models. Use the NVIDIA wheels specific to Jetson (Python 3.6 or 3.8); consider a separate Python 3.8 venv for the PyTorch steps. |
| **braindecode** | Library specialised in EEG decoding |
| **Matplotlib / pandas** | Visualisation and data manipulation |
| **Git / GitHub** | Code versioning and documentation |
| **Markdown logbook** | Daily tracking of attempts, errors and results |

### 2.4 Public datasets

- **BCI Competition IV 2a**: reference dataset for motor imagery.
- **EEGBCI**: accessible via MNE-Python, 109 subjects.
- **EEG-DaSh**: library aggregating more than 700 EEG/MEG datasets.

### 2.5 Optional tools to go further

- **Brian 2** and **GeNN**: spiking neural network simulation.
- **TensorRT / ONNX**: inference optimisation on Jetson Nano.

---

## 3. Project steps

### Step 0 — Framing and safety

- Write a framing note: objective, scope, limits.
- Consult a healthcare professional to understand the realistic possibilities and limits.
- Define a clear rule: **no test on a person without medical supervision**.
- Create the Git repository and the logbook.

### Step 1 — Prepare the Jetson Nano

1. Download and flash the jetson-nano-jp461-sd-card-image onto the microSD card.
2. Boot, change the password, update the system.
```bash
sudo apt update && sudo apt upgrade -y
```
3. Increase swap to 4 GB for compilation.

```bash
sudo fallocate -l 4G /mnt/4GB.swap
sudo chmod 600 /mnt/4GB.swap
sudo mkswap /mnt/4GB.swap
sudo swapon /mnt/4GB.swap

# Permanent swap
echo '/mnt/4GB.swap swap swap defaults 0 0' | sudo tee -a /etc/fstab
```

4. Install the compilation dependencies.
```bash
sudo apt install -y build-essential cmake git wget \
  zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev \
  libssl-dev libreadline-dev libffi-dev libsqlite3-dev libbz2-dev
```
5. Compile and install Python 3.10 without touching Python 3.6.
```bash
cd /usr/src
sudo wget https://www.python.org/ftp/python/3.10.4/Python-3.10.4.tar.xz
sudo tar xf Python-3.10.4.tar.xz
cd Python-3.10.4
sudo ./configure
sudo make -j$(nproc)
sudo make altinstall
```
6. Initialise pip and create the project's Python 3.10 venv.
```bash
python3.10 -m ensurepip --upgrade
python3.10 -m venv ~/ambula/.venv
source ~/ambula/.venv/bin/activate
pip install --upgrade pip
```
7. Verify the installation.
```bash
python3.10 -V      # must show Python 3.10.x
python3 -V         # must remain Python 3.6.x
nvcc --version     # CUDA
df -h              # disk space
```

### Step 2 — Install and run PiEEG-server in simulation

```bash
pip install pieeg-server
pieeg-server --mock
```

- Open the dashboard: `http://localhost:1617`.
- Explore the waveforms, the FFT and the Delta, Theta, Alpha, Beta, Gamma bands.
- Try `pieeg-server monitor --mock` and `pieeg-server record session.csv --mock`.
- Record a session and check the CSV file.

### Step 3 — Understand EEG basics

- Study the frequency bands and their meaning.
- Reproduce the classic test: close the eyes and observe the increase in alpha activity.
- Understand artefacts: eye blinks, movements, mains noise.
- Note the observations in the logbook.

### Step 4 — Download a public dataset

With MNE-Python, for example:

```python
import mne
mne.datasets.eegbci.load_data(subject=1, runs=[3, 4, 5, 6], path="./data")
```

- Load the data, check the metadata and the channels.
- Visualise a few trials.
- Document the dataset structure.

### Step 5 — Preprocessing

- Apply a band-pass filter (for example 1–40 Hz).
- Apply a notch filter if necessary (50 Hz in France).
- Epoch the data around events.
- Reject artificial or overly noisy trials.
- Normalise the data.

### Step 6 — Feature extraction

- Compute power per frequency band.
- Try classic approaches: CSP, spatial filters.
- Build a feature matrix per trial.

### Step 7 — First classification model

- Train a simple classifier: LDA, random forest or SVM.
- Binary classification: for example left hand vs right hand, or motor imagery vs rest.
- Evaluate with cross-validation.
- Measure accuracy, Cohen's kappa and the confusion matrix.

### Step 8 — More advanced model

- Try a small CNN or a PyTorch/braindecode model.
- Compare performance with the reference model.
- Watch out for overfitting and data leakage.

### Step 9 — Deployment and measurement on Jetson Nano

- Export the model (TorchScript, ONNX or TensorRT).
- Measure inference latency per trial.
- Measure CPU/GPU usage and, if possible, power consumption.
- Compare the results with real-time targets.

### Step 10 — Documentation and review

- Write a Phase 1 report: method, results, limits.
- Clean up and comment the code.
- Update the README and the logbook.
- Define the criteria for moving on to Phase 2.

### Step 11 — Preparation for Phase 2

- Study the hardware options: JNEEG, OpenGait, OpenExo.
- Identify the missing skills.
- Plan a collaboration with a healthcare professional.
- Do not buy anything or test on a person before validation.

---

## 4. Indicative schedule

| Week | Activity | Deliverable |
|---|---|---|
| 1 | Framing, OS, Python environment | Framing note, operational Jetson |
| 2 | PiEEG-server `--mock` | Dashboard screenshot, recorded CSV |
| 3 | EEG basics, alpha, artefacts | Logbook |
| 4 | Dataset download and exploration | Visualisation notebook |
| 5 | Preprocessing | Preprocessing script |
| 6 | Feature extraction | Feature matrix |
| 7 | Reference classifier | Cross-validation results |
| 8 | Advanced model | Performance comparison |
| 9 | Jetson deployment | Latency measurements |
| 10 | Documentation | Phase 1 report |
| 11–12 | Buffer, revisions, Phase 2 preparation | Phase 2 plan |

---

## 5. Expected deliverables

- Framing note and safety rules.
- Chronological logbook.
- Commented and versioned Python scripts.
- Project README.
- Screenshot of the PiEEG-server dashboard in simulation mode.
- CSV file of a simulated session.
- Visualisation notebook for a public dataset.
- Preprocessing and feature extraction script.
- Results of the reference classifier.
- Latency measurements on Jetson Nano.
- Final Phase 1 report.

---

## 6. Phase 1 success indicators

- The Jetson Nano boots on the chosen OS and the Python environment works.
- PiEEG-server `--mock` displays a simulated EEG stream and records a CSV.
- A public dataset is downloaded, visualised and preprocessed.
- A binary classifier achieves above-chance performance.
- Inference latency is measured on Jetson Nano.
- The whole approach is documented and reproducible.

---

## 7. Risks and precautions

| Risk | Precaution |
|---|---|
| Confusion with a medical device | Remind that the project is experimental and non-medical |
| Premature test on a person | Absolute prohibition without medical supervision |
| Data leakage | Strictly separate training and test sets |
| Overfitting | Cross-validation, simple models first |
| Python/OS incompatibility | Compile Python 3.10 with make altinstall without touching Python 3.6; work in a 3.10 venv |
| Jetson Nano overheating | Ventilation, temperature monitoring |
| Lack of time | Short milestones, logbook, prioritisation |
| PyTorch wheels / Python 3.10 incompatibility | Use a separate Python 3.8 venv for PyTorch, or export to ONNX and run inference with TensorRT |

---

## 8. Ethics and safety

- Do not promise a cure.
- Do not use personal data without consent.
- Prefer public and anonymised datasets.
- Consult healthcare professionals before any step involving a person.
- Consider the project as a learning and collaboration approach, not as a treatment.

---

## 9. Conclusion

Phase 1 of the « Ambula » project consists in acquiring, on Jetson Nano and without EEG hardware, the skills needed for neural signal processing and motor-intention decoding. By starting with simulation and public datasets, the project progresses safely, gradually and in a documented way. This base will eventually make it possible to consider a Phase 2 supervised by healthcare professionals.

---

## Annexes

### A. Useful commands

```bash
# Swap (once, before compilation)
sudo apt install dphys-swapfile
sudo nano /etc/dphys-swapfile   # CONF_SWAPSIZE=4096
sudo reboot

# Python 3.10 compilation (once)
cd /usr/src
sudo wget https://www.python.org/ftp/python/3.10.4/Python-3.10.4.tar.xz
sudo tar xf Python-3.10.4.tar.xz
cd Python-3.10.4
sudo ./configure
sudo make -j$(nproc)
sudo make altinstall

# Project environment
python3.10 -m ensurepip --upgrade
python3.10 -m venv ~/ambula/.venv
source ~/ambula/.venv/bin/activate
pip install --upgrade pip
pip install pieeg-server
pieeg-server --mock
pieeg-server monitor --mock
pieeg-server record session.csv --mock
```

### B. Resources

- PiEEG-server: GitHub repository `pieeg-club/PiEEG-server`
- MNE-Python: `mne.tools`
- BCI Competition IV 2a: reference dataset for motor imagery
- EEG-DaSh: library of public EEG datasets
- OpenGait, OpenExo: open-source projects for the next phase

---
