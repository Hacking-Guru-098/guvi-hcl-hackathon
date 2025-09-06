# AI Research Agent - System Design Document

## 1. Overview

The AI Research Agent is a smart research assistant that automates web search, content extraction, summarization, and citation for any given topic. This document outlines the system design for modifying the existing backend and creating a new frontend to implement the features described in the Product Requirements Document.

### 1.1 Purpose
Transform the existing chatbot backend into a research agent that can:
- Perform web searches using external APIs
- Extract content from web pages
- Generate summaries using LLMs
- Create citations with source tracking
- Provide export capabilities

### 1.2 Current System Analysis
The existing system is a RAG chatbot with:
- Gradio interface for chat interactions
- Retrieval-Augmented Generation using ChromaDB
- OpenAI for response generation
- Gemini for response evaluation
- User email recording functionality

### 1.3 Design Approach
We will modify the existing backend components to support research workflows while creating a new frontend interface. The existing RAG functionality will be repurposed for domain-specific knowledge grounding if needed.

### 1.4 Progress Tracking
This document includes checkboxes to track implementation progress:
- [ ] Overall project completion
- [ ] Backend development
- [ ] Frontend development
- [ ] Integration and testing

## 2. Architecture

```mermaid
graph TD
    A[Frontend UI] --> B[FastAPI Backend]
    B --> C[Search Service]
    C --> D[Search APIs]
    B --> E[Extraction Service]
    E --> F[Content Extractors]
    B --> G[Summarization Service]
    G --> H[LLM APIs]
    B --> I[Citation Service]
    B --> J[Export Service]
    K[ChromaDB] --> B
```

### 2.1 System Components

1. **Frontend Layer**
   - Research input form with filters
   - Results display interface
   - Export functionality

2. **Backend Layer**
   - FastAPI application (replacing Gradio)
   - Research orchestration service
   - Search service
   - Content extraction service
   - Summarization service
   - Citation generation service
   - Export service

3. **External Services**
   - Search APIs (SerpAPI, Google Custom Search)
   - Content extraction libraries (newspaper3k, BeautifulSoup)
   - Language Models (OpenAI, Hugging Face)
   - Export libraries (ReportLab, markdown2pdf)

## 3. Backend Modifications

### 3.1 Framework Migration
- Migrate from Gradio to FastAPI
- Implement RESTful API endpoints
- Add proper request/response validation

### 3.2 New Services to Implement
1. **Search Service**
   - Integration with SerpAPI/Google Custom Search
   - Result deduplication
   - Filtering by date/language

2. **Extraction Service**
   - Content extraction using newspaper3k
   - Ad/navigation removal
   - Text cleaning and preprocessing

3. **Summarization Service**
   - LLM integration (OpenAI GPT-4)
   - Key point extraction
   - Pro/cons identification

4. **Citation Service**
   - Source tracking
   - APA/MLA formatting
   - Metadata extraction

5. **Export Service**
   - PDF generation
   - Markdown export
   - Formatting templates

### 3.3 Modifications to Existing Components
1. **Controller Layer**
   - Replace chatbot logic with research workflow
   - Integrate new services
   - Add error handling and fallbacks

2. **RAG Component**
   - Repurpose for domain-specific knowledge if needed
   - May be used for grounding responses
   - Modify Retriever class for research context

3. **Evaluation Component**
   - Modify for research result quality checks
   - Add citation accuracy validation
   - Update Evaluator class for research outputs

4. **Chat Component**
   - Replace chat functionality with research processing
   - Repurpose LLM integration for summarization
   - Remove chat-specific tools

5. **Tools Component**
   - Retain email recording functionality
   - Add new utility functions for research processing

## 4. Frontend Implementation

### 4.1 Technology Stack
- React.js with Next.js
- TailwindCSS for styling
- Axios for API communication
- React Hook Form for form handling

### 4.2 UI Components
1. **Research Input Component**
   - Text input for research queries
   - Filter options (time range, language, tone)
   - Quick start examples

2. **Results Display Component**
   - Summary section
   - Key points list
   - Sources table with citations
   - Export buttons

3. **Loading States**
   - Progress indicators for each research stage
   - Error handling and display

### 4.3 User Experience
- Clean, focused interface
- Responsive design for all devices
- Clear visual hierarchy of information
- Intuitive export options

## 5. API Endpoints

### 5.1 Research Endpoint
```
POST /api/research
```
**Request Body**:
```json
{
  "query": "string",
  "filters": {
    "time_range": "string",
    "language": "string",
    "tone": "string"
  }
}
```

**Response**:
```json
{
  "summary": "string",
  "key_points": ["string"],
  "sources": [
    {
      "title": "string",
      "url": "string",
      "publish_date": "string"
    }
  ]
}
```

### 5.2 Export Endpoints
```
POST /api/export/pdf
POST /api/export/markdown
```

### 5.3 Health Check Endpoint
```
GET /api/health
```

## 6. Data Models

### 6.1 Research Request
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| query | string | Yes | Research topic or question |
| filters | object | No | Optional search filters |

### 6.2 Research Response
| Field | Type | Description |
|-------|------|-------------|
| summary | string | Generated research summary |
| key_points | array | List of key facts |
| sources | array | List of source information |

### 6.3 Source Model
| Field | Type | Description |
|-------|------|-------------|
| title | string | Source title |
| url | string | Source URL |
| publish_date | string | Publication date |

## 7. Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    participant S as Search API
    participant E as Extractor
    participant L as LLM
    participant C as Citation Service

    U->>F: Enter research query
    F->>B: POST /api/research
    B->>S: Search query
    S-->>B: Search results
    B->>E: Extract content from URLs
    E-->>B: Extracted content
    B->>L: Summarize content
    L-->>B: Summary and key points
    B->>C: Generate citations
    C-->>B: Formatted citations
    B-->>F: Return complete response
    F->>U: Display results
```

## 8. File Structure

### 8.1 Backend Structure
```
backend/
├── main.py                 # FastAPI entry point
├── api/
│   ├── routes/
│   │   ├── research.py     # Research endpoints
│   │   ├── export.py       # Export endpoints
│   │   └── health.py       # Health check endpoints
│   └── models/
│       ├── request.py      # Request models
│       └── response.py     # Response models
├── core/
│   ├── config.py           # Configuration management
│   └── exceptions.py       # Custom exceptions
├── services/
│   ├── search_service.py   # Web search logic
│   ├── extract_service.py  # Content extraction logic
│   ├── summarize_service.py# LLM summarization
│   ├── citation_service.py # Citation generation
│   └── export_service.py   # Export functionality
├── utils/
│   ├── logger.py           # Logging utilities
│   └── helpers.py          # Helper functions
├── requirements.txt
└── .env.example
```

### 8.2 Frontend Structure
```
frontend/
├── public/
├── src/
│   ├── components/
│   │   ├── layout/
│   │   ├── research/
│   │   │   ├── ResearchForm.jsx
│   │   │   ├── ResultsDisplay.jsx
│   │   │   └── ExportButtons.jsx
│   │   └── ui/
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── ResearchResults.jsx
│   ├── services/
│   │   └── api.js
│   ├── hooks/
│   ├── utils/
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── tailwind.config.js
```

## 9. Implementation Plan

### 9.1 Phase 1: Backend Development (Week 1-2)
1. Migrate from Gradio to FastAPI
   - Replace app.py with FastAPI implementation
   - Set up routing structure
   - Configure middleware and error handling
2. Implement core research services
   - Create search service with SerpAPI integration
   - Develop content extraction service
   - Build summarization service with LLM integration
   - Implement citation generation service
3. Create API endpoints
   - Research endpoint with request validation
   - Export endpoints for PDF and Markdown
   - Health check endpoint
4. Add error handling and validation
   - Implement custom exceptions
   - Add request/response validation
   - Create fallback mechanisms

### 9.2 Phase 2: Frontend Development (Week 2-3)
1. Set up React/Next.js project
   - Initialize project with Vite or Create React App
   - Configure TailwindCSS
   - Set up project structure
2. Create UI components
   - Research input form with filters
   - Results display components
   - Export functionality
3. Implement API integration
   - Create service layer for API calls
   - Implement loading states
   - Add error handling
4. Add responsive design
   - Mobile-first approach
   - Responsive layouts
   - Accessible components

### 9.3 Phase 3: Integration & Testing (Week 3-4)
1. Connect frontend to backend
   - Test API endpoints
   - Implement end-to-end data flow
   - Add environment configuration
2. Test end-to-end workflow
   - Unit tests for services
   - Integration tests
   - End-to-end user flow testing
3. Optimize performance
   - Caching strategies
   - Response time optimization
   - Resource loading optimization
4. Add error handling
   - Error boundary implementation
   - User-friendly error messages
   - Logging and monitoring setup

## 10. Non-Functional Requirements

| Requirement | Specification |
|-------------|---------------|
| Performance | Results delivered within 8-12 seconds for 5-10 articles |
| Scalability | Handle up to 100 concurrent users |
| Reliability | Graceful fallback if any URL fails to load |
| Security | Secure handling of API keys and user data |

## 11. Deployment

### 11.1 Backend Deployment
- Containerize with Docker
- Deploy to cloud platform (AWS, GCP, Azure)
- Set up CI/CD pipeline

### 11.2 Frontend Deployment
- Build static assets
- Deploy to CDN (Vercel, Netlify)
- Configure domain and SSL

### 11.3 Environment Variables
- SEARCH_API_KEY
- OPENAI_API_KEY
- SERPAPI_KEY
- DATABASE_URL (if using persistence)

### 11.4 Requirements Updates
The existing requirements.txt will need updates to include:
- fastapi and uvicorn for the web framework
- serpapi or google-search-results for search functionality
- newspaper3k and beautifulsoup4 for content extraction
- reportlab for PDF generation
- Additional libraries for enhanced functionality

### 11.5 Integration with Existing Components
The existing RAG components (rag.py, knowledge_base) can be repurposed for domain-specific research grounding if needed. The evaluator component can be modified to validate research output quality, and the tools component can retain its email recording functionality while adding new utilities.

## 12. Task Tracking and Progress Monitoring

### 12.1 Overall Project Progress
- [ ] Project initiation and planning
- [ ] Backend development completion
- [ ] Frontend development completion
- [ ] Integration and testing completion
- [ ] Deployment preparation
- [ ] Project completion and delivery

### 12.2 Backend Development Tasks
#### Framework Migration
- [ ] Replace Gradio with FastAPI
- [ ] Create main.py entry point
- [ ] Set up routing structure
- [ ] Configure middleware and error handling

#### Core Services Implementation
- [ ] Search Service Implementation
  - [ ] Integrate with SerpAPI/Google Custom Search
  - [ ] Implement result deduplication
  - [ ] Add filtering capabilities
- [ ] Extraction Service Implementation
  - [ ] Implement newspaper3k integration
  - [ ] Add BeautifulSoup fallback
  - [ ] Create content cleaning functions
- [ ] Summarization Service Implementation
  - [ ] Integrate OpenAI API
  - [ ] Implement summarization logic
  - [ ] Add key point extraction
- [ ] Citation Service Implementation
  - [ ] Create citation formatting functions
  - [ ] Implement APA/MLA formatting
  - [ ] Add source tracking
- [ ] Export Service Implementation
  - [ ] Implement PDF generation
  - [ ] Implement Markdown export
  - [ ] Add formatting templates

#### API Development
- [ ] Research endpoint (/api/research)
- [ ] Export endpoints (/api/export/pdf, /api/export/markdown)
- [ ] Health check endpoint (/api/health)
- [ ] Request/response validation

#### Component Modifications
- [ ] Controller Layer Modifications
  - [ ] Replace chatbot logic with research workflow
  - [ ] Integrate new services
  - [ ] Add error handling and fallbacks
- [ ] RAG Component Modifications
  - [ ] Repurpose for domain-specific knowledge
  - [ ] Modify Retriever class for research context
- [ ] Evaluation Component Modifications
  - [ ] Modify for research result quality checks
  - [ ] Add citation accuracy validation
- [ ] Chat Component Modifications
  - [ ] Replace chat functionality with research processing
  - [ ] Repurpose LLM integration for summarization
- [ ] Tools Component Modifications
  - [ ] Retain email recording functionality
  - [ ] Add new utility functions for research processing

### 12.3 Frontend Development Tasks
#### Project Setup
- [ ] Initialize React/Next.js project
- [ ] Configure TailwindCSS
- [ ] Set up project structure
- [ ] Install dependencies

#### UI Component Development
- [ ] Research Input Component
  - [ ] Text input for research queries
  - [ ] Filter options implementation
  - [ ] Quick start examples
- [ ] Results Display Component
  - [ ] Summary section
  - [ ] Key points list
  - [ ] Sources table with citations
  - [ ] Export buttons
- [ ] Loading States Implementation
  - [ ] Progress indicators
  - [ ] Error handling and display

#### API Integration
- [ ] Create API service layer
- [ ] Implement data fetching
- [ ] Add error handling
- [ ] Implement loading states

#### Responsive Design
- [ ] Mobile optimization
- [ ] Tablet optimization
- [ ] Accessibility features

### 12.4 Integration & Testing Tasks
#### System Integration
- [ ] Connect frontend to backend
- [ ] Test API endpoints
- [ ] Implement end-to-end data flow

#### Testing
- [ ] Unit tests for services
- [ ] Integration tests
- [ ] End-to-end user flow testing

#### Optimization
- [ ] Performance optimization
- [ ] Response time optimization
- [ ] Resource loading optimization

#### Final Error Handling
- [ ] Error boundary implementation
- [ ] User-friendly error messages
- [ ] Logging and monitoring setup

### 12.5 Success Metrics Tracking
- [ ] Summary relevance: 95% accuracy
- [ ] Research time reduction: From 30+ minutes to <2 minutes
- [ ] Citation accuracy: 100% correct formatting
- [ ] Response time: <12 seconds for 5-10 articles
- [ ] User satisfaction: >4.5/5 rating

### 12.6 Optional Enhancements (Post-MVP)
- [ ] Memory System Implementation
  - [ ] Store past research queries and summaries
  - [ ] User history tracking
- [ ] Plagiarism Check Integration
  - [ ] Integration with plagiarism detection services
- [ ] Custom Tone/Style Features
  - [ ] Academic vs conversational tone options
- [ ] Region Filter Implementation
  - [ ] Localized content based on region
- [ ] Advanced Export Options
  - [ ] Additional formats (Word, HTML)
  - [ ] Customizable templates

## 13. Daily Task Tracking

### Week 1
#### Day 1-2: Framework Migration
- [ ] Replace Gradio with FastAPI
- [ ] Create main.py entry point
- [ ] Set up routing structure
- [ ] Configure middleware and error handling

#### Day 3-5: Core Services - Search & Extraction
- [ ] Integrate with SerpAPI
- [ ] Implement result deduplication
- [ ] Add filtering capabilities
- [ ] Implement newspaper3k integration
- [ ] Add BeautifulSoup fallback
- [ ] Create content cleaning functions

### Week 2
#### Day 1-2: Core Services - Summarization & Citation
- [ ] Integrate OpenAI API
- [ ] Implement summarization logic
- [ ] Add key point extraction
- [ ] Create citation formatting functions
- [ ] Implement APA/MLA formatting
- [ ] Add source tracking

#### Day 3-4: API Development
- [ ] Research endpoint (/api/research)
- [ ] Export endpoints (/api/export/pdf, /api/export/markdown)
- [ ] Health check endpoint (/api/health)
- [ ] Request/response validation

#### Day 5: Component Modifications
- [ ] Replace chatbot logic with research workflow
- [ ] Integrate new services
- [ ] Add error handling and fallbacks

### Week 3
#### Day 1-2: Frontend Setup & Components
- [ ] Initialize React/Next.js project
- [ ] Configure TailwindCSS
- [ ] Set up project structure
- [ ] Install dependencies
- [ ] Research Input Component
- [ ] Results Display Component

#### Day 3-4: API Integration
- [ ] Create API service layer
- [ ] Implement data fetching
- [ ] Add error handling
- [ ] Implement loading states

#### Day 5: Responsive Design
- [ ] Mobile optimization
- [ ] Tablet optimization
- [ ] Accessibility features

### Week 4
#### Day 1-2: System Integration
- [ ] Connect frontend to backend
- [ ] Test API endpoints
- [ ] Implement end-to-end data flow

#### Day 3: Testing
- [ ] Unit tests for services
- [ ] Integration tests
- [ ] End-to-end user flow testing

#### Day 4: Optimization
- [ ] Performance optimization
- [ ] Response time optimization
- [ ] Resource loading optimization

#### Day 5: Final Error Handling & Deployment
- [ ] Error boundary implementation
- [ ] User-friendly error messages
- [ ] Logging and monitoring setup
- [ ] Deployment preparation

## 14. Progress Summary

### Overall Progress
- **Total Tasks**: 140
- **Completed Tasks**: 0
- **Remaining Tasks**: 140
- **Progress**: 0%

### Phase Progress
- **Backend Development**: 0% (0/55 tasks completed)
- **Frontend Development**: 0% (0/35 tasks completed)
- **Integration & Testing**: 0% (0/30 tasks completed)
- **Deployment**: 0% (0/10 tasks completed)
- **Optional Enhancements**: 0% (0/10 tasks completed)

### Daily Progress Tracking
Use this section to track daily progress by marking completed tasks:

**Week 1:**
- Day 1: 0/4 tasks completed
- Day 2: 0/4 tasks completed
- Day 3: 0/3 tasks completed
- Day 4: 0/3 tasks completed
- Day 5: 0/6 tasks completed

**Week 2:**
- Day 6: 0/3 tasks completed
- Day 7: 0/3 tasks completed
- Day 8: 0/3 tasks completed
- Day 9: 0/3 tasks completed
- Day 10: 0/3 tasks completed

**Week 3:**
- Day 11: 0/4 tasks completed
- Day 12: 0/4 tasks completed
- Day 13: 0/3 tasks completed
- Day 14: 0/3 tasks completed
- Day 15: 0/4 tasks completed

**Week 4:**
- Day 16: 0/4 tasks completed
- Day 17: 0/4 tasks completed
- Day 18: 0/4 tasks completed
- Day 19: 0/3 tasks completed
- Day 20: 0/3 tasks completed

This progress tracking section should be updated daily as tasks are completed to monitor the project's advancement.