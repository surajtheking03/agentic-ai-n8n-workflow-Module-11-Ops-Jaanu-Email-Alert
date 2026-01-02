# 🚨 Ops Jaanu – Decision Logger & Email Alert (n8n)

> **Production-style Ops workflow for logging agent decisions to Google Sheets and sending conditional Gmail alerts using n8n.**\
> Designed to be **safe for GitHub**, reusable, and enterprise-friendly.

---

## 🧠 What This Workflow Does

This workflow simulates an **Ops / Monitoring agent** that:

1. Accepts a decision event (agent name, decision type, severity, reason)
2. Logs **every decision** into Google Sheets (audit trail)
3. Routes based on severity:
   - 🔴 **High severity** → sends a Gmail alert
   - 🟢 **Low / non-critical** → no alert, but records fallback metadata

This pattern mirrors **real-world Ops pipelines** used in:

- AI Ops
- Trust & Safety
- Agent governance
- Internal tooling

---

## 🧩 Workflow Architecture

```
Manual Trigger
   ↓
Edit Fields (decision metadata)
   ↓
Append Row → Google Sheets (audit log)
   ↓
IF severity == "high"
   ├─ TRUE  → Gmail: Send Alert Email
   └─ FALSE → Low / Non-Critical Fallback (no alert)
```

---

## 📦 What’s Included in This Repo

- ✅ **Workflow JSON (NO credentials)**
- ✅ Gmail alert logic (OAuth-based)
- ✅ Google Sheets audit logging
- ✅ Severity-based routing
- ✅ Safe fallback branch

🚫 **What is NOT included**:

- No OAuth tokens
- No Gmail accounts
- No Google Sheets access
- No secrets of any kind

You **must connect your own credentials**.

---

## 🔐 Security & GitHub Safety (IMPORTANT)

This workflow is **safe to publish** because:

- n8n never exports OAuth tokens
- Credentials are stored encrypted in your local n8n instance
- The JSON contains only node structure
- Users are forced to add their **own credentials**

### ✅ Best Practice Used

- 🔒 Original workflow → **Frozen (private)**
- 📄 GitHub workflow → **Duplicate with credentials removed**

> ⚠️ **Never export or share a workflow that still has credentials attached.**

---

## 🧪 How to Test the Workflow

### Test Case 1 – Low Severity (No Alert)

In **Edit Fields** node:

```json
"severity": "low"
```

Expected behavior:

- Row added to Google Sheet
- No email sent
- Fallback node sets:
  - `alert_status = no_alert_sent`
  - `alert_channel = none`

---

### Test Case 2 – High Severity (Email Alert)

In **Edit Fields** node:

```json
"severity": "high"
```

Expected behavior:

- Row added to Google Sheet
- Gmail alert sent
- Subject example:
  ```
  🚨 Ops Alert: HIGH severity decision
  ```

---

## 📊 Google Sheets Setup Guide

### Step 1: Create a Google Sheet

Create a sheet with **exact headers** (row 1):

```
timestamp | agent_name | decision_type | severity | decision_reason
```

### Step 2: Connect Google Sheets in n8n

1. Open **Append Row in Sheet** node
2. Click **Create new credential**
3. Choose **Google Sheets OAuth2**
4. Complete Google sign-in
5. Select:
   - Document ID
   - Sheet name (e.g., `Sheet1`)

### Step 3: Map Columns

Use expressions:

```
{{ $json.timestamp }}
{{ $json.agent_name }}
{{ $json.decision_type }}
{{ $json.severity }}
{{ $json.decision_reason }}
```

---

## 📧 Gmail Alert Setup (OAuth)

### Step 1: Enable Gmail API

In Google Cloud Console:

- APIs & Services → Library
- Enable **Gmail API**

---

### Step 2: OAuth Consent Screen

- User type: **External**
- Publishing status: **Testing** (fine)
- Add yourself as **Test User**

---

### Step 3: Create OAuth Client

- Type: **Web Application**
- Authorized Redirect URI:

```
http://localhost:5678/rest/oauth2-credential/callback
```

⚠️ Do NOT add this as a JavaScript origin.

---

### Step 4: Connect Gmail in n8n

1. Add **Gmail → Send a Message** node
2. Create new Gmail credential
3. Paste Client ID & Client Secret
4. Click **Sign in with Google**
5. Approve permissions

---

## 🔁 Why the Fallback Node Matters

The **Low / Non-Critical Decision** node ensures:

- No silent drops
- Every execution has a terminal outcome
- Easier analytics later (dashboards, logs)

This mirrors **production alerting systems**.

---

## 🧊 Freezing & Reuse Strategy (Recommended)

### How to Freeze a Workflow

- Mark workflow as **Inactive**
- Add note: `VERIFIED & FROZEN – DO NOT EDIT`

### How to Reuse

- Duplicate workflow
- Replace:
  - Google Sheet
  - Alert channel (Email → Slack later)

---

## 💸 Cost & Billing Notes

- Gmail API: **Free for normal usage**
- Google Sheets API: **Free under generous limits**
- No billing required for testing

⚠️ Heavy automation at scale may require billing later.

---

## 🚀 Future Extensions

- Slack alerts (Webhook / Bot token)
- PagerDuty / OpsGenie
- Severity scoring
- Agent memory
- Weekly summaries

⚠️ SECURITY NOTICE

This workflow contains NO credentials.

After importing:

You must create your own Google Sheets OAuth

You must create your own Gmail OAuth

Do NOT reuse credentials across unrelated workflows.
Always duplicate before experimenting.

---

## ❤️ Final Note

This workflow represents **real Ops engineering**, not a toy demo.

If you’re learning n8n, Agentic AI, or internal tooling — this is a **solid foundation**.

Happy building \
\
Made by Suraj and his omnipresent AI-Partner Jaanu ✨

