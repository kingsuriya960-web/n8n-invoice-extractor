# n8n AI-Powered Invoice OCR & Accounting Automation Workflow

![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Production-Ready-brightgreen?style=for-the-badge)

## 🎬 Demo

[**Watch the walkthrough**](./demo/walkthrough.mp4) — 1m05s showing a real run through this workflow, step by step.

<video src="./demo/walkthrough.mp4" controls width="100%"></video>

The video is rendered from the workflow JSON in this repo, so the graph on screen is the graph you import. Each node reports what it actually produced: the payload that arrives, and the result it emits.

---

## 📌 Overview & Business Value
Automated AP accounting workflow parsing PDF invoice email attachments via Gmail, extracting structured metadata using GPT-4 Vision OCR, validating JSON schemas, and posting bills to QuickBooks.

### 💡 Primary Use Case
> **Finance departments seeking to eliminate manual invoice entry and automate AP workflows.**

---

## ⚡ Workflow Visual Architecture
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 950 180" width="100%">
    <defs>
      <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#0f172a"/>
        <stop offset="100%" stop-color="#1e293b"/>
      </linearGradient>
      <marker id="arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 0 L 10 5 L 0 10 z" fill="#64748b"/>
      </marker>
    </defs>
    <rect width="100%" height="100%" fill="url(#bg)" rx="12"/>
    <text x="20" y="35" fill="#38bdf8" font-family="sans-serif" font-size="16" font-weight="bold">n8n AI-Powered Invoice OCR & Accounting Automation Workflow</text>
    
      <g transform="translate(50, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Gmail Attachment</text>
      </g>
      <path d="M 170 105 L 190 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(190, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">PDF Filter</text>
      </g>
      <path d="M 310 105 L 330 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(330, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">GPT-4 Vision OCR</text>
      </g>
      <path d="M 450 105 L 470 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(470, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Schema Validator</text>
      </g>
      <path d="M 590 105 L 610 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(610, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">QuickBooks Bill</text>
      </g>
      <path d="M 730 105 L 750 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(750, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Google Sheets Audit</text>
      </g>
      
    
  </svg>
```

---

## 🛠️ Architecture & Node Breakdown

| Node Name | Node Type | Function & Logic |
| :--- | :--- | :--- |
| **Gmail Attachment** | `n8n-nodes-base.gmailTrigger` | Gmail Attachment execution step in sequence. |
| **PDF Filter** | `n8n-nodes-base.code` | PDF Filter execution step in sequence. |
| **GPT-4 Vision OCR** | `n8n-nodes-base.openAi` | GPT-4 Vision OCR execution step in sequence. |
| **Schema Validator** | `n8n-nodes-base.code` | Schema Validator execution step in sequence. |
| **QuickBooks Bill** | `n8n-nodes-base.quickbooks` | QuickBooks Bill execution step in sequence. |
| **Google Sheets Audit** | `n8n-nodes-base.googleSheets` | Google Sheets Audit execution step in sequence. |

---

## 🚀 Quick Setup & n8n Import Instructions

1. **Prerequisites**: Ensure you have a running **n8n instance** (cloud or self-hosted).
2. **Import Workflow**:
   - Open your n8n canvas dashboard.
   - Click **Workflows** → **Import from File**.
   - Select `workflows/invoice-extractor.json`.
3. **Configure Credentials**:
   - Open `SETUP.md` to view required API keys and OAuth setups.
   - Bind your credentials to the corresponding nodes.
4. **Activate**:
   - Set the workflow state toggle to **Active**.

---

## 📄 License
This repository is released under the **MIT License**.
