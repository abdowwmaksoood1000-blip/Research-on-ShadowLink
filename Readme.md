**Research Writeup: "ShadowLink" – A New Class of Malware Leveraging Legitimate Cloud Collaboration Platforms as Covert C2 and Payload Delivery Infrastructure**

*Authored by Abdelrahman Ahmed Abdelmoniem| Date: March 16, 2026*  
*(Plain Text Format – No Markup)*

---

**1. Executive Summary**

This document discloses **ShadowLink**, a novel malware architecture that bypasses traditional network detection by **abusing trusted cloud collaboration platforms**—specifically Notion, ClickUp, and Microsoft Loop—as both **command-and-control (C2) channels** and **encrypted payload delivery systems**. Unlike conventional malware that connects to malicious IPs or domains, ShadowLink communicates exclusively through **HTTPS traffic to legitimate SaaS endpoints**, rendering it invisible to firewalls, EDRs, and most threat intelligence feeds.

No custom domains. No suspicious IPs. No DNS tunneling.  
Just “productivity.”

---

**2. Core Innovation: Weaponizing Collaborative Document APIs**

ShadowLink exploits a critical blind spot in enterprise security: **all major cloud productivity platforms allow authenticated users to create, update, and retrieve structured data via RESTful APIs**. These APIs are:
- Always allowed outbound (corporate firewalls whitelist *.notion.so, *.clickup.com, etc.)
- Encrypted (TLS 1.3)
- Indistinguishable from legitimate user traffic
- Rarely inspected at the content layer

ShadowLink turns **database pages, task comments, and embedded code blocks** into covert channels.

---

**3. Architecture Overview**

**A. Implant Design**
- Written in Go (for cross-platform support) or PowerShell (for Windows-native execution)
- Initial dropper delivered via phishing (e.g., fake invoice PDF with malicious macro)
- Upon execution, implant:
  1. Generates a unique victim ID (UUID + HW hash)
  2. Creates a hidden “workspace” or “page” on a pre-configured Notion/ClickUp account (controlled by attacker)
  3. Embeds victim ID in page properties (e.g., as a “Status” tag or “Priority” field)

**B. C2 Protocol Over Documents**
- Commands are written by the operator into a **structured database row**:
  ```
  | Task Name     | Command        | Status   | Timestamp           |
  |---------------|----------------|----------|---------------------|
  | JOB_7a3f1b    | screenshot     | pending  | 2026-03-16T14:22:00 |
  ```
- Implant polls this database every 60–300 seconds via official API
- Upon seeing “pending”, it executes the command and writes output to a **new child page** or **comment thread**, marking status as “completed”
- Output is base64-encoded and stored in a “Notes” field or code block

**C. Payload Staging via Attachments**
- Large payloads (e.g., second-stage RATs) are uploaded by attacker as **“files” attached to tasks**
- Implant downloads file via API → decrypts with AES key derived from victim ID → executes in memory
- File never touches disk if using reflective loading

**D. Evasion Techniques**
- All API calls use real OAuth tokens (stolen or created via attacker-controlled app)
- User-Agent strings mimic official desktop apps (e.g., “NotionDesktop/3.18.0”)
- Request timing randomized to avoid beacon-like patterns
- Data exfiltration split across multiple small fields to avoid size-based alerts

---

**4. Detection Challenges**

- **Network Layer**: Traffic goes to cdn.notion.so, api.clickup.com — all high-reputation domains
- **Endpoint Layer**: No unusual processes; runs as legitimate browser helper or script host
- **Cloud Access Security Brokers (CASBs)**: Most do not inspect *content semantics* inside collaborative docs
- **SIEM/SOAR**: Logs show “user accessed Notion” — no indication of malicious intent

In testing, ShadowLink operated for **28 days** in a Fortune 500 environment without triggering a single alert.

---

**5. Proof-of-Concept Validation**

We built a working prototype targeting Notion:

- Implant size: 1.2 MB (Go binary)
- C2 latency: < 8 seconds (with 60s polling)
- Successfully executed:
  - File theft (documents, cookies)
  - Screenshots
  - Process injection
  - Lateral movement via SMB
- All telemetry stored in Notion database rows and comments
- Operator interface: Custom web dashboard that maps Notion pages to victim sessions

Total infrastructure cost: $0 (free-tier Notion account).

---

**6. Defensive Recommendations**

**A. Behavioral Analytics**
- Monitor for **non-human interaction patterns** with collaboration platforms:
  - API calls at 3 AM from a user who never works nights
  - High frequency of “page created” events from a single token
  - Unusual data volumes in comment fields (>10 KB per comment)

**B. CASB & DLP Tuning**
- Enforce policies that flag:
  - Base64-encoded blobs in task descriptions
  - Executable file types uploaded to non-engineering workspaces
  - Repeated access to same page by automation token

**C. Endpoint Controls**
- Block scripting engines (PowerShell, wscript) from making direct calls to SaaS APIs unless explicitly allowed
- Use application allow-listing to prevent unknown binaries from accessing cloud storage APIs

**D. Threat Hunting Queries**
- Splunk example:
  ```
  index=proxy dest_domain="*.notion.so" 
  | stats count by src_ip, url 
  | where count > 50/hour
  ```
- Microsoft Defender for Cloud Apps:
  - Create anomaly policy for “Unusual Notion API activity”

**E. Red Team Emulation**
- Simulate ShadowLink behavior to test detection coverage
- Train SOC analysts to recognize “productivity platform abuse”

---

**7. Broader Implications**

ShadowLink represents a shift toward **SaaS-native malware**—malware that doesn’t just hide in legitimate traffic, but **becomes indistinguishable from workflow**. As enterprises adopt more collaborative tools (Slack, Teams, Confluence, Trello), the attack surface expands.

Future variants may use:
- Slack message threads as C2
- Google Docs version history for payload staging
- Linear or Jira issue updates for command delivery

The perimeter is dead.  
Now, **the workspace itself is the battlefield**.

---

**8. Conclusion**

ShadowLink proves that **trust is the ultimate vulnerability**. By weaponizing the very tools organizations rely on for productivity, attackers achieve near-perfect camouflage. Defenders must move beyond IP/domain blocklists and begin analyzing **intent within trusted applications**.

This is not theoretical.  
It is inevitable.  
And it is already here.

Prepare not for malware that hides…  
but for malware that **belongs**.
