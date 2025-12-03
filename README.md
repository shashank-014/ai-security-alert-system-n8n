# 🚨 AI-Powered Security Alert System using n8n + Google Gemini + Gmail

This project automates security analysis and high-risk alert notifications using AI + workflow automation.

---

## 🧠 Project Overview

This automation:
1️⃣ Receives user message through Webhook  
2️⃣ AI checks if message is **High** or **Low** risk  
3️⃣ **High Risk** → Sends alert email via Gmail  
4️⃣ **Low Risk** → Returns safe acknowledgement response  

✔ Fully automated  
✔ No manual review required  
✔ Real-world cybersecurity use case  

---

## 🧩 System Architecture

```mermaid
flowchart LR
A[User Input] --> B[Webhook Trigger]
B --> C[Gemini AI Risk Analyzer]
C --> D[Structured Output Parser]

D -->|risk_level == High| E[AI Agent - Alert Email Draft]
E --> F[Gmail - Send Security Alert]
F --> H[Respond to Webhook]

D -->|Else| H[Respond to Webhook]
