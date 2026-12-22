# n8n Automation Portfolio

Practical business automation workflows built with **n8n**, structured for clean execution, privacy-safe demos, and centralized error handling.

## Project 1: Lead Capture & Auto-Reply
**Stack:** n8n · Google Sheets · Gmail

Captures incoming form submissions, logs leads into **Client Leads - Automation Demo**, sends a personalized auto-reply using the submitted name, and routes failures to a shared error workflow.

### Workflow Steps
1. **Form Submission Trigger** — collects lead name, email, and inquiry details.
2. **Google Sheets** — appends a new row for each submission.
3. **Gmail** — sends an instant personalized confirmation email.
4. **Error Alert** — linked in Workflow Settings to notify on failed runs.

### Demo
* **Video file:** [project-lead capture.mp4](./project-lead%20capture.mp4) (14.5 MB, privacy-masked)

### Repository Contents
* [project-lead capture.json](./project-lead%20capture.json) — exportable n8n workflow
* [project-lead capture.mp4](./project-lead%20capture.mp4) — walkthrough demo
* [Error Alert.json](./Error%20Alert.json) — reusable error handler (recipient replaced with a placeholder)
- **[Project 2: AI Inquiry Responder](project-2-ai-inquiry-responder/)** — Automatically reads incoming form inquiries, drafts a tailored reply with Google Gemini, and sends it via Gmail (wired to shared Error Alert.json).
