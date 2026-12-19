# JSON Lead Engine
## AI-Assisted Data Processing, Validation & ETL Automation

[Portfolio Homepage](/) | [Professional Projects](/professional-projects/)

---

## Project Overview

The JSON Lead Engine is a Python-based data processing application developed to transform unstructured and semi-structured business contact information into standardized, enriched and CRM-compatible datasets.

The application combines deterministic data processing with large language model integration to address inconsistencies commonly encountered in externally sourced business data.

**Project status:** Implemented and previously utilized in business operations.

## Business Problem

Maintaining a consistent outbound business development operation requires a reliable supply of usable contact records.

The agency established an operational target of 100 contacts per salesperson per day, supported by a contact-frequency policy restricting repeated contact within a seven-day period.

Raw datasets frequently contained:

- Inconsistent business names
- Missing contact information
- Duplicate records
- Irrelevant interface metadata
- Malformed or unsuitable website URLs
- Inconsistent business classifications
- Unstructured business descriptions

Manually reviewing and preparing these datasets created an operational bottleneck.

## Project Objectives

- Automate batch processing of JSON datasets.
- Improve the quality and consistency of extracted records.
- Apply AI-assisted data enrichment where deterministic processing is insufficient.
- Reject records that fail defined data-quality requirements.
- Separate records according to available contact channels.
- Generate structured CSV files compatible with Airtable.

## Role and Responsibilities

My responsibilities included:

- Python application development
- Data extraction and transformation logic
- Regular expression development
- OpenAI API integration
- Data validation and quality-control logic
- Business classification logic
- Exception handling
- CSV export configuration
- CRM workflow integration
- Application testing and troubleshooting

## Application Architecture

The application follows an extraction, transformation and loading preparation architecture.

### Extraction

- Batch ingestion of local JSON files
- Parsing of dictionary and list-based data structures
- Extraction of business names, contact information, website URLs and descriptions
- Identification of relevant fields across inconsistent source structures

### Transformation

- Text normalization and removal of irrelevant interface artifacts
- Email and telephone pattern extraction
- Website URL cleansing and redirect decoding
- Business name recovery using available source information
- AI-assisted business name and type enrichment
- Rule-based business categorization

### Validation

- Rejection of records without usable contact information
- Rejection of unrecoverable business names
- Confidence-based filtering of phone-only records
- Detection of inappropriate business classifications
- Deduplication using combined email and telephone fields

### Output

The processed dataset is separated into two CSV files:

- Records containing email addresses
- Phone-only records

Both files are structured for subsequent import into Airtable.

## AI Integration

The application integrates the OpenAI API using GPT-4o-mini to assist with:

- Business name normalization
- Recovery of missing or inconsistently formatted business names
- Business type identification
- Contextual data enrichment
- Confidence classification

The application requests structured JSON responses and applies deterministic validation rules to the returned information before accepting records for export.

AI-generated classifications and confidence assessments are treated as enrichment signals rather than independent verification of business identity or contact accuracy.

## High-Level Data Flow

1. External business data acquisition
2. JSON file export
3. Python batch ingestion
4. Field extraction and data cleansing
5. AI-assisted enrichment
6. Rule-based validation
7. Deduplication and categorization
8. CSV generation
9. Airtable import
10. Downstream CRM and contact workflows

Data acquisition, contact-frequency enforcement and campaign execution are handled outside the Lead Engine itself.

## Technologies and Tools

| Technology | Application |
|---|---|
| Python | Application development and processing logic |
| Pandas | Data transformation, deduplication and CSV generation |
| OpenAI API | AI-assisted data enrichment |
| Jupyter Notebook | Development and execution environment |
| JSON | Input data and structured AI responses |
| Regular Expressions | Contact extraction and pattern matching |
| CSV | Standardized output format |
| Airtable | Downstream CRM data integration |
| Insurgent OS / PRSPT | Downstream workflow and campaign management |

## Documented Execution Results

A recorded application execution produced the following results:

| Output | Records |
|---|---:|
| Records with email addresses | 93 |
| Phone-only records | 11 |
| Total exported records | 104 |

These results represent one documented processing batch rather than a validated daily throughput benchmark.

## Application Security and Data Integrity

Development considerations included:

- Environment-variable-based API credential access
- Filtering of unsuitable URL patterns and embedded data URI content
- Validation of AI-generated records
- Exception handling for file-processing and AI integration failures
- Duplicate-record reduction
- Separation of data processing from downstream CRM operations

Additional security improvement opportunities include stricter output-schema validation, data minimization before external AI processing, identifier normalization, protection against CSV formula injection and preservation of existing contact-suppression records during CRM imports.

## Limitations

- Pattern-based contact extraction does not independently establish contact deliverability.
- AI-generated classifications may require manual verification.
- Deduplication is limited to the configured matching fields within the processing batch.
- Contact-frequency enforcement, unsubscribe processing and do-not-contact management are responsibilities of downstream systems.
- The notebook-based application does not independently automate the entire data acquisition or CRM import process.

## Professional Competencies Demonstrated

- Python application development
- Applied AI integration
- ETL pipeline development
- Data quality management
- Structured and semi-structured data processing
- Business process automation
- API integration
- Application troubleshooting
- Data integrity and security awareness

## Supporting Evidence

Original development materials include the Python Jupyter Notebook and recorded application execution output.

Sanitized code excerpts, synthetic sample datasets and architectural diagrams may be provided as supporting evidence. Actual contact records, API credentials and sensitive business information are excluded from public disclosure.

---

[Return to Professional Projects](/professional-projects/) | [Return to Portfolio Homepage](/)
