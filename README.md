# 🛒 n8n E-commerce Customer Support Automation

An automated n8n workflow designed for multi-channel e-commerce sellers (Amazon, eBay, Walmart, TikTok Shop, Shopify). It monitors incoming customer support emails, categorizes them using **Groq AI (Llama 3.3)**, logs details to Google Sheets, creates draft replies in Gmail, and flags urgent tickets for human review.

---

## 🚀 What It Does

1. **Triggers:** Monitors unread emails or runs manually on demand.
2. **AI Analysis:** Sends the message content to Groq AI to determine:
   - **Category:** (e.g., *order_status*, *return_refund*, *damaged_defective*, *escalation_risk*, etc.)
   - **Sentiment & Urgency:** Rates tone and priority (1–5).
   - **Actionability:** Decides if a human needs to step in.
   - **Draft Generation:** Writes a short, context-aware customer reply.
3. **Automated Actions:**
   - Adds appropriate category labels in Gmail.
   - Creates a draft reply inside the correct email thread.
   - Logs full ticket analytics into a Google Sheet.
   - Sends an urgent email alert if high-priority or angry customer signals are triggered.

---

## 🛠️ Prerequisites & Setup

To run this workflow on your own n8n instance, you will need:

* **n8n** (Self-hosted or Cloud)
* **Groq API Account** (for AI text generation)
* **Google Account** (connected via OAuth2 for Gmail and Google Sheets integration)

### Environment Variables
For security reasons, API keys are kept out of the workflow code. You must configure the following environment variable on your n8n server:

```env
GROQ_API_KEY=your_groq_api_key_here
