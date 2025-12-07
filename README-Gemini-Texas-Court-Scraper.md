# 🏛️ Gemini Texas Court Scraper

AI-powered court case document analyzer for Montgomery County, Texas, using Google Gemini for intelligent document processing.

## 🎯 Purpose

This workflow automates the collection and analysis of court case data from Montgomery County's Odyssey court system, featuring:
- Automated court case searching by date range
- Case status filtering
- Document scraping and parsing
- AI-powered document analysis using Google Gemini
- Structured data extraction

## 🏗️ Workflow Architecture

```
Manual Trigger → Load Homepage → Go to Search Page → Extract Form Data
                                                            ↓
                  Process Results ← Submit Search ← Build Form Request
                          ↓
              AI Document Analysis (Gemini) → Structured Output
```

## 🔧 Key Features

### 1. Court Case Search
- **Target:** Montgomery County, Texas (odyssey.mctx.org)
- **Search Type:** Date range based
- **Filters:** Case status, filing date
- **Session Management:** Cookie-based authentication

### 2. Data Extraction
- Case numbers and types
- Filing dates and parties
- Document metadata
- Case status and updates

### 3. AI Analysis
- **Model:** Google Gemini
- **Capabilities:**
  - Document summarization
  - Entity extraction (names, dates, amounts)
  - Legal issue identification
  - Key findings extraction

### 4. Output
- Structured JSON/CSV format
- Case summaries
- Important dates and deadlines
- Party information

## 🚀 Setup Instructions

### Prerequisites
- n8n instance
- Google Gemini API key
- Network access to odyssey.mctx.org

### Installation Steps

1. **Import Workflow:**
   ```
   Workflows → Import from File → gemini-texas court scraper.json
   ```

2. **Configure Google Gemini:**
   - Credentials → Add → Google PaLM API
   - Enter Gemini API key
   - Save

3. **Set Search Parameters:**
   ```javascript
   {
     "start_date": "11/01/2025",
     "end_date": "11/19/2025",
     "case_status": "1" // 1=Active, 2=Closed, etc.
   }
   ```

4. **Activate Workflow:**
   - Review parameters
   - Click "Execute Workflow" to test
   - Toggle "Active" for scheduled runs

## 📋 Usage

### Manual Execution

1. Open workflow in n8n
2. Modify date range in Manual Trigger node:
   ```json
   {
     "start_date": "MM/DD/YYYY",
     "end_date": "MM/DD/YYYY",
     "case_status": "1"
   }
   ```
3. Click "Execute Workflow"
4. Review results in output

### Scheduled Execution

Add a Schedule Trigger node:
```javascript
{
  "rule": "0 0 * * *", // Daily at midnight
  "parameters": {
    "start_date": "{{ $today.minus({ days: 1 }).toFormat('MM/dd/yyyy') }}",
    "end_date": "{{ $today.toFormat('MM/dd/yyyy') }}"
  }
}
```

## 🎨 Customization

### Change Date Range

```javascript
// In Manual Trigger node
{
  "start_date": "01/01/2025",
  "end_date": "12/31/2025",
  "case_status": "1"
}
```

### Filter by Case Type

Add to search parameters:
```javascript
{
  "caseType": "Criminal", // Criminal, Civil, Family, etc.
  "caseCategory": "Felony"
}
```

### Customize AI Analysis

Edit the AI Agent prompt:
```javascript
systemMessage: `
Analyze this court document and extract:
1. Case summary in 2-3 sentences
2. Key parties involved
3. Important dates and deadlines
4. Financial amounts mentioned
5. Legal issues identified
6. Next scheduled events

Format as JSON.
`
```

### Export Options

Add export nodes:
```javascript
// Google Sheets
{
  "spreadsheetId": "your-sheet-id",
  "range": "Cases!A1"
}

// CSV Export
{
  "fileName": "court-cases-{{ $today.toFormat('yyyy-MM-dd') }}.csv",
  "delimiter": ","
}
```

## 🔍 How It Works

### Step-by-Step Process

1. **Initialize Session:**
   - Load Montgomery County court homepage
   - Establish cookie session
   - Extract CSRF tokens

2. **Navigate to Search:**
   - Access public search interface
   - Extract form parameters and hidden fields

3. **Build Search Request:**
   - Construct POST request with date range
   - Include case status filters
   - Add required form tokens

4. **Submit Search:**
   - Send search query
   - Handle pagination if needed
   - Maintain session cookies

5. **Parse Results:**
   - Extract case list from HTML
   - Parse case numbers and metadata
   - Follow links to case details

6. **AI Analysis:**
   - Send document text to Gemini
   - Extract structured information
   - Summarize findings

7. **Format Output:**
   - Structure data as JSON/CSV
   - Add timestamps and metadata
   - Prepare for export

## 📊 Output Schema

### Case Data Structure

```json
{
  "caseNumber": "25-CV-00123",
  "filingDate": "2025-11-15",
  "caseType": "Civil",
  "status": "Active",
  "plaintiff": "John Doe",
  "defendant": "Jane Smith",
  "summary": "Contract dispute regarding...",
  "keyDates": [
    {
      "date": "2025-12-10",
      "event": "Hearing scheduled",
      "description": "Pre-trial conference"
    }
  ],
  "amounts": [
    {
      "type": "Damages claimed",
      "amount": "$50,000"
    }
  ],
  "documents": [
    {
      "name": "Complaint",
      "date": "2025-11-15",
      "type": "Initial filing"
    }
  ],
  "aiAnalysis": {
    "legalIssues": ["Breach of contract", "Negligence"],
    "keyFindings": "...",
    "riskAssessment": "Medium"
  }
}
```

## 🛠️ Troubleshooting

### Issue: Unable to access court website
**Solutions:**
- Check network connectivity
- Verify odyssey.mctx.org is accessible
- Check for IP blocking or rate limiting
- Use proxy if needed

### Issue: Session expires during scraping
**Solutions:**
- Reduce delay between requests
- Refresh session cookies periodically
- Implement session keep-alive

### Issue: Form submission fails
**Solutions:**
- Verify all required fields are populated
- Check CSRF tokens are current
- Review form field names (may change)
- Inspect HTML for field updates

### Issue: AI analysis returns incomplete data
**Solutions:**
- Improve AI prompt specificity
- Increase Gemini model temperature for creativity
- Provide more context in prompt
- Use function calling for structured output

### Issue: Pagination not working
**Solutions:**
- Check for pagination elements
- Implement page counter
- Handle "Next" button clicks
- Add delay between pages

## 🔐 Legal and Ethical Considerations

⚠️ **Important:**
- This data is **public record** but verify terms of use
- Respect website robots.txt and rate limits
- Don't overwhelm the court system with requests
- Use responsibly for legitimate purposes only
- Consider privacy implications of collected data
- Comply with applicable data protection laws

### Best Practices:
1. Add delays between requests (1-2 seconds minimum)
2. Identify your bot with proper User-Agent
3. Cache results to minimize duplicate requests
4. Run during off-peak hours
5. Implement exponential backoff on errors

## 📈 Performance Optimization

### Reduce API Calls
```javascript
// Cache results
if (caseAlreadyProcessed(caseNumber)) {
  return cachedData;
}
```

### Batch Processing
```javascript
// Process multiple cases in parallel
const batches = _.chunk(cases, 5);
for (const batch of batches) {
  await Promise.all(batch.map(processCase));
  await sleep(2000); // Rate limiting
}
```

### Optimize AI Usage
```javascript
// Only analyze new or updated documents
if (document.lastModified > lastCheckDate) {
  analyzeWithAI(document);
}
```

## 🎯 Use Cases

### Legal Research
- Track case law developments
- Monitor specific case types
- Identify legal trends

### Compliance Monitoring
- Track regulatory cases
- Monitor enforcement actions
- Identify compliance risks

### Business Intelligence
- Competitor litigation tracking
- Market risk assessment
- Due diligence research

### Journalism
- Court reporting automation
- Public interest case tracking
- Data-driven investigations

## 📈 Future Enhancements

- [ ] Multi-county support
- [ ] Real-time alerts for case updates
- [ ] Advanced search filters
- [ ] Document OCR for scanned PDFs
- [ ] Integration with legal databases
- [ ] Natural language search interface
- [ ] Automatic case classification
- [ ] Predictive outcome analysis
- [ ] Network graph of related cases

## 📝 Advanced Configuration

### Custom Search Criteria

```javascript
{
  "dateType": "filing", // filing, disposition, etc.
  "startDate": "01/01/2025",
  "endDate": "12/31/2025",
  "caseType": ["Criminal", "Civil"],
  "status": "Active",
  "partyName": "Smith",
  "attorneyName": "Johnson"
}
```

### Document Filtering

```javascript
// Only process certain document types
const relevantDocs = documents.filter(doc => 
  ['Motion', 'Order', 'Judgment'].includes(doc.type)
);
```

### AI Prompt Engineering

```javascript
const prompt = `
You are a legal analyst reviewing court documents.

Document: ${documentText}

Task: Extract and structure the following:
1. Case parties (plaintiff, defendant, attorneys)
2. Key allegations or claims
3. Relief sought
4. Important dates and deadlines
5. Monetary amounts
6. Legal citations
7. Procedural status

Output as JSON with confidence scores for each field.
`;
```

## 🤝 Related Workflows

- **Claude Court Scraper:** Alternative version using Claude AI
- **Lead Generation:** Can be adapted for business data
- **Email Sender:** Send alerts for new cases

---

**Created by:** Ahmad  
**Last Updated:** December 2025  
**n8n Version:** 1.0.0+  
**Target Site:** Montgomery County, Texas Odyssey System  
**Dependencies:** Google Gemini API

⚠️ **Disclaimer:** Always verify scraped data accuracy. Court systems may update their interfaces without notice. Use responsibly and in compliance with applicable laws and regulations.
