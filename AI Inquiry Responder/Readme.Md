# Project 2: AI Inquiry Responder (n8n + Google Gemini + Gmail)

An automated client inquiry workflow built in **n8n** that reads incoming form submissions, uses **Google Gemini** to draft a tailored reply, and sends it directly via **Gmail**—complete with shared error handling.

## Demo

![AI Inquiry Responder Demo](demo.mp4)

> **What's shown:** A live end-to-end test from form submission → Gemini LLM reply generation → Gmail delivery → shared `Error Alert` configuration in Workflow Settings.

---

## Workflow Overview

`On form submission` → `Basic LLM Chain (Google Gemini)` → `Send a message (Gmail)`

1. **Trigger (`On form submission`):** Captures incoming client inquiry details (name, email, and message) via an n8n web form.
2. **AI Reply Generation (`Basic LLM Chain` + Google Gemini):** Uses a structured prompt to read the client's message and draft a polite, tailored response.
3. **Delivery (`Send a message` — Gmail):** Sends the generated reply directly through Gmail with no manual copy-pasting required.
4. **Error Handling (`Error Alert.json`):** Linked via **Workflow Settings → Error Workflow** to the shared [`Error Alert.json`](../shared/Error%20Alert.json) workflow so failures trigger an immediate alert.

---

## How to Import & Configure

1. Download [`project-ai-inquiry-responder.json`](project-ai-inquiry-responder.json).
2. In your n8n instance, open a new workflow and select **Import from File**.
3. Configure your own credentials:
   - **Google Gemini (PaLM) API** on the `Basic LLM Chain` model node.
   - **Gmail OAuth2** on the `Send a message` node.
4. *(Recommended)* Import [`../shared/Error Alert.json`](../shared/Error%20Alert.json) and link it under **Workflow Settings → Error Workflow**.
5. Save and activate the workflow.

---

## Privacy & Security

The exported JSON workflow has been sanitized before publishing:
- All API keys and OAuth credentials removed
- `pinData` cleared
- Personal email addresses replaced with placeholders
