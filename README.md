# 🚀 WELDER AI ECOSYSTEM — Industrial AI Platform for Welding, CAD & QA/QC Documentation


🟢 **`STATUS: PRODUCTION READY`** &nbsp;|&nbsp; ⚡ **`SPEEDUP: 250x FASTER (7 MIN VS 4 DAYS)`** &nbsp;|&nbsp; 🧠 **`AI CORE: QWEN3 / QWEN2.5-VL`** &nbsp;|&nbsp; 📐 **`CAD: nanoCAD 26 API`** &nbsp;|&nbsp; ⚙️ **`ORCHESTRATOR: n8n + PYTHON`** &nbsp;|&nbsp; 🔒 **`SECURITY: 100% AIR-GAPPED OFFLINE`**


> **An autonomous local multi-agent AI ecosystem designed for automated weld joint marking in CAD, welding procedure specification (WPS/PQR) auditing, automated QA/QC turnover package compilation, and mobile workflow control.**

---

## ⚡ Industrial Impact: Before vs. After

| Engineering Task | Manual QA/QC Engineering | WELDER AI ECOSYSTEM |
| :--- | :---: | :---: |
| **Isometric Piping Weld Marking** | 3–4 business days (24–32 hours) | **7 minutes 20 seconds** |
| **Weld Logs & Pipe Diameter Summaries** | Manual counting & data entry | **Instant automated export (CSV / Excel)** |
| **Log Auditing & WPS/PQR Matching** | Manual cross-checking against tables | **Automated AI audit & log compilation** |
| **Data Security & Confidentiality** | — | **100% On-Premise / Air-Gapped (No Cloud)** |

---

## 🎬 Live CAD Autopilot Demonstration

*(Time-lapse recording of automated weld joint detection and callout placement on a complex piping isometric in nanoCAD 26)*

![Live CAD Demonstration](demo.gif)

---

## 🖥️ Graphical Control Consoles

### 1. Weld Joint Marking Console
![Weld Joint Marking Console](Joint%20Marking%20Control%20Panel.png)

| UI Control | System Function |
| :--- | :--- |
| **1. Launch nanoCAD 26** | Initializes the CAD environment and loads the active DWG drawing |
| **2. Start Bridge Server** | Launches the local Python-to-CAD API bridge gateway |
| **3. Start Worker LLM (Qwen3, Port 8080)** | Spins up the local inference server for real-time AI processing |
| **4. Auto-Mark Weld Joints** | Detects piping nodes, assigns sequential joint IDs, and places callouts |
| **5. Save Marked Copy (_STYKI.dwg)** | Exports the annotated drawing to a new DWG file without overwriting originals |
| **6. Open Output Folder** | Opens the directory containing generated DWG files and weld schedules |
| **Custom Drawing Prompt (No-Code)** | Executes custom geometry and annotation commands via natural language |

### 2. Agent Control Console (QA/QC Documentation Pipeline)
![Agent Control Console](Agent%20Control%20Console.png)
![Live Welding Log Automation](welding_log_demo.gif)
| UI Control | System Function |
| :--- | :--- |
| **1. Assemble PTO Log (Input -> Assembled)** | Parses raw field data and generates structured primary weld registers |
| **2. Audit & Auto-Heal Log (Assembled -> Fixed)** | Detects duplicate joints, tolerance mismatches, and auto-corrects log anomalies |
| **3. Embed UT / NDT Results (Fixed -> Final)** | Integrates Ultrasonic (UT) and Non-Destructive Testing (NDT) inspection reports |
| **4. Merge & Compile Logs (to Final)** | Compiles multi-sheet logs into a unified project turnover package |
| **5. WPS/WSP Bot (QC Tech Cards)** | Automatically matches and validates approved Welding Procedure Specifications |

---

## 🏆 Engineering Background & AI Credentials

* **Senior Welding & Construction Lead (Level III)** — 18+ years of hands-on leadership in welding engineering, QA/QC management, and turnover documentation delivery across flagship global energy, nuclear, and oil & gas megaprojects:
  * **Akkuyu Nuclear Power Plant (Turkey):** Led installation of critical process equipment and piping systems; delivered key project milestones inspected during official site visits by Rosatom Director General A. Likhachev and Turkish Minister of Energy A. Bayraktar.
  * **Sakhalin-2 LNG & Oil Project (Shell / Mitsubishi / Sakhalin Energy):** Construction Superintendent on high-complexity international oil & gas infrastructure.
  * **ESPO "Russia – China" Crude Oil Pipeline (Skovorodino – Mohe) & Transneft:** Directed plate-by-plate erection of large-scale storage tanks (up to 20,000 m³); personally presented construction schedules and technical progress on-site to the First Vice President of Transneft.
  * **NOVATEK Gas Condensate Fractionation & Transshipment Complex (Ust-Luga) & Atomstroyexport / Enel OGK-5 (CCGT-410 MW):** Managed installation of ultra-large diameter pipelines (up to DN 3000 mm) and high-pressure power systems commissioned at the presidential level.
  * Extensive compliance expertise aligned with **ASME Section IX / B31.3**, **AWS D1.1**, and **NAKS Level III** (Pressure Vessels, Boilers, Oil & Gas Chemical Equipment, Structural Steel, and Industrial Safety).
* **NVIDIA Academy Certified (AI & GenAI Practice)** — Verified qualification in Artificial Intelligence, Large Language Models, and industrial AI deployment.

![NVIDIA Certificate](cert_nvidia.png)

