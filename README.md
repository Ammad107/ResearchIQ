# ResearchIQ

### Agentic AI Research & Decision Intelligence

**Ammad | AI Product Manager**

ResearchIQ is an AI-powered research application designed
to transform complex business and technical questions
into structured, evidence-supported decisions.

![ResearchIQ Dashboard](screenshots/01-dashboard.png)

## Problem Statement

Traditional research workflows require users to search
multiple sources, compare information, validate findings
and manually prepare strategic recommendations.

ResearchIQ combines autonomous research with structured
product frameworks, report quality screening and
business feasibility analysis.

## Target Users

- AI Product Managers
- Solutions Architects
- Forward Deployed Product Managers
- Business Analysts
- Technology Researchers

## Core Product Features

| Feature | Value |
|---|---|
| Product Teardown | Product features, JTBD and user journey analysis |
| Competitive Intelligence | Market and competitor assessment |
| Enterprise AI Architecture | Technical architecture and deployment research |
| Business Feasibility | Commercial analysis and strategic recommendations |
| Quality Assessment | Heuristic report structure and citation checks |
| ROI Calculator | Interactive financial scenario modelling |
| Research History | Browser-local report management |
| Report Export | Shareable research deliverables |

![Research Modes](screenshots/02-research-modes.png)

## System Architecture

```mermaid
flowchart TD
    A[ResearchIQ Interface] --> B[Research Framework]
    B --> C[WebSocket Connection]
    C --> D[FastAPI Backend]
    D --> E[Research Engine]
    E --> F[Research Planning]
    F --> G[DuckDuckGo Search]
    G --> H[Context Extraction]
    H --> I[Gemini LLM]
    I --> J[Report Generation]
    J --> K[ResearchIQ Report Viewer]
    K --> L[Quality Assessment]
    K --> M[Research History]
    K --> N[Report Export]
    A --> O[ROI Calculator]
```

## Research Demonstration

ResearchIQ was tested on an enterprise agentic AI
build-versus-buy research scenario comparing:

- OpenAI Agents SDK
- Microsoft Copilot Studio
- Google Vertex AI Agent Builder
- LangGraph

The application generated a structured research report
with architecture comparisons, citations, security
considerations and a proposed deployment roadmap.

![Research Report](screenshots/03-research-report.png)

![Platform Comparison](screenshots/07-platform-comparison.png)

## AI Report Quality Assessment

The quality assessment feature screens generated reports
for structural completeness, repeated headings,
citation presence and formatting issues.

![Quality Assessment](screenshots/04-quality-assessment.png)

Observed demonstration results:

- 1,858 report words
- 5 unique source links
- 6 of 6 expected sections detected
- No exact duplicate headings detected

These are structural evaluation results, not independent
verification of factual accuracy.

## Business Feasibility and ROI

The interactive ROI calculator supports scenario-based
analysis of automation rates, operational costs,
implementation investment and potential savings.

![ROI Calculator](screenshots/06-roi-calculator.png)

Financial projections are illustrative and do not
represent actual customer outcomes.

## Research History

![Research History](screenshots/05-research-history.png)

## Product Teardown

The product analysis covers:

- Product vision and value proposition
- Target users and personas
- Jobs to be done
- Core product features
- User journey mapping
- User friction and pain points
- Product enhancement opportunities
- Feature prioritization
- North Star metric and success criteria

[Read the Product Teardown](portfolio/agentic-ai-product-teardown.md)

## Product Development Decisions

ResearchIQ was designed around three priorities:

1. Reduce friction in complex research workflows.
2. Improve the structure and usability of AI reports.
3. Support business decisions rather than simply
   generating information.

An established open-source research engine was reused
to reduce development complexity, allowing the custom
product layer to focus on differentiated user value.

## My Contributions

- Custom ResearchIQ frontend and product experience
- Four structured research frameworks
- WebSocket integration with the research backend
- Gemini model configuration and troubleshooting
- Heuristic report quality assessment
- Interactive ROI calculator
- Product teardown and enhancement strategy
- Enterprise AI research and architecture analysis

## Technology Stack

HTML, CSS, JavaScript, Python, FastAPI, WebSockets,
LangChain, LangGraph, Gemini and DuckDuckGo.

## Run Locally

Configure the required dependencies and API credentials
using the upstream project's setup documentation.

Start the backend:

```bash
python -m uvicorn main:app --reload
```

Open ResearchIQ:

http://127.0.0.1:8000/site/researchiq.html

## Current Status and Limitations

ResearchIQ is a functional local prototype.

Live research generation has been demonstrated.
The quality checker uses heuristic rules and does
not independently verify factual claims.

Screenshots are offline interface captures populated
with an actual generated research report.

Enterprise architecture recommendations and financial
projections require validation before production use.

## Open-Source Attribution

ResearchIQ extends the open-source GPT Researcher
engine with a customized decision-intelligence
product layer.

Original project:
https://github.com/assafelovic/gpt-researcher

Original licensing and applicable attribution
requirements are retained.

## License

See the LICENSE file for applicable terms.
