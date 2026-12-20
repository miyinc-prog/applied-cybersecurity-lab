# Content Dojo
## Content Orchestration, Document Processing & AI Application Development

[Portfolio Homepage](/) | [Professional Projects](/professional-projects/)

---

## Project Overview

Content Dojo is a Python-based content development and orchestration application designed to streamline the creation, organization and delivery of digital marketing and educational content.

The project combines document ingestion, knowledge-base preparation, modular processing, content templates and standardized file generation. A related AI-assisted design application, Em'Mya, supports the translation of marketing strategies and educational requirements into detailed page-design specifications.

**Project status:** Local processing and export functionality implemented and utilized. Live AI integration within Content Dojo remains a planned enhancement.

## Business Problem

Producing consistent digital content across multiple distribution channels requires substantial manual coordination between business strategy, copywriting, brand standards, visual design and publishing.

Content Dojo was developed to reduce repetitive content preparation tasks, maintain consistency and provide standardized deliverables for downstream publishing workflows.

## Role and Responsibilities

My responsibilities included:

- Python application development
- Modular application architecture
- Document ingestion and text extraction
- AI prompt and persona development
- Knowledge-base preparation
- Offline application testing
- HTML and CSS template development
- Automated file generation
- Integration of business and design requirements
- Application testing and troubleshooting

## Core Application Components

### Document Ingestion

The application extracts textual information from supporting PDF documents, including brand guidelines, business requirements and messaging frameworks.

Related development code also supports ingestion of Microsoft Word and plain-text documents for page-design workflows.

This approach consolidates reference material into application context for downstream processing.

### Content Creation and Governance Architecture

The application defines separate content creation and review responsibilities.

The content creation specifications support:

- Blog articles
- Social media content
- Infographic design prompts
- Short-form video outlines

A separate governance specification establishes brand consistency, language requirements and messaging standards.

The current offline implementation simulates AI responses to exercise the orchestration pipeline. Live content generation and substantive automated content validation within this engine remain planned enhancements.

### Document Generation and Export

Implemented functionality includes:

- Topic-based file naming
- Markdown document generation
- Plain-text document generation
- HTML and CSS document assembly
- Notebook-based file download controls
- Post-delivery temporary file cleanup

The current testing implementation generates channel-specific files using shared simulated content. Independent generation of each channel's content is part of the future live-agent integration.

### Em'Mya — Web and Funnel Design Assistant

Em'Mya is a related AI-assisted application responsible for translating structured marketing requirements and design frameworks into detailed page-design specifications.

Its documented implementation supports:

- Ingestion of design and copywriting frameworks
- Manual intake of marketing or curriculum payloads
- OpenAI API integration
- Page structure and layout recommendations
- Typography and color specifications
- Section-by-section copywriting
- Calls-to-action and interface element specifications
- Markdown wireframe document generation

Em'Mya produces implementation-ready design briefs for a human site builder rather than autonomously constructing and publishing websites.

## Application Architecture

### Content Dojo Processing Flow

1. Ingest business and messaging reference documents.
2. Prepare the application context and content requirements.
3. Submit a content topic to the local processing pipeline.
4. Exercise creation and governance stages using simulated responses.
5. Assemble content within predefined document templates.
6. Generate downloadable Markdown, text and HTML files.
7. Remove temporary working files following user confirmation.

### Em'Mya Design Workflow

1. Ingest design frameworks and reference documents.
2. Receive a marketing strategy or curriculum payload.
3. Perform AI-assisted interpretation of the supplied requirements.
4. Generate a structured page-design and copywriting document.
5. Deliver the document to a human site builder for implementation.

These workflows demonstrate complementary application capabilities without requiring a fully autonomous production architecture.

## Technologies and Tools

| Technology | Application |
|---|---|
| Python | Application logic and orchestration |
| Jupyter Notebook | Development and execution environment |
| PyPDF | PDF text extraction |
| python-docx | Word document ingestion |
| OpenAI API | Em'Mya AI-assisted design generation |
| HTML and CSS | Document presentation and layout |
| Markdown | Structured content and design specifications |
| JSON-LD | Structured website metadata example |
| Base64 | Notebook-based file download delivery |
| Systeme.io | Downstream human-led website implementation |

## Application Security and Data Management

Development considerations included:

- Local testing without live API dependencies in the Content Dojo engine
- Environment-variable-based credential configuration
- Separation of content processing and publishing responsibilities
- Filename sanitization
- Exception handling for document ingestion and processing
- Human confirmation before temporary file deletion

Temporary file deletion is a workspace cleanup mechanism and is not equivalent to cryptographically secure data erasure.

Future application hardening considerations include HTML output escaping, stronger input validation, secure credential management and review of generated content before publication.

## Results and Limitations

The application supported the development of approximately 15–20 landing pages, blog articles and social media content assets during business operations, based on firsthand project experience.

Available supporting materials include recorded notebook execution output, generated file-delivery controls, an AI-assisted wireframe generation workflow and a sample landing-page design specification.

The complete historical output collection is not currently available for independent verification.

## Planned Enhancements

- Live ChatGPT agent integration within Content Dojo
- Independent generation of channel-specific content
- Automated content governance and validation
- Enhanced integration between strategy, content creation and page-design workflows

## Professional Competencies Demonstrated

- Python application development
- Modular application architecture
- Document processing
- AI integration and prompt engineering
- Mock-response testing
- Content workflow orchestration
- HTML and CSS development
- File lifecycle management
- Human-in-the-loop system design
- Translation of business requirements into technical deliverables

## Supporting Evidence

Original project materials include Python notebooks, recorded execution logs, structured website metadata and a sample landing-page design specification.

Selected sanitized evidence and architecture diagrams will be added to this case study. Proprietary business frameworks, credentials and confidential application instructions are excluded from public disclosure.

---

[Return to Professional Projects](/professional-projects/) | [Return to Portfolio Homepage](/)
