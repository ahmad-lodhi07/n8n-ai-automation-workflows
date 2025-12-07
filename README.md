# 🤖 n8n AI Automation Workflows Collection

A collection of advanced n8n workflows powered by AI agents for various automation tasks including web scraping, email automation, browser control, and data processing.

## 📋 Workflows Overview

### 1. AI Agent Email Sender
**File:** `AI Agent email Sender.json`

Automated email drafting and sending system powered by Google Gemini AI.

- 🎯 **Purpose:** Professional email composition and delivery
- 🔧 **Key Features:**
  - AI-powered email drafting
  - Contact data lookup
  - Automatic email sending
  - Professional formatting with signature
- 📡 **Trigger:** Webhook (POST endpoint)
- 🤖 **AI Model:** Google Gemini

[→ View detailed README](./README-AI-Agent-Email-Sender.md)

---

### 2. Browser Search Agent
**File:** `brwoser-search agent.json`

Intelligent web browsing agent that can control a remote browser and perform web searches.

- 🎯 **Purpose:** Automated web browsing and interaction
- 🔧 **Key Features:**
  - Browser session management
  - URL navigation
  - Element clicking and typing
  - Query and information extraction
- 📡 **Trigger:** Chat interface
- 🤖 **AI Model:** Google Gemini

[→ View detailed README](./README-Browser-Search-Agent.md)

---

### 3. Create Browser Session
**File:** `create browser.json`

Browser session creation workflow for Airtop browser automation.

- 🎯 **Purpose:** Initialize and manage browser sessions
- 🔧 **Key Features:**
  - Profile-based session creation
  - Browser window management
  - Session persistence
- 📡 **Trigger:** Workflow execution (called by other workflows)
- 🔌 **Integration:** Airtop API

[→ View detailed README](./README-Create-Browser.md)

---

### 4. Texas Court Scraper (Gemini Version)
**File:** `gemini-texas court scraper.json`

Court case document analyzer for Montgomery County with AI-powered document analysis.

- 🎯 **Purpose:** Scrape and analyze court case data
- 🔧 **Key Features:**
  - Montgomery County court case scraping
  - Date range filtering
  - Case status tracking
  - AI document analysis
- 📡 **Trigger:** Manual
- 🤖 **AI Model:** Google Gemini
- 🌐 **Target:** odyssey.mctx.org

[→ View detailed README](./README-Gemini-Texas-Court-Scraper.md)

---

### 5. HBS Lead Generation System
**File:** `HBS lead generation.json`

Agentic battery lead generation system with automated outreach.

- 🎯 **Purpose:** Find and contact potential battery industry leads
- 🔧 **Key Features:**
  - AI-powered web search for businesses
  - Contact information extraction
  - Personalized email generation
  - Parallel CSV export and email sending
  - Intelligent routing (suppliers vs repair shops)
- 📡 **Trigger:** Manual
- 🤖 **AI Model:** Google Gemini
- 🔌 **Integrations:** Serper.dev (search), Gmail (email)

[→ View detailed README](./README-HBS-Lead-Generation.md)

---

### 6. Texas Court Scraper (Claude Version)
**File:** `n8n-claude-scraperof Court texas.json`

Alternative version of the Texas court scraper using Claude AI for document analysis.

- 🎯 **Purpose:** Scrape and analyze Texas court cases
- 🔧 **Key Features:**
  - Court case data extraction
  - AI-powered case analysis
  - Google Sheets integration
  - Date range filtering
- 📡 **Trigger:** Manual
- 🤖 **AI Model:** Anthropic Claude
- 💾 **Output:** Google Sheets

[→ View detailed README](./README-Texas-Court-Scraper-Claude.md)

---

## 🚀 Getting Started

### Prerequisites

- **n8n** - Workflow automation platform
  - Self-hosted or n8n Cloud account
  - Version 1.0.0 or higher recommended

- **API Keys** (depending on workflows used):
  - Google Gemini API Key
  - Anthropic Claude API Key
  - Airtop API Key
  - Serper.dev API Key
  - Gmail OAuth2 Credentials

### Installation

1. **Clone this repository:**
   ```bash
   git clone <your-repo-url>
   cd n8n-workflows
   ```

2. **Import workflows into n8n:**
   - Open your n8n instance
   - Go to **Workflows** → **Import from File**
   - Select the JSON file you want to import
   - Click **Import**

3. **Configure credentials:**
   - Go to **Credentials** in n8n
   - Add required API keys and OAuth connections
   - Connect credentials to imported workflows

4. **Activate workflows:**
   - Open each workflow
   - Update any hardcoded values (URLs, IDs, etc.)
   - Click **Active** toggle to enable

## 🔑 Required API Keys & Services

| Workflow | Required Services |
|----------|------------------|
| AI Agent Email Sender | Google Gemini API |
| Browser Search Agent | Google Gemini API, Airtop API |
| Create Browser | Airtop API |
| Gemini Texas Court Scraper | Google Gemini API |
| HBS Lead Generation | Google Gemini API, Serper.dev API, Gmail OAuth2 |
| Claude Texas Court Scraper | Anthropic Claude API, Google Sheets API |

## 📖 Usage Examples

### Example 1: Send AI-Generated Email
```bash
curl -X POST https://your-n8n-instance.com/webhook/send_email \
  -H "Content-Type: application/json" \
  -d '{
    "to": "John Doe",
    "emailContent": "Schedule a meeting to discuss project timeline"
  }'
```

### Example 2: Generate Battery Leads
1. Open "HBS Lead Generation" workflow
2. Modify the instruction in "Set Input" node
3. Click "Execute Workflow"
4. Leads will be exported to CSV and emails sent automatically

## 🛠️ Customization

Each workflow can be customized for your specific needs:

- **Modify AI prompts** in AI Agent nodes
- **Change search parameters** in scraper workflows
- **Update email templates** in email sender workflows
- **Adjust data processing logic** in function nodes

## 🐛 Troubleshooting

### Common Issues

**Webhook not triggering:**
- Check if workflow is active
- Verify webhook URL is correct
- Ensure proper HTTP method (GET/POST)

**API authentication failures:**
- Verify API keys are valid and not expired
- Check credential connections in workflow
- Ensure proper scopes for OAuth credentials

**Browser automation errors:**
- Verify Airtop session is active
- Check browser profile exists
- Ensure network connectivity

## 📝 Best Practices

1. **API Rate Limits:** Monitor API usage to avoid hitting rate limits
2. **Error Handling:** Add error workflows for production use
3. **Logging:** Enable execution data logging for debugging
4. **Security:** Use environment variables for sensitive data
5. **Testing:** Test workflows in development before production

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - feel free to use and modify as needed.

## 👤 Author

Created by Ahmad

## 🙏 Acknowledgments

- n8n community for the amazing automation platform
- AI providers (Google, Anthropic) for powerful language models
- All contributors and users of these workflows

---

**Note:** Remember to never commit actual API keys or sensitive credentials to the repository. Use environment variables or n8n's credential system instead.
