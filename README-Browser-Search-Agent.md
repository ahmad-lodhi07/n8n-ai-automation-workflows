# 🌐 Browser Search Agent

An advanced AI-powered web browsing agent that can autonomously control a remote browser, navigate websites, and extract information.

## 🎯 Purpose

This workflow creates an intelligent browser automation agent that can:
- Start and manage browser sessions
- Navigate to URLs
- Click on elements (buttons, links)
- Type text into input fields
- Query and extract information from web pages
- Execute complex multi-step browsing tasks

## 🏗️ Workflow Architecture

```
Chat Interface → AI Agent → Browser Tools → Actions
                     ↓
            Google Gemini AI
                     ↓
    [Start_Browser | Load_URL | Click | Type | Query | End_Session]
```

## 🔧 Components

### 1. Chat Trigger
- **Type:** Public chat interface
- **Access:** Available via webhook URL
- **Mode:** Conversational AI

### 2. AI Agent
- **Model:** Google Gemini
- **Capabilities:** Browser automation with tool calling
- **System Prompt:** Configured as advanced web agent

### 3. Browser Tools

#### Start_Browser
- Initiates browser session
- Returns `sessionId` and `windowId`
- Required for all subsequent operations

#### Load_URL
- Navigates browser to specified URL
- Requires: `sessionId`, `windowId`, URL

#### Query
- Extracts information from current page
- Returns page content and context

#### Click
- Clicks on specified elements
- Useful for buttons, links, navigation

#### Type
- Types text into input fields
- Automatically presses Enter after typing

#### End_Session
- Properly closes browser session
- Must be called before responding to user

## 🚀 Setup Instructions

### Prerequisites
- n8n instance
- Google Gemini API key
- Airtop account (for browser automation)

### Installation Steps

1. **Import Workflow:**
   ```
   Workflows → Import from File → Select brwoser-search agent.json
   ```

2. **Configure Credentials:**
   
   **Google Gemini:**
   - Credentials → Add → Google PaLM API
   - Enter API key
   
   **Airtop (if using):**
   - Credentials → Add → Airtop API
   - Enter Airtop API key

3. **Activate Workflow:**
   - Toggle "Active"
   - Copy chat interface URL

## 📋 Usage Examples

### Example 1: Search Best Buy for Products

**User Input:**
```
Go to Best Buy and search for "gaming laptops under $1000"
```

**Agent Actions:**
1. Starts browser session
2. Loads https://www.bestbuy.com
3. Finds search bar
4. Types "gaming laptops under $1000"
5. Queries results
6. Returns product information
7. Ends session

### Example 2: Fill Out Form

**User Input:**
```
Go to example.com/contact and fill out the contact form with name "John" and message "Hello"
```

**Agent Actions:**
1. Starts browser
2. Loads URL
3. Types "John" in name field
4. Types "Hello" in message field
5. Clicks submit
6. Confirms submission
7. Ends session

### Example 3: Extract Data

**User Input:**
```
Visit wikipedia.org and tell me the population of New York City
```

**Agent Actions:**
1. Starts browser
2. Loads Wikipedia
3. Searches for NYC
4. Queries page for population data
5. Returns the information
6. Ends session

## 🎨 Customization

### Modify System Prompt

Edit the AI Agent system message to change behavior:

```javascript
// Add specific instructions
"You are an expert at e-commerce research..."

// Add domain constraints
"Only interact with trusted websites..."

// Add data format requirements
"Always return results in JSON format..."
```

### Add Custom Tools

You can extend the agent with additional tools:

```javascript
// Screenshot Tool
{
  name: "take_screenshot",
  description: "Captures current page",
  parameters: { sessionId, windowId }
}

// Wait Tool
{
  name: "wait",
  description: "Waits for element to load",
  parameters: { selector, timeout }
}
```

## 🔍 How It Works

### Agent Decision Flow

```mermaid
graph TD
    A[User Request] --> B{Agent Analyzes}
    B --> C[Start Browser]
    C --> D[Load URL]
    D --> E{Need to Interact?}
    E -->|Yes| F[Click/Type]
    E -->|No| G[Query Page]
    F --> G
    G --> H{Task Complete?}
    H -->|No| E
    H -->|Yes| I[End Session]
    I --> J[Return Result]
```

### Key Features

1. **Autonomous Navigation:** Agent decides which tools to use
2. **Context Awareness:** Maintains state across tool calls
3. **Error Handling:** Can retry or adjust approach
4. **Multi-Step Tasks:** Chains multiple actions together

## 🛠️ Troubleshooting

### Issue: Browser session fails to start
**Solution:**
- Verify Airtop credentials
- Check network connectivity
- Ensure sufficient API credits

### Issue: Agent can't find elements
**Solution:**
- Page may not be fully loaded - add wait time
- Check if website uses dynamic loading
- Verify element selectors are correct

### Issue: Query returns no data
**Solution:**
- Ensure page has loaded completely
- Check if content is behind authentication
- Verify target data exists on page

### Issue: Session doesn't close properly
**Solution:**
- Ensure End_Session tool is called
- Add timeout for automatic cleanup
- Check for errors in tool execution

## 🔐 Security Considerations

- **Limit Accessible Domains:** Restrict to trusted websites
- **Rate Limiting:** Prevent abuse with request limits
- **Session Timeouts:** Auto-close idle sessions
- **Data Privacy:** Don't store sensitive browsed data
- **Authentication:** Add auth to chat interface in production

## 📊 Performance Tips

1. **Optimize Tool Calls:** Minimize unnecessary actions
2. **Use Query Efficiently:** Extract all needed data at once
3. **Session Reuse:** Keep sessions alive for multiple tasks
4. **Parallel Processing:** Use multiple browser instances for bulk tasks

## 🎯 Use Cases

### E-Commerce
- Product research and comparison
- Price monitoring
- Inventory checking

### Data Collection
- Web scraping with complex interactions
- Form submissions
- Multi-page data extraction

### Testing
- Automated UI testing
- User flow validation
- Accessibility checking

### Monitoring
- Website health checks
- Content change detection
- Availability monitoring

## 📈 Future Enhancements

- [ ] Screenshot capture capability
- [ ] Cookie and session management
- [ ] Proxy support for geo-restricted content
- [ ] Advanced element selection (CSS/XPath)
- [ ] Form auto-fill from database
- [ ] Download file handling
- [ ] Multi-tab support
- [ ] JavaScript execution capability

## 📝 Advanced Configuration

### Custom Browser Profile
```javascript
// In browser start tool
{
  profileName: "custom-profile",
  userAgent: "Custom User Agent",
  viewport: { width: 1920, height: 1080 }
}
```

### Wait for Page Load
```javascript
// Add wait logic
waitForSelector: ".content-loaded",
timeout: 30000
```

### Handle Dynamic Content
```javascript
// Use query tool with retry
maxRetries: 3,
retryDelay: 2000
```

## 🤝 Integration Ideas

- Connect to Google Sheets for data export
- Integrate with Slack for notifications
- Combine with email sender for reports
- Link to database for persistent storage

---

**Created by:** Ahmad  
**Last Updated:** December 2025  
**n8n Version:** 1.0.0+  
**Dependencies:** Airtop API, Google Gemini API
