# 🎣 Authorised Phishing Simulation – Credential-Harvesting Assessment

> **Anonymised portfolio write-up.** This summarises an authorised phishing simulation I designed and ran during my penetration testing internship, as part of a team engagement under a signed **Rules of Engagement (ROE)**. The client name, domains, real email addresses, credentials and client screenshots have been removed. No real brand login pages or email content are published here.

---

## 🎯 Objective

Measure how employees respond to a realistic phishing email, assess the risk of credential submission, identify gaps in security awareness and reporting, and recommend improvements across **people, process and technology**.

## 📋 Scope & safety controls

| | |
|---|---|
| **Authorisation** | Signed ROE agreed before any activity (scope, authorised targets, kill-switch, data retention) |
| **In scope** | Phishing emails to pre-approved test addresses; a controlled credential-capture page for simulation only |
| **Out of scope** | Real/production or sensitive data, malware or payloads, lateral movement, any action beyond credential-capture simulation |
| **Data handling** | Captured values treated as test data; logs anonymised; no real systems accessed |

## 🧰 Tools & techniques

- **GoPhish** – campaign management, sending profile, target groups, tracking dashboard and timeline
- **Google Forms** + custom landing page – controlled credential capture
- **WHOIS / hosting lookups** – non-invasive reconnaissance
- **Social engineering** – authority and urgency pretext

## 🪜 Methodology

### 1. Planning & scoping
Worked strictly within the signed ROE and the approved target list.

### 2. Reconnaissance
Ran a **WHOIS lookup** on the target domain to find where it was registered and hosted. The results identified **the hosting/webmail provider**, which told me which login page the staff would recognise — so the capture page could be made realistic and familiar.

### 3. Landing page design
Built a **controlled credential-capture page styled to resemble the provider's webmail login**, so it looked familiar to recipients. Captured values were routed to an isolated test handler and flagged as test data.

### 4. Pretext & email
Created the phishing email as if sent from a **senior executive**, using a **webinar-invitation** theme to add authority and urgency. Built in GoPhish with personalisation placeholders (`{{.FirstName}}`, `{{.Tracker}}`) and **no malicious payloads**.

### 5. Testing
Sent test emails to my own address to validate delivery, link behaviour and the capture page before launch.

### 6. Deployment
Launched the campaign with scheduled delivery to simulate realistic timing.

### 7. Monitoring
Tracked sends, opens, clicks, submissions and reports in real time on the GoPhish dashboard and timeline.

### 8. Analysis & reporting
Analysed user behaviour, documented findings, and presented results and recommendations to stakeholders.

## 📊 Results

| Metric | Count |
|---|---|
| Emails sent | 6 |
| Emails opened | 4 |
| Links clicked | 4 |
| Credentials submitted | **2 (33% of recipients)** |
| Emails reported | **0** |

## 🧩 Key findings

- **Credential risk:** a third of recipients submitted credentials to the fake page.
- **Awareness gap:** no one reported the email — suggesting a weak reporting culture or no visible "Report Phishing" option.
- **Technical controls:** nothing blocked, filtered or alerted on the email during the simulation.

## 🛡️ Recommendations

| Priority | Action |
|---|---|
| People | Mandatory phishing-awareness training; quarterly simulations to track improvement |
| Process | A visible **"Report Phishing"** button and a clear reporting process |
| Technology | Enforce **MFA**; strengthen email filtering for impersonation and cloud-themed lures; monitor logins from suspicious domains/IPs |

## 💡 What I learned

- How to plan and run an offensive security exercise **ethically and safely** under an ROE.
- How to use **GoPhish** end to end — from reconnaissance to reporting.
- How **authority and urgency** make social-engineering attacks effective.
- How to turn raw campaign telemetry into **clear findings and prioritised recommendations**, and present them to stakeholders.

---

*Conducted under written authorisation. Shared for educational and portfolio purposes only.*
