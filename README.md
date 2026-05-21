# decodelabschecklist
## 📖 Overview
This project implements *Project 4: System Vulnerability Checklist, transitioning system audit practices from a legacy, reactive view to a **Proactive Blue Team Mindset*. Rather than treating security as a static perimeter product, this framework establishes security as a continuous diagnostic process.
The tool actively automates host infrastructure risk assessments by systematically validating access controls, evaluating patching cadences, and identifying high-risk user habits before they can be exploited by an adversary.
## ⚡ Key Features & Requirements Met
The core architecture maps directly to the three pillar requirements outlined in the project specification:
### 1. Weak Password Policy Audit
 * Parses string complexity using regex filters.
 * Evaluates password baseline metrics (length thresholds, uppercase/lowercase distribution, numerical and special character requirements).
### 2. Software Update Status Evaluation
 * Identifies host operating system details dynamically (Windows, Linux, or Darwin/macOS).
 * Simulates baseline compliance verification and highlights outdated local packages or untracked update rings.
### 3. Unsafe User Practices Identification
 * Performs privilege context evaluation to flag scripts running with unnecessary administrative/root execution access.
 * Targets and surface tests high-risk environment storage practices (e.g., exposed flat files containing plain-text configurations or credentials).
## 🛠️ System Architecture: The Blue Team Mindset
Unlike legacy defensive tools that scan single components in a vacuum, this framework applies a continuous evaluation approach:

    [System Initialization] ──> Establishing Host Baseline
               │
               ▼
   ┌──────────────────────────────────────────────────────────┐
   │             Vulnerability Audit Matrix                   │
   ├──────────────────────────────────────────────────────────┤
   │  1. Credential Complexity Verification (Password Audit)  │
   │  2. Host Patch & Upgrade Status Mapping                   │
   │  3. Privilege Levels & Exposed Flat-File Analysis        │
   └──────────────────────────────────────────────────────────┘
               │
               ▼
     [Risk Posture Calculation] ──> Generation of Proactive Defense Report


## 🚀 Getting Started
### Prerequisites
 * *Python 3.8 or higher*
 * No external third-party dependencies are required (built purely using native Python os, sys, platform, and re libraries for maximum portability and lightweight deployment).
### Execution
Clone the script to your local target machine and execute it via the terminal:
bash
python vulnerability_checklist.py


### Sample Usage Interactive Input
text
============================================================
       PROJECT 4: AUDITED SYSTEMS & VULNERABILITY CHECKLIST 
               Framework for Blue Team Defense              
============================================================

Enter a sample user password to test strength (Press Enter to use default test string): Weak123

[SYS_INIT] Establishing baseline... [OK]
[AUTH] Loading Blue Team protocols... [OK]

[*] Auditing Password Strength & Policy...
    [+] Password audit loop finished.

[*] Evaluating Host Operating System & Update Architecture...
    -> Host OS Detected: Linux (6.1.0-preview)
    -> Simulating 'apt-get --just-print upgrade' check...
    [+] Patch tracking evaluation completed.

[*] Identifying Unsafe User Practices & Configurations...
    [✓] Privilege isolation active (Running as standard user context).
    -> Scanning local directory for unencrypted credential dumps...
    [+] Security practice surface mapped.


## 📊 Sample Output Report
Upon completion, the framework runs deduction parameters to generate an actionable Blue Team posture metric:
text
============================================================
                      FINAL SECURITY REPORT                     
============================================================
System Health Posture Score: 75/100 (VULNERABLE)
Total Discovered Vulnerabilities: 2

Detailed Risk Checklist Findings:
  1. [MEDIUM] (Password Policy): Password lacks special characters.
  2. [MEDIUM] (Software Updates): Outdated packages detected. Run 'sudo apt update && sudo apt upgrade'.

============================================================


## 🧠 Core Skills Validated
 * *System Security Basics:* Mapping host permission models and access controls.
 * *Risk Assessment:* Translating technical misconfigurations into quantifiable metrics (Health Posture Scores).
 * *Proactive Defenses:* Designing automated mitigation feedback loops rather than utilizing static defenses.
