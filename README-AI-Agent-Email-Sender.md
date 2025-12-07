# 📧 AI Agent Email Sender

An intelligent email automation workflow powered by Google Gemini AI that drafts and sends professional emails based on user instructions.

## 🎯 Purpose

This workflow acts as an AI-powered email assistant that can:
- Look up contact information for recipients
- Draft professional emails based on your instructions
- Automatically send emails with proper formatting
- Sign off emails as "Ahmad"

## 🏗️ Workflow Architecture

```
Webhook (POST) → AI Agent → Email Tools → Response
                     ↓
            Google Gemini AI
                     ↓
         [contactData | sendEmail]
```

## 🔧 Components

### 1. Webhook Trigger
- **Type:** POST endpoint
- **Path:** `/send_email`
- **Expected Input:**
  ```json
  {
    "to": "John Doe",
    "emailContent": "Request to schedule a meeting"
  }
  ```

### 2. AI Agent
- **Model:** Google Gemini Chat Model
- **System Prompt:** Configured to act as professional email assistant
- **Tools Available:**
  - `contactData`: Retrieves email addresses by name
  - `sendEmail`: Composes and sends emails

### 3. Response Node
Returns confirmation of email sent

## 🚀 Setup Instructions

### Prerequisites
- n8n instance (self-hosted or cloud)
- Google Gemini API key

### Installation Steps

1. **Import Workflow:**
   - Open n8n
   - Go to Workflows → Import from File
   - Select `AI Agent email Sender.json`

2. **Configure Google Gemini Credentials:**
   - Go to Credentials
   - Add new credential: "Google PaLM API"
   - Enter your Gemini API key
   - Save

3. **Connect Credentials:**
   - Open the "Google Gemini Chat Model" node
   - Select your Gemini credentials
   - Save

4. **Activate Workflow:**
   - Click the "Active" toggle
   - Note the webhook URL

## 📋 Usage

### Via Webhook (API Call)

```bash
curl -X POST https://your-n8n-instance.com/webhook/send_email \
  -H "Content-Type: application/json" \
  -d '{
    "to": "Jane Smith",
    "emailContent": "Follow up on the proposal we discussed last week"
  }'
```

### Via n8n Test

1. Open workflow in n8n
2. Click "Execute Workflow"
3. Check execution output

## 🎨 Customization

### Modify Email Signature
Edit the system message in the AI Agent node to change the signature:
```
...before sending, sign off as "Your Name"...
```

### Add More Tools
You can extend the AI agent with additional tools:
- Database lookup for contact details
- Calendar integration for scheduling
- Document attachment from cloud storage

### Change Email Service
Currently uses the `sendEmail` tool. You can replace with:
- Gmail API node
- Outlook Email node
- SendGrid node
- Custom SMTP

## 🔍 How It Works

1. **Webhook receives request** with recipient name and email content
2. **AI Agent analyzes the instruction** and determines actions needed
3. **Agent calls contactData tool** to find recipient's email address
4. **Agent drafts professional email** based on the content provided
5. **Agent calls sendEmail tool** to send the composed email
6. **Response sent back** to webhook caller confirming completion

## 🛠️ Troubleshooting

### Issue: Webhook not triggering
- Ensure workflow is **Active**
- Check the webhook URL is correct
- Verify you're using POST method

### Issue: AI not drafting email properly
- Check Gemini API key is valid
- Review system prompt for clarity
- Increase model temperature for more creative responses

### Issue: Email not sending
- Verify `sendEmail` tool is properly configured
- Check email credentials are valid
- Ensure recipient email exists

## 📊 Example Responses

### Input:
```json
{
  "to": "Sarah Johnson",
  "emailContent": "Confirm attendance for tomorrow's board meeting"
}
```

### Output (AI-Generated Email):
```
To: sarah.johnson@company.com
Subject: Board Meeting Confirmation

Dear Sarah,

I hope this email finds you well. I wanted to confirm your attendance for tomorrow's board meeting scheduled at 10:00 AM.

Please let me know if you have any questions or if you need any materials prepared in advance.

Looking forward to seeing you there.

Best regards,
Ahmad
```

## 🔐 Security Notes

- Never hardcode API keys in the workflow
- Use n8n's credential system
- Consider rate limiting on the webhook
- Add authentication to webhook in production
- Use environment variables for sensitive data

## 📈 Future Enhancements

- [ ] Add email templates for common scenarios
- [ ] Integrate with CRM for contact lookup
- [ ] Add support for email attachments
- [ ] Implement email tracking
- [ ] Add scheduling capability
- [ ] Support for bulk email sending
- [ ] Email validation before sending

## 📝 Notes

- Default signature is "Ahmad" - customize as needed
- AI adapts tone based on context
- Works best with clear, concise instructions
- Can handle multiple recipients if tool is configured

## 🤝 Contributing

Feel free to fork and customize this workflow for your needs. Share improvements via pull requests!

---

**Created by:** Ahmad  
**Last Updated:** December 2025  
**n8n Version:** 1.0.0+
