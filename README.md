# 🛡️ RansomShield
**Zero-Trust, Behavior-Based Ransomware Defense & Auto-Remediation System**

RansomShield is a behavioural ransomware monitor aimed at critical infrastructure like healthcare. Instead of relying on signature-based antivirus, it watches file writes, scores them by Shannon entropy, trips on canary files, quarantines the writing process and rolls the affected directory back from a snapshot.

> **Read this before quoting it.** The attack in the demo is **synthetic**: the
> "hospital network" is generated sample data and the attack is launched by this
> project's own simulator, not by real malware. Detection latency, recovery times
> and any "zero-day" claim are therefore **design properties, not measured
> results**. There is no evaluation against a malware corpus here. See
> [What is verified](#what-is-verified-and-what-is-not).

---

## ⚡ Core Features

*   **Real-Time Entropy Monitoring:** Calculates Shannon entropy over file writes. Encrypted content sits near 8.0 bits/byte, so a sustained jump is a usable signal — with the caveat that compressed and already-encrypted files also score high, which is why the threshold needs tuning per environment.
*   **Canary Decoy System:** Deploys invisible "decoy" files in sensitive directories. If a malicious process touches a decoy, the system trips a silent alarm before real patient data is compromised.
*   **Automated Process Quarantine:** Traces malicious file operations directly back to the offending Process ID (PID) and forcefully isolates/suspends the process at the OS level in milliseconds.
*   **Cryptographic Snapshot & Auto-Rollback:** Maintains lightweight, continuous cryptographic snapshots of critical directories. Upon attack detection, RansomShield instantly self-heals by rolling back any encrypted files to their exact pre-attack state.
*   **Nationwide Threat Propagation Map:** A dynamic, geospatial UI visualizing the spread of an attack across a simulated hospital network, demonstrating real-time isolation and recovery at scale.
*   **Automated Incident Reporting:** Automatically compiles deep telemetry data (attack vectors, entropy scores, quarantine success) into professional, forensic PDF reports.

## What is verified, and what is not

| Claim | Status |
| --- | --- |
| Entropy-based detection of a mass-encryption burst | **Demonstrated** against this repo's own simulator |
| Canary-file trigger | **Demonstrated**, same simulated attack |
| Process quarantine by PID | **Demonstrated** locally via `psutil` |
| Snapshot and rollback of a protected directory | **Demonstrated** on the sample directory |
| Detection of real, unknown ransomware strains | **Not tested** — no malware corpus, no sandbox run |
| Sub-millisecond or "instant" response | **Not measured** — no latency benchmark is recorded in this repository |
| Nationwide propagation map | **Simulated** visualisation of a fictional hospital network |

Three unit tests exist (`backend/test_snapshot.py`, `test_ransom_note.py`,
`test_network_sim.py`); run them with `pytest backend`. They cover the snapshot,
note and network-simulation helpers — **not** the detector's accuracy.

## Limitations

- **Synthetic attack only.** The demo encrypts files with this project's own code;
  real ransomware behaves differently (intermittent writes, partial encryption,
  anti-forensics).
- **Entropy is a blunt instrument.** Backups, archives, video and pre-encrypted
  files legitimately look random. Production use needs per-directory baselines.
- **Rollback assumes the snapshot is intact.** If the snapshot directory is on the
  same volume and is itself encrypted, recovery fails.
- **Desktop scope.** No kernel driver, no EDR integration; quarantine is
  process-level suspension, which a determined attacker can work around.
- **No measured false-positive rate.** Canary files reduce noise; they do not
  eliminate it.

## 🛠️ Technology Stack

*   **Frontend UI:** React, Vite, Recharts, `react-simple-maps` (Geospatial Threat Map)
*   **Backend Engine:** Python, FastAPI (WebSockets for real-time telemetry)
*   **Forensic Engine:** `watchdog` (File monitoring), `reportlab` (Automated PDF Generation)
*   **Design System:** Custom Dark-mode Cyber-Intelligence Theme (Lucide Icons)

## 🚀 How to Run Locally

### 1. Start the Python Backend
Ensure you have Python installed. Navigate to the root directory and set up a virtual environment.
```bash
python -m venv .venv
# Activate the environment
# Windows:
.venv\Scripts\activate
# Mac/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the server
python -m uvicorn main:app --port 8000 --app-dir backend
```

### 2. Start the React Frontend
Open a new terminal window.
```bash
cd frontend
npm install
npm start
```
The dashboard will open automatically at `http://localhost:3000`.

## 🖥️ Using the Dashboard

1.  **Overview Dashboard:** Watch real-time file entropy telemetry and monitor the overall health of the protected directories.
2.  **Live Demo Mode:** Click the **Start Live Demo** button to simulate a live ransomware attack. You will visually see:
    *   Dummy patient data being corrupted.
    *   The Threat Propagation map tracking the spread across regional hospitals.
    *   The system intercepting the attack, quarantining nodes (Orange), and automatically recovering the data (Blue).
3.  **Generate Report:** Click **Generate Incident Report** to compile a professional post-mortem PDF containing forensic data and the geospatial map.

## ⚠️ Disclaimer
This project is an advanced simulation and proof-of-concept for educational and demonstration purposes. It is designed to illustrate modern concepts in behavioral threat detection and automated remediation.
"# decentralized-app" 
