# 🔋 HBS Lead Generation System

Agentic AI-powered lead generation system for battery industry businesses with automated web search, data extraction, and personalized email outreach.

## 🎯 Purpose

This workflow automates the entire lead generation pipeline for battery-related businesses:
- AI-powered web search for potential leads
- Automated contact information extraction
- Intelligent lead classification (suppliers vs. repair shops)
- Personalized email generation and sending
- Parallel CSV export and email delivery
- Complete hands-free operation

## 🏗️ Workflow Architecture

```
Manual Trigger → Set Input → AI Agent → Web Search Tool
                                 ↓
                         Data Extractor Tool
                                 ↓
                         Decision Router
                        /                \
                Suppliers              Repair Shops
                      \                /
                    Parallel Processing
                      /            \
              CSV Export      Email Writer → Gmail Send
```

## 🔧 Key Features

### 1. AI Agent with Tool-Calling
- **Model:** Google Gemini with function calling
- **Autonomous decision-making**
- **Multi-tool orchestration**
- **Context-aware processing**

### 2. Web Search Tool
- **Provider:** Serper.dev
- **Capabilities:**
  - Google search integration
  - Business discovery
  - Contact information finding
  - Real-time web data

### 3. Data Extractor
- Scrapes business websites
- Extracts contact details (email, phone)
- Parses company information
- Validates data quality

### 4. Intelligent Router
- Classifies leads by type
- Routes to appropriate workflow branch
- Enables targeted messaging
- Parallel processing for efficiency

### 5. Email Writer
- AI-generated personalized emails
- Context-aware messaging
- Professional tone
- Customizable templates

### 6. Automated Sending
- Gmail integration
- Bulk sending capability
- Delivery tracking
- Rate limiting

## 🚀 Setup Instructions

### Prerequisites
- n8n instance
- Google Gemini API key
- Serper.dev API key
- Gmail OAuth2 credentials

### Installation Steps

1. **Import Workflow:**
   ```
   Workflows → Import from File → HBS lead generation.json
   ```

2. **Configure API Keys:**

   **Google Gemini:**
   - Credentials → Google PaLM API
   - Enter API key

   **Serper.dev:**
   - Sign up at serper.dev
   - Get API key
   - Add to "Web Search Tool" node

   **Gmail:**
   - Credentials → Gmail OAuth2
   - Complete OAuth flow
   - Grant send email permissions

3. **Customize Input:**
   
   Edit "Set Input" node:
   ```javascript
   {
     "instruction": "Find battery suppliers in California",
     "num_leads": 10,
     "company_name": "USA Battery Solutions",
     "company_description": "We specialize in refurbished batteries..."
   }
   ```

4. **Test Run:**
   - Click "Execute Workflow"
   - Review found leads
   - Check generated emails
   - Verify CSV export

5. **Activate:**
   - Toggle "Active" for production use

## 📋 Usage

### Basic Usage

1. **Open Workflow**
2. **Modify Input Parameters:**
   ```javascript
   {
     "instruction": "Find automotive battery distributors in Texas",
     "num_leads": 20,
     "company_name": "Your Company Name",
     "company_description": "Brief description of your business"
   }
   ```
3. **Execute**
4. **Review Results:**
   - CSV file with all leads
   - Emails sent automatically

### Advanced Usage

#### Custom Search Query
```javascript
{
  "instruction": "Find industrial battery repair shops in the Northeast specializing in forklift batteries",
  "num_leads": 15,
  "target_region": "NY, MA, CT",
  "business_type": "repair_shop"
}
```

#### Multiple Campaigns
```javascript
// Campaign 1: Suppliers
{
  "instruction": "Find battery wholesalers in California",
  "num_leads": 50,
  "email_template": "partnership"
}

// Campaign 2: Repair Shops
{
  "instruction": "Find battery repair services in Texas",
  "num_leads": 30,
  "email_template": "supply"
}
```

## 🎨 Customization

### Modify Search Criteria

```javascript
// In AI Agent system prompt
"Focus on businesses that:
- Have been in business 5+ years
- Have physical locations
- Serve commercial clients
- Have websites with contact info"
```

### Customize Email Templates

```javascript
// Edit Email Writer node
const emailTemplates = {
  supplier: `
    Subject: Partnership Opportunity - ${companyName}
    
    Dear ${contactName},
    
    I came across ${theirCompany} and was impressed by your 
    battery supply operations...
  `,
  repair: `
    Subject: Quality Battery Supply for ${theirCompany}
    
    Hi ${contactName},
    
    As a battery repair specialist, you understand the importance
    of reliable supply partners...
  `
};
```

### Change Lead Classification Logic

```javascript
// In Decision Router node
function classifyLead(business) {
  if (business.name.includes('wholesale') || 
      business.name.includes('distributor')) {
    return 'supplier';
  } else if (business.name.includes('repair') || 
             business.name.includes('service')) {
    return 'repair_shop';
  }
  return 'general';
}
```

### Add Data Validation

```javascript
// Filter out invalid leads
const validLeads = leads.filter(lead => 
  lead.email && 
  lead.email.includes('@') &&
  lead.phone &&
  lead.website
);
```

## 🔍 How It Works

### Detailed Workflow

1. **User Input:**
   - Provide search instruction
   - Set lead quantity
   - Specify company details

2. **AI Agent Analysis:**
   - Agent interprets instruction
   - Determines search strategy
   - Plans tool usage sequence

3. **Web Search:**
   - Agent calls Serper.dev API
   - Searches for businesses
   - Collects URLs and basic info

4. **Data Extraction:**
   - Agent visits each website
   - Scrapes contact information
   - Extracts company details
   - Validates data quality

5. **Lead Classification:**
   - Router analyzes business type
   - Categorizes as supplier/repair/other
   - Routes to appropriate branch

6. **Parallel Processing:**
   - **Branch A:** Export to CSV
     - Formats data
     - Creates spreadsheet
     - Saves to specified location
   
   - **Branch B:** Email Generation
     - AI writes personalized emails
     - Customizes for recipient type
     - Professional formatting

7. **Email Sending:**
   - Gmail node sends emails
   - Rate limited to avoid spam flags
   - Tracks delivery status

## 📊 Output Schema

### Lead Data Structure

```json
{
  "companyName": "ABC Battery Supply",
  "contactName": "John Smith",
  "email": "john@abcbattery.com",
  "phone": "+1-555-0123",
  "website": "https://abcbattery.com",
  "address": "123 Main St, Los Angeles, CA",
  "businessType": "supplier",
  "specialization": "Automotive batteries",
  "foundVia": "Google search",
  "dataQuality": "high",
  "extractedAt": "2025-12-07T10:30:00Z"
}
```

### CSV Export Format

```csv
Company Name,Contact Person,Email,Phone,Website,Type,Specialization,Notes
ABC Battery Supply,John Smith,john@abcbattery.com,+1-555-0123,https://abcbattery.com,Supplier,Automotive,Direct contact found
XYZ Repair Shop,Jane Doe,jane@xyzrepair.com,+1-555-0456,https://xyzrepair.com,Repair,Industrial,Website form only
```

## 🛠️ Troubleshooting

### Issue: No leads found
**Solutions:**
- Broaden search criteria
- Try different keywords
- Check different geographic regions
- Verify Serper.dev API key is valid

### Issue: Invalid email addresses
**Solutions:**
- Improve email extraction regex
- Add email validation step
- Use email verification API
- Manual review before sending

### Issue: Emails going to spam
**Solutions:**
- Warm up Gmail account gradually
- Personalize emails more
- Avoid spam trigger words
- Add unsubscribe link
- Verify domain reputation

### Issue: Rate limiting
**Solutions:**
- Add delays between requests
- Reduce concurrent operations
- Use multiple API keys
- Implement exponential backoff

### Issue: AI generates poor emails
**Solutions:**
- Refine system prompt
- Provide more context
- Add examples in prompt
- Increase model temperature
- Use few-shot learning

## 🔐 Best Practices

### Email Compliance
- ✅ Include company name and contact
- ✅ Provide unsubscribe option
- ✅ Respect CAN-SPAM Act requirements
- ✅ Don't use misleading subject lines
- ✅ Honor opt-out requests promptly

### Data Privacy
- Only collect publicly available information
- Store data securely
- Comply with GDPR/CCPA if applicable
- Provide data deletion on request
- Don't share data with third parties

### Rate Limiting
- Respect API rate limits
- Don't overwhelm target websites
- Space out email sends
- Monitor for blocks/bans
- Use delays between operations

## 📈 Performance Optimization

### Parallel Processing
```javascript
// Process leads in batches
const batchSize = 5;
const batches = _.chunk(leads, batchSize);

for (const batch of batches) {
  await Promise.all(
    batch.map(lead => extractContactInfo(lead))
  );
  await sleep(2000); // Rate limiting
}
```

### Caching
```javascript
// Cache search results
const cacheKey = `search_${searchQuery}`;
const cached = getCache(cacheKey);

if (cached && !isExpired(cached)) {
  return cached.data;
}
```

### Smart Retries
```javascript
// Retry failed extractions
async function extractWithRetry(url, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await extract(url);
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await sleep(1000 * Math.pow(2, i)); // Exponential backoff
    }
  }
}
```

## 🎯 Use Cases

### B2B Sales
- Lead generation for sales teams
- Market research
- Competitor analysis
- Territory planning

### Partnerships
- Find distribution partners
- Identify supplier opportunities
- Discover collaboration prospects
- Build referral networks

### Market Research
- Industry landscape mapping
- Competitor identification
- Market size estimation
- Trend analysis

## 📈 Future Enhancements

- [ ] LinkedIn integration for contacts
- [ ] CRM auto-sync (Salesforce, HubSpot)
- [ ] Lead scoring system
- [ ] Follow-up sequence automation
- [ ] A/B testing for email templates
- [ ] Phone number validation
- [ ] Social media profile finding
- [ ] Company size/revenue estimation
- [ ] Decision maker identification
- [ ] Meeting scheduler integration

## 📝 Advanced Configuration

### Custom AI Instructions

```javascript
const agentInstructions = `
You are a B2B lead generation specialist for the battery industry.

Your task:
1. Search for businesses matching criteria
2. Visit their websites
3. Extract key decision-makers
4. Find direct contact information
5. Assess lead quality (1-10)
6. Categorize by business type

Quality criteria:
- Website has professional appearance
- Contact info easily accessible
- Business has been active recently
- Relevant to battery industry
- Serves commercial clients

Output structured JSON for each lead.
`;
```

### Multi-Channel Outreach

```javascript
// Add LinkedIn, Twitter
{
  email: extractedEmail,
  linkedin: findLinkedInProfile(companyName),
  twitter: findTwitterHandle(companyName),
  phone: extractedPhone
}
```

---

**Created by:** Ahmad  
**Last Updated:** December 2025  
**n8n Version:** 1.0.0+  
**Dependencies:** Google Gemini, Serper.dev, Gmail API

⚠️ **Compliance Note:** Always follow email marketing laws and regulations. Respect opt-out requests and maintain professional communication standards.
