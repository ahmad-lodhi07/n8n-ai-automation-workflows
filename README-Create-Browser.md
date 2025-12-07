# 🖥️ Create Browser Session

A utility workflow for initializing and managing browser sessions using Airtop browser automation platform.

## 🎯 Purpose

This workflow is a helper/sub-workflow that:
- Creates new browser sessions with specific profiles
- Initializes browser windows
- Maintains session persistence
- Provides session IDs for other workflows to use

## 🏗️ Workflow Architecture

```
Execute Workflow Trigger → Create Session → Get Window Info → Return Data
                              (Airtop)         (Airtop)
```

## 🔧 Components

### 1. Execute Workflow Trigger
- **Type:** Sub-workflow trigger
- **Called by:** Other workflows that need browser sessions
- **Input Parameters:**
  - `url` - Initial URL to load (optional)
  - `profile_name` - Browser profile to use

### 2. Create a Session Node
- **Service:** Airtop
- **Profile:** "ahmad" (default, can be customized)
- **Configuration:**
  - Profile name: Persistent browser profile
  - Save on termination: Yes
  - Additional fields: Customizable

### 3. Get Window Info
- **Purpose:** Retrieves window ID and live view
- **Returns:**
  - `sessionId` - Browser session identifier
  - `windowId` - Browser window identifier
  - `liveView` - Optional live view URL

## 🚀 Setup Instructions

### Prerequisites
- n8n instance
- Airtop account and API key

### Installation Steps

1. **Import Workflow:**
   ```
   Workflows → Import from File → create browser.json
   ```

2. **Configure Airtop Credentials:**
   - Go to Credentials
   - Add new: Airtop API
   - Enter your Airtop API key
   - Save

3. **Connect Credential:**
   - Open "Create a session" node
   - Select your Airtop credentials
   - Save workflow

4. **Customize Profile:**
   - Edit `profileName` parameter
   - Set to your desired profile name
   - Default: "ahmad"

## 📋 Usage

### Called from Another Workflow

```javascript
// In another workflow, use "Execute Workflow" node
{
  "workflowId": "create-browser-workflow-id",
  "workflowInputs": {
    "url": "https://example.com",
    "profile_name": "my-profile"
  }
}
```

### Example Integration

```javascript
// Main workflow
1. Execute Workflow: "Create Browser"
   Input: { url: "https://google.com", profile_name: "ahmad" }
   
2. Receive Output:
   {
     sessionId: "sess_abc123",
     windowId: "win_xyz789",
     liveView: "https://view.airtop.ai/..."
   }

3. Use sessionId and windowId in subsequent browser actions
```

## 🎨 Customization

### Change Default Profile

```javascript
// In "Create a session" node
{
  profileName: "{{ $json.profile_name }}", // Dynamic from input
  saveProfileOnTermination: true,
  additionalFields: {
    // Add custom fields
  }
}
```

### Add Custom Browser Settings

```javascript
additionalFields: {
  viewport: { width: 1920, height: 1080 },
  userAgent: "Custom User Agent String",
  timezone: "America/New_York",
  locale: "en-US"
}
```

### Load Initial URL

```javascript
// Add HTTP Request node after window creation
{
  method: "POST",
  url: "https://api.airtop.ai/v1/windows/{{ $json.windowId }}/navigate",
  body: {
    url: "{{ $json.input.url }}"
  }
}
```

## 🔍 Output Schema

### Success Response

```json
{
  "sessionId": "sess_1234567890abcdef",
  "windowId": "win_0987654321fedcba",
  "liveView": "https://view.airtop.ai/session/...",
  "profileName": "ahmad",
  "status": "active",
  "createdAt": "2025-12-07T10:30:00Z"
}
```

### Error Response

```json
{
  "error": true,
  "message": "Failed to create session",
  "details": "API rate limit exceeded"
}
```

## 🛠️ Troubleshooting

### Issue: Session creation fails
**Causes:**
- Invalid Airtop API key
- Rate limit exceeded
- Insufficient credits

**Solutions:**
- Verify API key in credentials
- Check Airtop dashboard for limits
- Upgrade plan if needed

### Issue: Profile not found
**Causes:**
- Profile name doesn't exist
- Profile was deleted

**Solutions:**
- Create profile in Airtop dashboard
- Use existing profile name
- Set `createIfNotExists: true`

### Issue: Window creation timeout
**Causes:**
- Network connectivity issues
- Airtop service slowdown

**Solutions:**
- Increase node timeout
- Retry with exponential backoff
- Check Airtop status page

## 🔐 Security Best Practices

1. **Credential Management:**
   - Never hardcode API keys
   - Use n8n credential system
   - Rotate keys regularly

2. **Session Cleanup:**
   - Always terminate sessions when done
   - Set maximum session lifetime
   - Implement automatic cleanup

3. **Profile Isolation:**
   - Use separate profiles for different purposes
   - Don't share profiles across workflows
   - Clear cookies/storage periodically

## 📊 Performance Optimization

### Session Reuse
Instead of creating new sessions each time, reuse existing ones:

```javascript
// Check for existing session
if (existingSessionId && isValid(existingSessionId)) {
  return existingSessionId;
} else {
  createNewSession();
}
```

### Parallel Session Creation
For bulk operations, create multiple sessions in parallel:

```javascript
// Split items into batches
// Create sessions concurrently
// Distribute work across sessions
```

### Resource Cleanup
Implement automatic session termination:

```javascript
// Add to end of parent workflow
{
  operation: "terminate",
  sessionId: "{{ $json.sessionId }}"
}
```

## 🎯 Use Cases

### Web Scraping
```javascript
1. Create browser session
2. Navigate to target site
3. Extract data
4. Terminate session
```

### Automated Testing
```javascript
1. Create session with test profile
2. Run test scenarios
3. Capture screenshots
4. Cleanup session
```

### Form Automation
```javascript
1. Create session
2. Fill multiple forms
3. Submit and verify
4. Close session
```

## 📈 Advanced Features

### Session Persistence
```javascript
// Save session for later use
{
  saveProfileOnTermination: true,
  sessionTimeout: 3600 // 1 hour
}
```

### Custom Browser Configuration
```javascript
{
  profileName: "custom",
  additionalFields: {
    disableImages: true, // Faster loading
    blockAds: true,
    enableJavaScript: true,
    cookies: presetCookies
  }
}
```

### Multi-Window Support
```javascript
// Create multiple windows in same session
{
  sessionId: existingSessionId,
  createNewWindow: true
}
```

## 🔗 Integration with Other Workflows

### Browser Search Agent
Uses this workflow to initialize browser sessions before performing searches.

### Web Scraper
Calls this workflow to create isolated sessions for each scraping task.

### Testing Workflows
Uses different profiles for different test scenarios.

## 📝 Notes

- Default profile: "ahmad" - change to your needs
- Sessions automatically saved on termination
- Window info includes live view URL for debugging
- Can create multiple windows per session
- Profile settings persist across sessions

## 🤝 Related Workflows

- **Browser Search Agent:** Main consumer of this workflow
- **Web Scraper:** Uses sessions for data extraction
- **Automated Form Filler:** Creates sessions for form submissions

---

**Created by:** Ahmad  
**Last Updated:** December 2025  
**n8n Version:** 1.0.0+  
**Dependencies:** Airtop API
