# Setup & Credential Guide: n8n AI-Powered Invoice OCR & Accounting Automation Workflow

This document details all required API keys, environment variables, and authentication configurations needed to run this n8n automation.

## 🗝️ Required Credentials

| Service / API | Environment Variable / Credential Name | Description |
| :--- | :--- | :--- |
| **GMAIL** | `GMAIL_OAUTH2` | Gmail OAuth2 credentials. |
| **OPENAI** | `OPENAI_API_KEY` | OpenAI API key for Vision OCR extraction. |
| **QUICKBOOKS** | `QUICKBOOKS_CLIENT_ID` | QuickBooks OAuth2 Client ID. |
| **QUICKBOOKS** | `QUICKBOOKS_CLIENT_SECRET` | QuickBooks OAuth2 Client Secret. |

---

## ⚙️ Step-by-Step Configuration

1. **Create API Keys**: Obtain credentials for each service listed above.
2. **Add Credentials in n8n**:
   - Go to **Credentials** in n8n.
   - Add new credentials matching the service types.
3. **Testing**:
   - Execute each node individually to verify payload responses.
   - Trigger the workflow via test payload.
