# 🏛️ Texas Court Scraper (Claude Version)

Advanced court case scraper with AI-powered document analysis using Anthropic Claude, featuring Google Sheets integration for data management.

## 🎯 Purpose

This workflow provides comprehensive court case data collection and analysis from Texas Montgomery County courts:
- Automated case searching with flexible date ranges
- Session management with cookie handling
- Document parsing and extraction
- AI-powered analysis using Claude
- Direct export to Google Sheets
- Structured data output

## 🏗️ Workflow Architecture

```
Manual Trigger → Set Parameters → Load Homepage → Login Flow
                                                        ↓
              Export to Sheets ← AI Analysis ← Parse Cases ← Submit Search
                      ↓
            (Claude AI Processing)
```

## 🔧 Key Features

### 1. Court System Integration
- **Target:** Montgomery County, Texas (odyssey.mctx.org)
- **Session Management:** Cookie-based authentication
- **Form Handling:** Dynamic field extraction
- **Redirect Following:** Automatic navigation

### 2. Search Capabilities
- Date range filtering
- Case status filtering
- Custom query parameters
- Pagination support

### 3. AI Analysis (Claude)
- **Model:** Anthropic Claude (Sonnet/Opus)
- **Capabilities:**
  - Document summarization
  - Entity extraction
  - Legal analysis
  - Structured output

### 4. Google Sheets Export
- Automatic spreadsheet creation
- Real-time data sync
- Formatted columns
- Timestamp tracking

## 🚀 Setup Instructions

### Prerequisites
- n8n instance
- Anthropic Claude API key
- Google Sheets access (OAuth2)

### Installation Steps

1. **Import Workflow:**
   ```
   Workflows → Import from File → n8n-claude-scraperof Court texas.json
   ```

2. **Configure Anthropic Claude:**
   - Credentials → Add → Anthropic API
   - Enter Claude API key
   - Select model (claude-sonnet-3-5 recommended)
   - Save

3. **Configure Google Sheets:**
   - Credentials → Add → Google Sheets OAuth2
   - Complete OAuth flow
   - Grant spreadsheet access

4. **Set Parameters:**
   
   Edit "Set Parameters" node:
   ```javascript
   {
     "start_date": "11/01/2025",
     "end_date": "11/19/2025",
     "case_status": "1", // 1=Active, 2=Closed
     "sheet_id": "YOUR_GOOGLE_SHEET_ID_HERE"
   }
   ```

5. **Test Run:**
   - Click "Execute Workflow"
   - Verify data appears in Google Sheet
   - Check AI analysis quality

6. **Schedule (Optional):**
   - Add Schedule Trigger node
   - Set cron expression
   - Activate workflow

## 📋 Usage

### Manual Execution

```javascript
// In Set Parameters node
{
  "start_date": "12/01/2025",
  "end_date": "12/07/2025",
  "case_status": "1",
  "sheet_id": "1AbC123...xyz"
}
```

Click "Execute Workflow" → Results appear in Google Sheet

### Scheduled Daily Run

Add Schedule Trigger:
```javascript
{
  "rule": "0 2 * * *", // Daily at 2 AM
  "parameters": {
    "start_date": "{{ $now.minus({ days: 1 }).toFormat('MM/dd/yyyy') }}",
    "end_date": "{{ $now.toFormat('MM/dd/yyyy') }}",
    "case_status": "1",
    "sheet_id": "YOUR_SHEET_ID"
  }
}
```

### Bulk Historical Data

```javascript
// Process entire year
for (let month = 1; month <= 12; month++) {
  const start = `${month}/01/2025`;
  const end = `${month}/${getLastDay(month)}/2025`;
  
  executeWorkflow({
    start_date: start,
    end_date: end,
    case_status: "1",
    sheet_id: "YOUR_SHEET_ID"
  });
  
  await sleep(5000); // Rate limiting
}
```

## 🎨 Customization

### Change Date Format

```javascript
// Convert date format
function convertDate(date) {
  // From MM/DD/YYYY to DD-MM-YYYY
  const [month, day, year] = date.split('/');
  return `${day}-${month}-${year}`;
}
```

### Customize AI Analysis

```javascript
// In Claude AI node
const prompt = `
Analyze this court case document:

${documentText}

Extract:
1. Case summary (2-3 sentences)
2. All party names and roles
3. Key dates (filing, hearings, deadlines)
4. Legal claims and defenses
5. Monetary amounts
6. Current case status
7. Next scheduled events
8. Attorney information

Output as structured JSON.
`;
```

### Add Additional Filters

```javascript
// In search parameters
{
  "start_date": "01/01/2025",
  "end_date": "12/31/2025",
  "case_status": "1",
  "case_type": "Criminal", // Add case type filter
  "party_name": "Smith", // Add party filter
  "attorney": "Johnson" // Add attorney filter
}
```

### Customize Google Sheets Output

```javascript
// In Google Sheets node
{
  "operation": "append",
  "sheetId": "YOUR_SHEET_ID",
  "range": "Cases!A:Z",
  "values": [
    [
      caseNumber,
      filingDate,
      caseType,
      plaintiff,
      defendant,
      status,
      nextHearing,
      aiSummary,
      extractedAt
    ]
  ],
  "valueInputOption": "USER_ENTERED"
}
```

## 🔍 How It Works

### Detailed Process Flow

1. **Parameter Setup:**
   - User sets date range
   - Defines case status filter
   - Specifies Google Sheet ID

2. **Session Initialization:**
   - Load court homepage
   - Establish session cookies
   - Extract CSRF tokens and form data

3. **Navigate to Search:**
   - Access public search page
   - Maintain session state
   - Handle redirects

4. **Form Submission:**
   - Extract all form fields
   - Populate search criteria
   - Submit POST request
   - Handle ASPNET ViewState

5. **Parse Search Results:**
   - Extract case list from HTML
   - Parse table rows
   - Collect case URLs
   - Handle pagination

6. **Fetch Case Details:**
   - Visit each case page
   - Extract full document text
   - Download attachments (optional)
   - Collect metadata

7. **AI Analysis (Claude):**
   - Send document to Claude
   - Extract structured information
   - Generate summaries
   - Identify entities

8. **Export to Google Sheets:**
   - Format data rows
   - Append to spreadsheet
   - Add timestamps
   - Apply formatting

## 📊 Output Schema

### Google Sheets Columns

| Column | Description | Example |
|--------|-------------|---------|
| Case Number | Unique identifier | 25-CV-00123 |
| Filing Date | Date case filed | 2025-11-15 |
| Case Type | Type of case | Civil, Criminal, Family |
| Plaintiff | Filing party | John Doe |
| Defendant | Responding party | Jane Smith |
| Status | Current status | Active, Closed, Pending |
| Summary | AI-generated summary | Contract dispute regarding... |
| Key Dates | Important dates | Hearing: 2025-12-10 |
| Amounts | Financial figures | $50,000 damages |
| Attorney | Legal representation | Smith Law Firm |
| AI Analysis | Claude insights | High complexity case... |
| Extracted At | Timestamp | 2025-12-07 10:30:00 |

### JSON Output Structure

```json
{
  "caseNumber": "25-CV-00123",
  "filingDate": "2025-11-15",
  "caseType": "Civil",
  "status": "Active",
  "parties": {
    "plaintiff": {
      "name": "John Doe",
      "attorney": "Smith Law Firm",
      "contact": "john@email.com"
    },
    "defendant": {
      "name": "Jane Smith",
      "attorney": "Jones & Associates",
      "contact": "jane@email.com"
    }
  },
  "summary": "Contract dispute regarding alleged breach...",
  "keyDates": [
    {
      "date": "2025-12-10",
      "event": "Pre-trial hearing",
      "description": "Motion to dismiss arguments"
    }
  ],
  "amounts": [
    {
      "type": "Damages claimed",
      "amount": 50000,
      "currency": "USD"
    }
  ],
  "legalIssues": [
    "Breach of contract",
    "Negligence"
  ],
  "documents": [
    {
      "name": "Complaint",
      "filed": "2025-11-15",
      "pages": 12
    }
  ],
  "aiAnalysis": {
    "complexity": "Medium",
    "riskAssessment": "Moderate",
    "predictions": "Likely to settle",
    "keyFindings": "Strong evidence for plaintiff..."
  }
}
```

## 🛠️ Troubleshooting

### Issue: Session cookie expires
**Solutions:**
- Reduce delay between requests
- Implement session refresh logic
- Store cookies between steps
- Use cookie jar in HTTP nodes

### Issue: ViewState validation fails
**Solutions:**
- Ensure ViewState is extracted correctly
- Don't modify ViewState value
- Include EventValidation field
- Submit all hidden form fields

### Issue: Google Sheets quota exceeded
**Solutions:**
- Batch write operations
- Use Sheet API v4 batch update
- Add delays between writes
- Implement retry logic

### Issue: Claude API rate limiting
**Solutions:**
- Add delays between calls
- Use batch processing
- Implement exponential backoff
- Consider caching analyses

### Issue: HTML parsing errors
**Solutions:**
- Update CSS selectors (court site may change)
- Add fallback selectors
- Use XPath for complex queries
- Implement error handling

### Issue: Empty results returned
**Solutions:**
- Verify date range has cases
- Check case status filter
- Review search criteria
- Test search manually first

## 🔐 Legal & Ethical Considerations

⚠️ **Important Compliance:**

### Legal Use
- ✅ Public court records are generally accessible
- ✅ Comply with court system terms of use
- ✅ Respect robots.txt and rate limits
- ⚠️ Some jurisdictions restrict bulk downloading
- ⚠️ Check local laws before deploying

### Privacy Concerns
- Sensitive personal information may be present
- Comply with GDPR/CCPA if storing data
- Redact SSNs, account numbers if found
- Don't republish sealed documents
- Respect privacy of victims/minors

### Best Practices
1. **Rate Limiting:** 1-2 second delays minimum
2. **User Agent:** Identify your bot properly
3. **Off-Peak Hours:** Run during low-traffic times
4. **Caching:** Don't re-scrape same data
5. **Monitoring:** Check for blocking/errors
6. **Compliance:** Review with legal counsel

## 📈 Performance Optimization

### Parallel Processing

```javascript
// Process multiple cases simultaneously
const batchSize = 3;
const caseBatches = _.chunk(caseNumbers, batchSize);

for (const batch of caseBatches) {
  const results = await Promise.all(
    batch.map(caseNum => fetchAndAnalyze(caseNum))
  );
  
  await writeToSheets(results);
  await sleep(2000); // Rate limiting
}
```

### Incremental Updates

```javascript
// Only process new cases
const lastRunDate = getLastExecutionDate();
const newCases = await searchCases({
  start_date: lastRunDate,
  end_date: today
});

// Process only new cases
for (const case of newCases) {
  if (!isInSheet(case.number)) {
    await processCase(case);
  }
}
```

### Smart Caching

```javascript
// Cache AI analyses
const cacheKey = `case_${caseNumber}`;
const cached = await getCache(cacheKey);

if (cached && !isStale(cached)) {
  return cached.analysis;
}

const analysis = await analyzeWithClaude(document);
await setCache(cacheKey, analysis, ttl = 86400);
return analysis;
```

## 🎯 Use Cases

### Legal Research
- Track case law developments
- Monitor precedent changes
- Research judge rulings
- Analyze legal trends

### Due Diligence
- Background checks
- Litigation history
- Counterparty research
- Risk assessment

### Journalism
- Court reporting automation
- Public interest investigations
- Data journalism projects
- Transparency initiatives

### Academic Research
- Legal studies
- Statistical analysis
- Policy research
- Criminal justice studies

## 📈 Future Enhancements

- [ ] Multi-county support (statewide scraping)
- [ ] Document OCR for scanned PDFs
- [ ] Real-time case alerts
- [ ] Network graph of related cases
- [ ] Predictive analytics
- [ ] Natural language search
- [ ] Mobile app integration
- [ ] Automatic redaction of sensitive info
- [ ] Integration with legal research platforms
- [ ] Dashboard visualization

## 📝 Advanced Configuration

### Multi-County Setup

```javascript
const counties = [
  { name: 'Montgomery', url: 'https://odyssey.mctx.org' },
  { name: 'Harris', url: 'https://www.hcdistrictclerk.com' },
  { name: 'Dallas', url: 'https://www.dallascounty.org' }
];

for (const county of counties) {
  await scrapeCounty(county);
}
```

### Advanced AI Prompts

```javascript
const claudePrompt = `
You are an expert legal analyst reviewing court documents.

Document Details:
- Case Number: ${caseNumber}
- Court: ${courtName}
- Document Type: ${docType}

Full Text:
${documentText}

Analysis Required:
1. TLDR Summary (max 50 words)
2. Legal Issues Identified
3. Key Arguments (plaintiff & defendant)
4. Procedural Posture
5. Evidence Mentioned
6. Likely Outcome (with confidence %)
7. Comparable Case Citations
8. Risk Factors

Format: JSON with confidence scores for predictions.
`;
```

---

**Created by:** Ahmad  
**Last Updated:** December 2025  
**n8n Version:** 1.0.0+  
**Target:** Montgomery County, TX Court System  
**Dependencies:** Anthropic Claude API, Google Sheets API

⚠️ **Disclaimer:** This tool is for informational purposes. Always verify accuracy of scraped data. Court systems may change without notice. Use responsibly and in full compliance with applicable laws and regulations. Consult legal counsel regarding permissible uses.
