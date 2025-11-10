# Form → Clean → Enrich → Validated Sheet

This n8n workflow automates the full lead data refinement cycle — from **Google Form submission** to **AI-enriched, validated data** in a clean Google Sheet.

---

## 🚀 How It Works
1. **Trigger:** A new response is submitted via a Google Form, which updates its linked Google Sheet (`Form Responses 1`).
2. **Clean & Validate:** JavaScript node normalizes the input:
   - Trims and title-cases names and companies.
   - Validates email format and converts to lowercase.
   - Cleans phone numbers and enforces `+91` prefix.
   - Adds a timestamp for “Cleaned At”.
3. **AI Enrichment (Gemini):**
   - Google Gemini analyzes message + service fields.
   - Classifies lead priority as **Hot / Warm / Cold**.
   - Generates a 1-line summary of user intent.
   - Enriches company metadata (industry, company size).
4. **Merge Results:** Combines original + enriched data.
5. **Log Output:** Appends clean records into a validated Google Sheet (`Enriched Leads`).
6. **Slack Notification:** Sends a quick alert to `#lead-alerts` with the lead’s name, service, priority, and summary.

---

## 🧩 Tech Stack
n8n • Google Forms • Google Sheets • Slack API • Google Gemini API (LLM) • JavaScript

---
## 📈 Example Flow
[Google Form Submission] ➜ [Sheets Trigger] ➜ [Clean & Validate] ➜ [Gemini AI Enrichment] ➜ [Merge] ➜ [Append Row to Enriched Sheet] ➜ [Slack Notify]


---

## 🧠 Output Sheet Schema
| Column | Description |
|--------|--------------|
| Full Name | Cleaned full name |
| Email | Lowercased + validated email |
| Phone | Formatted phone number (+91) |
| Company Name | Title-cased company |
| Service Interested In | Service field from form |
| Message / Notes | User message |
| Priority | Hot / Warm / Cold (AI-classified) |
| Summary | 1-line AI summary of intent |
| Industry | AI-enriched company industry |
| Company Size | AI-enriched company size |
| Email Valid | Boolean result from validation |
| Cleaned At | ISO timestamp of data cleanup |

---

## ⚙️ Setup
1. Import `Form → Clean → Enrich → Validated Sheet.json` into your n8n instance.
2. Connect credentials:
   - Google Sheets (OAuth2)
   - Google Gemini (PaLM API)
   - Slack Bot Token
3. Update:
   - Source Sheet (linked to your Form)
   - Destination Sheet for “Enriched Leads”
   - Slack channel if needed
4. Activate the workflow — new form submissions will auto-clean and enrich.

---

## 📸 Demo
<img width="1431" height="585" alt="image" src="https://github.com/user-attachments/assets/212eed32-026b-4e34-b0b3-e7e554bd2b6d" />



---

## 📄 License
MIT © 2025 Aditya



