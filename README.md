# Enterprise-SOC-Incident-Response-Phishing-Triage-Jira-Service-Management

## Cloud-native Security Operations Center (SOC) Incident Response &amp; Phishing Triage system built in Jira Service Management. Features employee threat reporting portals, automated NIST IR playbooks, severity-based SLA timers, and real-time executive SOC dashboards.

---

# Enterprise SOC Incident Response & Phishing Triage Portal (Jira Cloud)

## Overview

This project implements a cloud-native **Security Operations Center (SOC) Incident Response & Threat Triage** platform using **Jira Service Management (JSM)**. Designed around the **NIST SP 800-61 Incident Response Lifecycle**, the system provides employees with a self-service security reporting portal while automating severity classification, SLA timers, Tier-1/Tier-2 analyst checklists, and executive metrics.

In simple terms, this project is a digital emergency services system for a company's cybersecurity team. Instead of employees sending panicked emails or Slack messages when they think they have been hacked, this system gives them a clear place to report it and automatically organizes the rescue mission.
Here is a breakdown of every piece of that description in plain English:

1. The Core Setup

• Cloud-Native: The entire system lives online in the cloud, meaning the security team does not have to buy or maintain physical servers to run it.
• Security Operations Center (SOC): Think of this as the "mission control" room where cybersecurity experts monitor, detect, and fight off cyberattacks.
• Incident Response & Threat Triage: "Incident Response" is the step-by-step plan for handling a security emergency. "Threat Triage" is just like a hospital emergency room—deciding which cyber threats are life-threatening (like a ransomware attack) and which ones are minor (like a basic spam email) so the team fixes the worst ones first.
• Jira Service Management (JSM): This is the actual software tool used to build the system. It is a popular ticketing platform that turns every security report into a trackable "to-do" card.

2. The Blueprint

• NIST SP 800-61 Incident Response Lifecycle: NIST is a government standards agency, and "SP 800-61" is basically the gold-standard instruction manual for handling cyberattacks. Designing the system around it means the project follows official, proven steps: preparing, spotting the attack, containing it, wiping it out, and learning from it afterward.

3. How It Helps Employees & Analysts

• Self-Service Security Reporting Portal: A simple website form where regular employees can easily report suspicious activity (like a weird email or a lost laptop) without needing to know technical jargon.
• Automating Severity Classification: As soon as an employee submits a report, the system automatically grades how dangerous it is (e.g., Low, Medium, High, or Critical) based on their answers.
• SLA Timers (Service Level Agreements): These are built-in countdown clocks. For example, if a threat is marked "Critical," a timer starts to ensure a security analyst responds within 15 minutes.
• Tier-1 / Tier-2 Analyst Checklists: Junior analysts (Tier-1) handle the initial investigation, while senior experts (Tier-2) tackle complex attacks. The system automatically gives each person a customized checklist of steps to follow so nothing gets missed during a stressful emergency.
• Executive Metrics: Simple dashboards and charts for company bosses. Instead of showing confusing technical logs, it shows high-level stats like how many attacks happened this month and how fast the team stopped them.

---

## Step-by-Step Implementation Guide

### Step 1: Create the Dedicated SOC Space (`SOC`)

<img width="1917" height="907" alt="image" src="https://github.com/user-attachments/assets/90334b26-a683-4273-817d-5a6c1df8506e" />

1. In **Jira Service Management**, click **`+` next to Spaces** (or **Create space**).

<img width="1916" height="913" alt="image" src="https://github.com/user-attachments/assets/f0dc6a55-297a-4595-8f9a-ca5a96b80643" />

2. Select the **Basic IT service management** template.

<img width="1901" height="916" alt="image" src="https://github.com/user-attachments/assets/041cbe5d-9867-4a1b-be79-20badddb894a" />

3. Configure the space details:

   * **Name:** `NoLimits SOC & Incident Response`

   * **Key:** `SOC`

   * **Channel access:** `Open`

<img width="1906" height="877" alt="image" src="https://github.com/user-attachments/assets/2b6db4d2-c590-4f7f-92d3-b3a8832e89f2" />

5. Click **Create space**.

<img width="1910" height="896" alt="image" src="https://github.com/user-attachments/assets/34bdb75a-35e3-4f35-9dfd-5b9287cc96f9" />

6. Click **Continue to space**.

---

### Step 2: Configure Custom Threat Intelligence & Triage Fields

<img width="1916" height="897" alt="image" src="https://github.com/user-attachments/assets/8a80119e-3f53-4b4a-9538-913def58c3bc" />

---

<img width="1916" height="892" alt="image" src="https://github.com/user-attachments/assets/afb71453-6c80-4bf7-a996-b86eab74eca0" />

Navigate to **Settings (gear icon) > Work items > Fields > Create new field** and map the following fields to the **`SOC` Incident / Service Request** screens:

1. **`Threat Category`** (`Select List (single choice)`):

  * Click **+** close to **Add option** and type in the list below:
  
   * `Phishing / Suspicious Email`
   * `Credential Compromise / Account Takeover`
   * `Malware / Ransomware Execution`
   * `Suspicious Network / C2 Traffic`
   * `Lost or Stolen Endpoint`
   * `Policy / Firewall Exception`

<img width="1901" height="896" alt="image" src="https://github.com/user-attachments/assets/b1353b69-e073-48e5-ac46-6501392bd0ed" />

  * Click **Create**

<img width="1905" height="896" alt="image" src="https://github.com/user-attachments/assets/8ddb0d6f-cc3c-42cc-bb56-731436228a58" />

3. **`Indicator of Compromise (IoC)`** (`Short text` — stores suspicious sender email, malicious URL, IP address, or SHA-256 file hash).

<img width="1917" height="891" alt="image" src="https://github.com/user-attachments/assets/c2b68a6e-03a2-4439-8ecb-eafbf7c74405" />

4. **`Affected Hostname / Asset ID`** (`Short text` — identifies impacted workstation, server, or user account).

<img width="1917" height="907" alt="image" src="https://github.com/user-attachments/assets/05e79c12-57ee-43d2-b04e-3381af9bf6b4" />

5. **`Containment Status`** (`Select List (single choice)` — `Uncontained`, `Endpoint Isolated`, `Account Disabled`, `Domain/URL Blocked`, `False Positive`).

<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/1ab948a0-5f6a-4e9d-963d-24b9b0fd1c1d" />

6. Now Let's Add All 4 Fields to Your SOC Screens: Click Screens on the left sidebar of the Admin settings page, filter by SOC:

<img width="1912" height="907" alt="image" src="https://github.com/user-attachments/assets/4463089c-0914-4c5b-b0bb-c8f943e19cc7" />

Click each of these four screen links one by one, scroll to the bottom, and use Select Field to add all 4 fields:

1. Row 1: SOC: Jira Service Management: Incident Create Issue Screen (Used when employees report Phishing or Malware incidents).

2. Row 2: SOC: Jira Service Management: Incident View/Edit Screen (Used by SOC analysts when triaging and updating Containment Status on incidents).

3. Row 3: SOC: Jira Service Management: Request Fulfilment Create Issue Screen (Used when staff submit Firewall / URL Allowlist requests).

4. Row 4: SOC: Jira Service Management: Request Fulfilment View/Edit Screen (Used by Security Architects when reviewing and approving allowlist requests).

<img width="1148" height="313" alt="image" src="https://github.com/user-attachments/assets/6f921813-0c52-4b29-b555-02a33ca61201" />

---

### Step 3: Build the Employee Security Reporting Portal

<img width="1917" height="905" alt="image" src="https://github.com/user-attachments/assets/f0d668dc-5fde-49cc-8d9c-a2e0e5837cb8" />

Go to **Space settings > Request management > Request types** and configure three intake forms under a **`Security & Threat Reporting`** portal group:

1. **`Report Phishing or Suspicious Email`** (`[System] Incident`):
   * **Fields:** `Summary` (renamed to *Email Subject*), `Threat Category` (default: `Phishing / Suspicious Email`), `Indicator of Compromise (IoC)` (*Sender Email / Malicious Link*), `Description` (*Additional Context*).
2. **`Report Security Incident or Malware`** (`[System] Incident`):
   * **Fields:** `Summary` (renamed to *Incident Title*), `Threat Category`, `Affected Hostname / Asset ID`, `Indicator of Compromise (IoC)`, `Urgency` (`Critical`, `High`, `Medium`, `Low`).
3. **`Request Firewall / URL Allowlist Exception`** (`[System] Service request with approvals`):
   * **Fields:** `Summary` (renamed to *Business Justification*), `Indicator of Compromise (IoC)` (*Target Domain / IP / Port*), `Approvers` (*Security Architect Sign-Off*).

---

### Step 4: Automate NIST Incident Response Playbooks (Jira Automation)
Navigate to **Space settings > Automation > Create flow** and build two core SecOps automation rules:

#### Rule 1: `SOC Playbook - Critical Threat Escalation & NIST Checklist`
* **Trigger:** `Work item created`
* **Condition:** `Threat Category` is one of `Credential Compromise / Account Takeover` OR `Malware / Ransomware Execution`
* **Action 1 (Auto-Escalate Priority):** Edit work item → Set **Priority** to **`Highest`**.
* **Action 2 (Tag for P1 Triage):** Edit work item → Add label **`P1-Critical-SOC`**.
* **Action 3 (Generate 4-Phase NIST IR Subtasks):** Create sub-tasks under the trigger incident:
  1. `[Phase 1 - Triage] Validate IoCs & Determine Blast Radius`
  2. `[Phase 2 - Containment] Isolate Endpoint / Disable Compromised Account`
  3. `[Phase 3 - Eradication & Recovery] Remove Persistence & Restore Clean Baseline`
  4. `[Phase 4 - Post-Incident] Document Root Cause & Update Detection Rules`

#### Rule 2: `SOC Playbook - Phishing Triage Checklist`
* **Trigger:** `Work item created`
* **Condition:** `Threat Category` equals `Phishing / Suspicious Email`
* **Action 1:** Set **Priority** to **`High`** and add label **`Phishing-Triage`**.
* **Action 2:** Create 3 phishing investigation sub-tasks:
  1. `Inspect Email Headers (SPF / DKIM / DMARC) & Sender Reputation`
  2. `Detonate URL / Attachment in Sandbox & Check Proxy Logs`
  3. `Purge Phishing Email from Mailboxes & Block Malicious Sender/Domain`

---

### Step 5: Configure Severity-Based SOC SLA Timers
Go to **Space settings > SLAs** and configure response and containment targets:
* **Time to First Triage:**
  * `Priority = Highest (P1)`: **15m**
  * `Priority = High (P2)`: **30m**
  * `All remaining issues`: **2h**
* **Time to Containment & Resolution:**
  * `Priority = Highest (P1)`: **1h**
  * `Priority = High (P2)`: **4h**
  * `All remaining issues`: **24h**

---

### Step 6: Build the Live Executive SOC Dashboard
1. Click **Dashboards > Create dashboard** in the top navigation bar and name it **`NoLimits SOC Operations & Threat Metrics`**.
2. Add four visual gadgets filtered to `project = SOC`:
   * **Filter Results:** *Active P1/P2 Security Incidents* (showing Key, Summary, Threat Category, IoC, Priority, and SLA timer).
   * **Pie Chart:** *Incidents by Threat Category* (visualizes top attack vectors such as Phishing vs. Malware).
   * **Two-Dimensional Filter Statistics:** *Analyst Queue by Priority & Containment Status*.
   * **Created vs. Resolved Chart:** *SOC Incident Volume & Resolution Velocity*.
