# Claude Document Analyzer

A Python-based document analysis tool that leverages Claude AI to automatically extract and analyze structured information from various document formats (PDF, HTML, TXT, DOCX, JSON).

## Overview

The Claude Document Analyzer is a Jupyter notebook application designed to process large batches of documents and extract targeted information using Claude's natural language understanding capabilities. It's particularly useful for research, data extraction, and document analysis workflows where you need to answer specific questions across multiple documents.

## Key Features

- **Multi-Format Support**: Processes PDF, HTML, TXT, DOCX, and JSON files
- **Batch Processing**: Automatically discovers and processes all documents in a nested folder structure
- **Claude Integration**: Uses Anthropic's Claude API for intelligent document analysis
- **Document Conversion**: Handles format conversion with intelligent content extraction
- **HTML Parsing**: Removes media, images, and unnecessary elements for clean text extraction
- **Structured Output**: Returns analysis results in JSON format for easy downstream processing
- **Excel Export**: Exports results to Excel spreadsheets for further analysis
- **Context Management**: Intelligently handles large documents with context preservation

## Workflow

### Step 1: Environment Setup
- Mount Google Drive (for Colab users)
- Install required dependencies (anthropic, PyMuPDF, beautifulsoup4, etc.)

### Step 2: API Configuration
- Configure Anthropic API credentials for Claude access

### Step 3: Document Discovery
- Recursively scan folders to identify all supported document types
- Index documents with automatic key generation and metadata tracking

### Step 4: Document Processing
- Convert different file formats to plain text
- Clean and normalize content (remove images, scripts, unnecessary HTML elements)
- Prepare documents for Claude analysis

### Step 5: Claude Analysis
- Send documents and custom prompts to Claude API
- Leverage Claude's capabilities to answer specific questions about each document
- Handle responses in JSON format for structured data extraction

### Step 6: Results Export
- Aggregate results across all processed documents
- Export findings to Excel spreadsheets
- Save raw Claude responses for validation and auditing

## Resources

- **Claude API**: Advanced language model for document understanding
- **PyMuPDF (fitz)**: PDF processing and text extraction
- **BeautifulSoup**: HTML parsing and content extraction
- **Readability**: Article content extraction and preprocessing
- **Pandas**: Data aggregation and Excel export
- **Python**: Core language

## Requirements

- Python 3.7+
- Anthropic API key
- Google Drive (for Colab environments)
- Required packages:
  - `anthropic`
  - `PyMuPDF`
  - `readability-lxml`
  - `beautifulsoup4`
  - `lxml`
  - `pandas`

## Installation & Usage

### In Google Colab

```python
# Mount Google Drive
from google.colab import drive
drive.mount('/content/drive')

# Install dependencies
!pip install anthropic PyMuPDF readability-lxml beautifulsoup4 lxml

# Set your API key
api_key = "your-anthropic-api-key"

# Point to your document folder
folder_path = "/content/drive/MyDrive/your_documents_folder"

# Define your analysis prompt
analysis_prompt = "Please extract key information from this document and return as JSON..."

# Run the notebook cells in sequence
```

## Document Processing Pipeline

Each document undergoes the following automated steps:

1. **Discovery**: Recursively scan folders and index all supported documents (PDF, HTML, TXT, DOCX, JSON)
   - Example: `Found 104 documents.`

2. **Load Document Text**: Convert document to plain text
   - PDFs: Extract text page-by-page using PyMuPDF
   - HTML: Clean content (remove media, images, scripts) and extract main article text using Readability
   - Other formats: Direct text extraction

3. **Send to Claude**: Transmit document text + custom analysis prompt to Claude API
   - Uses Claude Opus
   - Maintains context preservation for large documents

4. **Store Raw Response**: Save unprocessed Claude API response for audit trail
   - File format: JSON serialization of complete API response
   - Enables validation and error recovery

5. **Extract & Parse JSON**: Parse Claude's response to extract structured data
   - Removes formatting artifacts (backticks, markdown)
   - Returns clean JSON object with all question responses

6. **Save Structured Results**: Write parsed JSON to output file
   - Includes document metadata (FileKey, FilePath)
   - Ready for aggregation and analysis

7. **Aggregation & Export**: Combine results across all documents
   - Merge individual JSON responses into unified dataset
   - Export to Excel/CSV for further analysis
   - Preserves hierarchical question-answer structure

## Output Format

Results are returned as structured JSON objects containing:
- Document metadata (filename, path, index)
- Analysis results from Claude (custom fields based on your prompts)
- Processing metadata (timestamps, status indicators)

## Use Cases

- **Research**: Extract citations, methodologies, and findings from academic papers
- **News Analysis**: Analyze news articles for key topics, sentiment, and named entities
- **Legal Document Review**: Extract clauses, obligations, and key terms
- **Market Research**: Summarize reports and extract competitive intelligence
- **Content Analysis**: Categorize and tag documents for content management systems
- **Historical Analysis**: Analyze primary sources and extract structured data

## Real-World Example: Homelessness Research Study

This project was used to process **~500 documents** (news articles and reports) for academic research analyzing homelessness policy and interventions. The analysis employed a highly structured, multi-part prompt that demonstrates the sophistication possible with Claude Document Processor:

**Key Analysis Components:**
- **General Questions** (13 questions): Metadata extraction, word frequency analysis, sentiment scoring (-1 to 1 scale), and thematic summaries
- **Batch-Specific Analytics** (8 additional questions): Policy typology classification, intervention approach categorization, data source identification
- **Advanced Classification**: Documents categorized into response types:
  - Charitable Responses
  - Emergency Responses
  - Carceral Responses
  - Reformist Responses (soft/hard variants)
  - Abolitionist Responses

**Output Structure**: Hierarchical JSON format with 1,000+ data points extracted per document, enabling large-scale policy analysis and comparative research.

See `sample_prompt.txt` for the complete analysis framework used in this batch processing run.

## Configuration Options

The notebook supports customization of:
- Document types to process (PDF, HTML, TXT, etc.)
- Claude model parameters (max_tokens, system prompts)
- Analysis prompts (customize questions asked to each document)
- Output formats and export destinations
- Processing filters (exclude certain documents or folders)

## Project Status

This project is suitable for:
- Academic research and thesis data collection
- Enterprise document analysis workflows
- Content extraction and data pipeline preparation
- Large-scale document processing with AI assistance

## Notes

- Ensure your API rate limits account for batch document processing
- Large documents are processed with appropriate token limits
- HTML files are automatically cleaned to remove media and unnecessary styling
- All document processing is logged for auditing and validation

---

Built for efficient, AI-powered document analysis and information extraction.


# Sample Run
Found 104 documents in this batch.
Total Number of Files = 104

FileIndex: 0 Processing document: a-non-police-response-to-homelessness-in-sight_html_0 => Load Doc Text => Ask Claude => Store Raw Response => Convert to json => Store Json => Complete

FileIndex: 1 Processing document: biden-neo-liberalism-and-homelessness_html_1 => Load Doc Text => Ask Claude => Store Raw Response => Convert to json => Store Json => Complete

FileIndex: 2 Processing document: blackness-and-homelessness-intersect-in-san-francisco_html_2 => Load Doc Text => Ask Claude => Store Raw Response => Convert to json => Store Json => Complete

FileIndex: 3 Processing document: cart-a-compassionate-alternative-response-to-homelessness_html_3 => Load Doc Text => Ask Claude => Store Raw Response => Convert to json => Store Json => Complete
...

# Sample JSON Response Object:
```
{
   "General": {
       "Q1": {
           "Question": "Title",
           "Response": "Bay Area Homelessness New Urgency, New Solutions"
       },
       "Q2": {
           "Question": "Author",
           "Response": "Jeff Bellisario, Adrian Covert, Anna Sciaruto, and Estevan Lopez"
       },
       "Q3": {
           "Question": "Agency/Organisation",
           "Response": "Bay Area Council Economic Institute"
       },
       "Q4": {
           "Question": "Year Published",
           "Response": "June 2021"
       },
       "Q5": {
           "Question": "Word Count (the main body, excluding titles, headings, or footnotes)",
           "Response": "417"
       },
       "Q6_Sub1": {
           "Question": "Number of times 'homelessness' are mentioned",
           "Response": "6"
       },
       "Q6_Sub2": {
           "Question": "Number of times 'homeless' are mentioned",
           "Response": "4"
       },
       "Q6_Sub3": {
           "Question": "Number of times 'unhoused' are mentioned",
           "Response": "0"
       },
       "Q7_Sub1": {
           "Question": "A two-sentence description of Overall sentiment",
           "Response": "The report has a neutral to slightly positive sentiment. It objectively examines the potential of using shelter mandates to address the Bay Area's homelessness crisis while acknowledging the severity of the issue."
       },
       "Q7_Sub2": {
           "Question": "A numerical representation of the sentiment (-1 to 1)",
           "Response": "0.2"
       },
       "Q7_Sub3": {
           "Question": "A one-word assessment out of the 5 main possibilities (strongly negative, negative, neutral, positive, strongly positive)",
           "Response": "neutral"
       },
       "Q8": {
           "Question": "A 5-10 sentence summary",
           "Response": "This report by the Bay Area Council Economic Institute is a follow-up to their 2019 report on homelessness in the San Francisco Bay Area. It specifically examines the potential of using shelter mandates, also known as right to shelter policies, as a solution to the region's homelessness crisis. The report utilizes data from the U.S. Department of Housing and Urban Development's Point-in-Time (PIT) and Housing Inventory Counts (HIC). While the PIT count methodology likely undercounts the total homeless population, it provides a consistent measure across regions and years. The report aims to capture the true scale and regional nature of the Bay Area's homeless crisis."
       },
       "Q9": {
           "Question": "1-2 representative quotes",
           "Response": "1. \"In this report, we examine the potential for using shelter mandates, also known as right to shelter policies, to help solve the Bay Area's homelessness crisis.\"\n2. \"Due to its snapshot methodology, the PIT count only estimates the size the homeless population at one point in the year, and therefore is widely believed to significantly undercount the total number of people who will experience homelessness over the course of a single year.\""
       }
   },
   "Batch1": {
       "Q10": {
           "Question": "What kind of organisation wrote this report, NGO or Government?",
           "Response": "NGO"
       },
       "Q11": {
           "Question": "What are the common assessments of the homelessness crisis? (Categories: Scale, Causes, Effects, Typology, Sentiment towards unhoused people)",
           "Response": "Scale: The report acknowledges that the PIT count likely undercounts the true scale of homelessness in the Bay Area, as it only captures a snapshot at one point in the year."
       },
       "Q12": {
           "Question": "What are the proposed solutions to the homelessness crisis? (Categories: Policies, Funding, Actors, Ideology, Short-term vs Long-term)",
           "Response": "Policies: The report specifically examines the potential of using shelter mandates, also known as right to shelter policies, as a solution to the Bay Area's homelessness crisis."
       },
       "Q13": {
           "Question": "What typology does this report fit into?",
           "Response": "Reformist Responses (predominant)"
       },
       "Q14": {
           "Question": "What is the overall sentiment of the language? (Positive, negative, or neutral)",
           "Response": "Neutral"
       },
       "Q15": {
           "Question": "What kind of data is the report relying on?",
           "Response": "The report relies on data from the U.S. Department of Housing and Urban Development's Point-in-Time (PIT) and Housing Inventory Counts (HIC)."
       },
       "Q16": {
           "Question": "How is the data gathered?",
           "Response": "The PIT count data is gathered through a mandated count conducted by counties receiving federal funding related to homelessness. It is conducted during one night in January each year."
       }
   },
   "FileKey": "test_first_500_words_txt_2",
   "FilePath": "/content/drive/MyDrive/Colab_Resources/testData/test_folder/test_first_500_words.txt"
} 
```
