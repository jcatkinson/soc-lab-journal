# Threat Analysis Log: [Short Incident Title / Lure Name]

**Date:** YYYY-MM-DD  
**Analyst:** [Your Name / Handle]  
**Category:** [Phishing / Credential Harvesting / Malware Delivery / Spam]  
**Target Brand / Lure:** [e.g., Interac e-Transfer, Microsoft 365, etc.]  

---

## 1. Initial Triage & Context
* **Vector:** [Email / SMS / Direct Message]
* **Sender Info:** `[Sender Address or Display Name]`
* **Subject Line:** `[Email Subject]`
* **Initial Observation:** Brief summary of why this was flagged as suspicious upon receipt.

---

## 2. Indicators of Compromise (IoCs) & Defanging

| Type | Raw Indicator | Defanged Indicator |
| :--- | :--- | :--- |
| **URL** | `http://...` | `hxxp://domain[.]com/path` |
| **Serving IP** | `0.0.0.0` | `0.0.0.0` |
| **Domain** | `example.com` | `example[.]com` |

---

## 3. Telemetry & Scanner Findings (VirusTotal)
* **Detection Score:** X / Y
* **Primary Flags:** [e.g., alphaMountain.ai (Malicious), Forcepoint (Spam)]
* **Page Title Returned:** `[Title]`
* **HTTP Status Code:** `200 OK`

---

## 4. Evasion Tactics & Behavioral Analysis
* **Cloaking Strategy:** [e.g., User-Agent Check / IP Blacklisting / Geofencing]
* **Observed Redirection:** [Details on console log or header redirection, e.g., cloud provider detection]
* **Decoy Content:** [e.g., External links to legitimate news outlets to manipulate trust/heuristics]

---

## 5. Summary & Key Takeaways
A brief 2–3 sentence wrap-up explaining the core lesson, threat actor tactic, or key analyst observation.

---

> *Workflow Note: Initial triage, IoC extraction, and analysis executed by analyst; report structured and compiled in collaboration with Gemini AI.*
