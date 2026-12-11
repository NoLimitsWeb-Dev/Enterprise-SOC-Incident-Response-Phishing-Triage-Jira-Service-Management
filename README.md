# Enterprise-SOC-Incident-Response-Phishing-Triage-Jira-Service-Management

## Cloud-native Security Operations Center (SOC) Incident Response &amp; Phishing Triage system built in Jira Service Management. Features employee threat reporting portals, automated NIST IR playbooks, severity-based SLA timers, and real-time executive SOC dashboards.

---

## Enterprise SOC Incident Response & Phishing Triage Portal (Jira Cloud)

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

Go to **Space settings > Request management > Request types** . Once the Request types page opens, 

1. Click the purple underlined portal groups link.

<img width="1916" height="913" alt="image" src="https://github.com/user-attachments/assets/e3a2ace0-c428-44cf-9133-44ab28ae36b6" />

2. Add a new group named Security & Threat Reporting and save it.

<img width="1916" height="905" alt="image" src="https://github.com/user-attachments/assets/3634de1a-7514-4865-84e4-07e4ddaac72a" />

3. Click the Create portal group button.

3. Type Security & Threat Reporting as the group name

<img width="1896" height="903" alt="image" src="https://github.com/user-attachments/assets/a52c9dbe-032b-4db5-ad5b-7bc1212176a8" />

4. Add a Temporary Form: Click the blue + Add request form link right inside your Security & Threat Reporting box, pick any existing form from the list (like   Report a system problem), and add it.

<img width="1895" height="900" alt="image" src="https://github.com/user-attachments/assets/e66c22ad-06d1-4a34-8dac-8b6774e6e12a" />

5. Click Save (or Create).

---

### Create Your 3 Custom SOC Forms: 

1. Click Request management > Request types, click Create request type > Create blank

<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/71542a4c-8453-4baf-8af3-76de1c627873" />

2. Let's Assign the three custom security forms:

Let's Enter these values on the left side of your screen:
• Name: Report Phishing or Suspicious Email
• Description: Report suspicious emails, malicious links, or phishing attempts to the SOC team.
• Portal group: Select Security & Threat Reporting.
• Work type: Change to [System] Incident.

<img width="1907" height="912" alt="image" src="https://github.com/user-attachments/assets/df36dbcf-13ff-4ade-9a20-8f4c2cbfa57f" />

3. Click the blue Add to space button.

---

<img width="1915" height="911" alt="image" src="https://github.com/user-attachments/assets/490fcba4-f3e4-4b3c-8e28-d9337098913f" />

### Step 1: Configure Form 1 (Report Phishing or Suspicious Email)

1. Rename Summary: Click on Summary in the center panel, change its Display name to Email Subject.

2. Add Threat Category: In the right-hand Fields search box (Type to search all fields), type Threat Category, drag it onto the center form below Email Subject, click it, and check Required.

3. Add Indicator of Compromise (IoC): Search for Indicator of Compromise (IoC) on the right, drag it onto the form, change its Display name to Sender Email / Malicious Link, and check Required.

4. Add Description: Search for Description on the right and drag it onto the form so employees can paste email headers or extra context.

<img width="1917" height="908" alt="image" src="https://github.com/user-attachments/assets/43ac9709-7802-41e1-a6c1-d68f6bce8525" />

5. Click the blue Save changes button.

---

### Step 2: Create Forms 2 and 3 in Security & Threat Reporting

Click <- Back to request types at the top-left of the form area and click Create request type > Create blank twice more:

### Form 2: Report Security Incident or Malware

1. Initial Setup Screen (Create request type > Create blank)

• Name: Report Security Incident or Malware
• Description: Report endpoint malware, ransomware alerts, unauthorized access, or lost company devices to the SOC.
• Portal group: Security & Threat Reporting
• Work type: [System] Incident

<img width="1917" height="907" alt="image" src="https://github.com/user-attachments/assets/21498c68-aa8c-4bfa-b255-a4b427d2f3bc" />

• Click Add to space.

2. Form Fields Layout (Request form tab)

Let's Drag these following fields from the right-hand panel onto the center form in this order:
1. Summary (Already on the form) → Click it, set Display name to Incident Title, keep Required checked.
2. Threat Category → Drag onto form, check Required.
3. Affected Hostname / Asset ID → Drag onto form, check Required.
4. Indicator of Compromise (IoC) → Drag onto form, set Display name to Suspicious File Hash, IP, or URL, leave Required unchecked (optional).
5. Urgency → Drag onto form, check Required.
6. Description → Drag onto form, leave Required unchecked (optional).

<img width="1917" height="883" alt="image" src="https://github.com/user-attachments/assets/944a65c6-bd3f-480e-bf42-1b226dd8ba41" />

• Click the blue Save changes button.


### Form 3: Request Firewall / URL Allowlist Exception

1. Initial Setup Screen (<- Back to request types > Create request type > Create blank)

• Name: Request Firewall / URL Allowlist Exception
• Description: Request a firewall port opening or web proxy URL allowlist exception with Security Architect approval.
• Portal group: Security & Threat Reporting
• Work type: [System] Service request with approvals

<img width="1916" height="902" alt="image" src="https://github.com/user-attachments/assets/8c8bbcba-0d17-484c-87d9-478fbd0834dc" />

• Click Add to space.

2. Form Fields Layout (Request form tab)

Drag these fields from the right-hand panel onto the center form in this order:
1. Summary (Already on the form) → Click it, set Display name to Business Justification, keep Required checked.
2. Indicator of Compromise (IoC) → Drag onto form, set Display name to Target Domain / IP Address / Port, check Required.
3. Approvers → Drag onto form, set Display name to Security Architect Approver, check Required.
4. Description → Drag onto form, leave Required unchecked (optional).

<img width="1915" height="906" alt="image" src="https://github.com/user-attachments/assets/31419a59-dfd9-4c4b-927c-823cb56ed1f5" />

• Click the blue Save changes button at the bottom right.

---

### Step 3: Automate NIST Incident Response Playbooks (Jira Automation)

Navigate to **Space settings > Automation 

<img width="1906" height="907" alt="image" src="https://github.com/user-attachments/assets/8a23e6e8-2d3e-44fc-b1b5-5c7865285725" />

> Create flow** and build two core SecOps automation rules:

<img width="1912" height="905" alt="image" src="https://github.com/user-attachments/assets/72fd4222-553c-4c31-88ed-a122125f3f37" />

Click Create from scratch


---

# Rule 1 (SOC Playbook - Critical Threat Escalation & NIST Checklist)

### Step 1: Add the Trigger (Work item created)

<img width="1901" height="902" alt="image" src="https://github.com/user-attachments/assets/3e628244-cf02-4939-a189-cb53f074c75b" />

1. Click Work item created (under the Add a trigger).

<img width="1891" height="902" alt="image" src="https://github.com/user-attachments/assets/89ea4da2-bfa4-4514-b530-0b2eb2975d4d" />

2. Click Next.

### Step 2: Add the Condition (Threat Category)

1. Click the + icon below the trigger block on the canvas and select If: Add a condition > Work item fields condition.
2. Configure the condition:
	• Field: Select Threat Category.
	• Condition: Select is one of.
	• Value: Select Credential Compromise / Account Takeover and Malware / Ransomware Execution.

<img width="1917" height="901" alt="image" src="https://github.com/user-attachments/assets/e86e78fa-54d3-4eb0-a772-b98a5c09da99" />

3. Click Next.

### Step 3: Add Action 1 (Edit work item — Priority & Label)

1. Click Then: Add an action > Edit work item.
2. Click Choose fields to set and select Priority and Labels:
	• Priority: Set to Highest.
	• Labels: Type P1-Critical-SOC and press Enter.

<img width="1915" height="902" alt="image" src="https://github.com/user-attachments/assets/f1aa5b1b-eb64-4c2e-9e14-fc0b2e9d3ba5" />

3. Click Next.

### Step 4: Add Action 2 (Create sub-tasks — 4 NIST IR Phases)

1. Click + Add component > Then: Add an action > Create sub-tasks.
2. Add these 4 separate subtask summaries (clicking + Add another sub-task for each one):
	• [Phase 1 - Triage] Validate IoCs & Determine Blast Radius
	• [Phase 2 - Containment] Isolate Endpoint / Disable Compromised Account
	• [Phase 3 - Eradication & Recovery] Remove Persistence & Restore Clean Baseline
	• [Phase 4 - Post-Incident] Document Root Cause & Update Detection Rules

<img width="1902" height="886" alt="image" src="https://github.com/user-attachments/assets/86960700-187e-47e4-a875-58d8d5b6e496" />

3. Click Next.

Step 5: Name & Enable Rule 1

1. Click Untitled flow at the top-left of the canvas, rename it to SOC Playbook - Critical Threat Escalation & NIST Checklist, and click the ✓ checkmark.

<img width="1901" height="902" alt="image" src="https://github.com/user-attachments/assets/b6fad5b1-c2ea-41f6-8297-7efea5d01471" />

2. Click Save and enable in the top-right corner.

<img width="1901" height="887" alt="image" src="https://github.com/user-attachments/assets/36aaed00-b3fc-4a66-a64e-ad40b5bf53ca" />

---

# Rule 2 (SOC Playbook - Phishing Triage Checklist)

1. Click the <- back arrow right next to SOC Playbook - Critical Threat Escalation & NIST Checklist (at the top-left of the canvas) to return to the Automation list.

<img width="1912" height="907" alt="image" src="https://github.com/user-attachments/assets/75c08290-563c-4807-8af0-745e309ac10c" />

2. Click Create flow > Create from scratch and build your second playbook:
	• Trigger (When): Work item created
	• Condition (If): Work item fields condition → Field: Threat Category | Condition: equals | Value: Phishing / Suspicious Email
	• Action 1 (Then): Edit work item → Set Priority to High and Labels to Phishing-Triage
	
	<img width="1912" height="897" alt="image" src="https://github.com/user-attachments/assets/b001221d-50b3-4799-a3eb-e8ad999350fc" />
	* Click Next

	• Action 2 (And): Create sub-tasks → Add these 3 phishing investigation sub-tasks:

   		1. Inspect Email Headers (SPF / DKIM / DMARC) & Sender Reputation

   		2. Detonate URL / Attachment in Sandbox & Check Proxy Logs

   		3. Purge Phishing Email from Mailboxes & Block Malicious Sender/Domain

4. Name & Turn On: Name it SOC Playbook - Phishing Triage Checklist and click Save and enable.

---

### Configure Severity-Based SOC SLA Timers

Click Operations > SLAs to set up your 15-minute P1 triage SLA and 1-hour P1 containment SLA.

### Step 5: Configure Severity-Based SOC SLA Timers

Go to **Space settings > SLAs** and configure response and containment targets:

<img width="1915" height="900" alt="image" src="https://github.com/user-attachments/assets/4bd79c6a-5560-41ea-91ed-82b9ef5a2b68" />

* **Edit Time to first response:**

1. Leave "Ticket category" = "Service requests" untouched.

2. Edit its five rows to:
	• Highest: 15m
	• High: 30m
	• Medium: 2h
	• Low: 2h
	• All remaining priorities: 2h

3. Switch each Sample 9-5 Calendar dropdown to 24/7 Calendar (Default) (including All remaining work items at 24h).

4. Scroll down and click Save.

<img width="1917" height="910" alt="Screenshot 2026-12-10 104747" src="https://github.com/user-attachments/assets/40d10073-22e8-438b-b334-b0cd4338c3db" />


* **Edit Time to resolution (Middle Row)**

1. Open Space settings > Request management > SLAs > Time to resolution > Edit.

2. Delete the "Ticket category" = Incidents card (X), just like you did on first response.

3. On the remaining "Ticket category" = "Service requests" card, set
   * Highest = 1h,
   * High = 4h,
   * Medium / Low / All remaining priorities = 24h, and All remaining work items = 24h, all on 24/7 Calendar (Default).

<img width="1505" height="781" alt="Screenshot 2026-12-11 120120" src="https://github.com/user-attachments/assets/e22d8409-4010-4a81-baaf-b5b400b7a113" />

4. Pick Time centric and click Save.

5. Come back to SOC-5 and click ↻ Refresh under SLAs—Time to resolution should switch from within 24h to within 1h.

<img width="1907" height="907" alt="image" src="https://github.com/user-attachments/assets/9e396a74-50e4-4836-82ec-6ebcac47ea41" />

---

## Build the Live Executive SOC Dashboard

### Step 1: Open Your NoLimits SOC & Incident Response Portal

<img width="1912" height="908" alt="Screenshot 2026-12-10 124341" src="https://github.com/user-attachments/assets/bb98faeb-c42a-46c8-824c-e76263b98076" />

1. Click Portals v in the top blue navigation bar (or scroll down slightly on this page).

2. Select NoLimits SOC & Incident Response, then click Security & Threat Reporting.

<img width="1905" height="902" alt="Screenshot 2026-12-10 124929" src="https://github.com/user-attachments/assets/e095cfe3-17b1-4494-9cc0-c0776529b6b7" />

### Step 2: Submit Test 1 — Phishing Triage (SOC-1)

Click Report Phishing or Suspicious Email and enter these details:

• Email Subject: Urgent: Wire Transfer Approval Required - CFO

• Threat Category: Phishing / Suspicious Email

• Sender Email / Malicious Link: billing-verify@apex-bank-secure.com

• Description: Received suspicious wire request claiming to be from the CFO with an external login link.

<img width="1891" height="896" alt="Screenshot 2026-12-10 124757" src="https://github.com/user-attachments/assets/7b5d90ec-b5f6-45eb-a1fc-93b5013f44d6" />

• Click Send.

<img width="1893" height="882" alt="Screenshot 2026-12-10 124821" src="https://github.com/user-attachments/assets/badf3c07-4076-49d7-a470-2d80faafad35" />


### Step 3: Submit Test 2 — Critical P1 Malware Incident (SOC-2)

Return to Security & Threat Reporting, click Report Security Incident or Malware, and enter:

<img width="1905" height="902" alt="Screenshot 2026-12-10 124929" src="https://github.com/user-attachments/assets/43e06408-1fe4-4a00-ada3-61dca7fca193" />

• Incident Title: Suspicious PowerShell Beacon & LSASS Dump Attempt

• Threat Category: Malware / Ransomware Execution

• Affected Hostname / Asset ID: FIN-WKS-042

• Suspicious File Hash, IP, or URL: 185.220.101.45

• Urgency: Critical

• Description: EDR flagged encoded PowerShell execution attempting credential access on Finance workstation.

<img width="1896" height="908" alt="Screenshot 2026-12-10 125140" src="https://github.com/user-attachments/assets/8df6d90b-a920-499c-ab35-740e799aa6f5" />

• Click Send.

<img width="1895" height="902" alt="Screenshot 2026-12-10 125225" src="https://github.com/user-attachments/assets/b22dce32-9cde-4b6d-871e-f79b43812f45" />


### Step 4: Verify Your Automated Playbooks & SLA Timers

1. Open SOC-1 and SOC-2 in your Jira agent queue (nolimitswebsoc.atlassian.net/jira/servicedesk/projects/SOC/queues).

2. Verify that SOC-1 auto-escalated to High with the Phishing-Triage label and 3 phishing subtasks, while SOC-2 auto-escalated to Highest with the P1-Critical-SOC label and 4 NIST IR subtasks.

<img width="1917" height="905" alt="image" src="https://github.com/user-attachments/assets/51e204a0-fe95-42b8-8693-db89db8cf9d4" />

<img width="1917" height="902" alt="image" src="https://github.com/user-attachments/assets/f9411fc6-a31a-4269-8d8d-35cae7719015" />

---

## Create dashboard NoLimits SOC Operations & Threat Metrics 

* Click Dashboards > Create dashboard) with project = SOC gadgets: Filter Results, Pie Chart (Threat Category), Two-Dimensional Filter Statistics (Priority vs. Containment Status), and Created vs. Resolved.

## Create Dashboard (NoLimits SOC Operations & Threat Metrics)

<img width="1917" height="915" alt="image" src="https://github.com/user-attachments/assets/94f0b4f7-028b-458c-9d91-11e2a44596d2" />

<img width="1912" height="912" alt="Screenshot 2026-12-11 131810" src="https://github.com/user-attachments/assets/a744626a-7500-496a-a048-c8fe72e9eddf" />

2. Point Each One at Your Filter

If you haven't saved SOC - All Incidents & Requests yet, open Filters (left sidebar) in a new tab so you don't lose this screen, run project = SOC, and save it. Then pick SOC - All Incidents & Requests inside each gadget:
• Filter Results: Under Columns to display, keep Key, Summary, Threat Category, Indicator of Compromise (IoC), Priority, and Status, then click Save.
• Pie Chart: Set Statistic Type to Threat Category, then click Save.
• Two Dimensional Filter Statistics: Set XAxis to Priority and YAxis to Containment Status, then click Save.
• Created vs. Resolved Chart: Leave the defaults (30 days) and click Save.

<img width="1911" height="905" alt="image" src="https://github.com/user-attachments/assets/b69f2fd8-3e75-46af-a9eb-7794b88fa4ff" />

3. Clean Up & Capture

• Drag two gadgets into each column so there's no awkward scrolling, then click Done at the top right.

---

## Lessons Learned

• "Ticket category" follows portal groups, not work types: Putting incident forms in Security & Threat Reporting caused "Ticket category" = Incidents to miss them. Removing that block let the priority rows apply cleanly.

• Exclude subtasks from reporting filters: project = SOC alone inflates queue totals and dumps subtasks into Medium with Containment Status = None.

• Refresh SLAs after editing goals: Existing tickets keep old targets until you trigger Refresh under SLAs.

• Keep Edit work item clean: Selecting an extra field by mistake tells Jira to clear it on every run.

• Separate platform incidents from config bugs: Spinning loaders and jira-fe errors during an Atlassian EU incident looked like broken rules until checked against Atlassian Status.

## Skills Demonstrated

• Jira Service Management portal, request type, and screen mapping

• NIST SP 800-61 incident triage and phishing investigation workflows

• No-code Jira Automation with conditions, field updates, and subtask generation

• 24/7 priority-tiered SLA design and recalculation troubleshooting

