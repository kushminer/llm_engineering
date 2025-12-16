# CompetitorPulse: Project Overview

## Vision Statement

CompetitorPulse transforms competitive intelligence from passive alerts into active research. When competitor websites change, users don't just get notified—they get a link to an AI research assistant that can answer questions, fetch additional context, and surface actionable insights.

---

## User Story

**As a** product manager at an e-commerce company,
**I want to** receive alerts when competitors update their websites,
**So that** I can quickly understand pricing changes, new product launches, and strategic moves—without manually checking dozens of sites.

### Acceptance Criteria

1. I can add competitor URLs to monitor
2. The system automatically detects meaningful changes (not noise like timestamps)
3. When changes occur, I receive an email with:
   - A brief AI-generated summary of what changed
   - A link to a conversational UI for deeper exploration
4. In the conversational UI, I can:
   - Ask follow-up questions about the changes
   - Request the AI to fetch current data from the competitor's site
   - Compare changes against other competitors
   - Export insights to share with my team

---

## Key Features

### MVP (Phase 1)

| Feature | Description |
|---------|-------------|
| **URL Monitoring** | Add/remove competitor URLs to track |
| **Change Detection** | Smart diffing that filters noise (timestamps, ads, session data) |
| **AI Summarization** | LLM-generated summary of business-relevant changes |
| **Email Alerts** | Notification with summary + link to conversation |
| **Conversational UI** | Chat interface with the AI about detected changes |
| **Web Tool Calling** | LLM can fetch live data from URLs during conversation |

### Future (Phase 2+)

- Scheduled monitoring (hourly/daily/weekly)
- Slack/Teams integration
- Historical trend analysis
- Multi-user workspaces
- Custom alert rules (only notify on pricing changes, etc.)
- PDF/report export

---

## Engineering Skeleton (MVP)

### Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Scheduler     │────▶│  Change Detector │────▶│  Notification   │
│   (Cron/Celery) │     │  (Scrape + Diff) │     │  Service        │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                                                          ▼
                                                 ┌─────────────────┐
                                                 │  Email + Link   │
                                                 │  to Chat UI     │
                                                 └─────────────────┘
                                                          │
                                                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Conversational UI                               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────┐  │
│  │  Chat       │◀──▶│  LLM Agent  │◀──▶│  Tools: Web Fetch,      │  │
│  │  Interface  │    │  (GPT-4/    │    │  Compare, Search,       │  │
│  │             │    │   Claude)   │    │  Database Query         │  │
│  └─────────────┘    └─────────────┘    └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Backend** | Python + FastAPI | Fast development, async support |
| **Database** | PostgreSQL | Structured data, reliable |
| **Cache/Queue** | Redis | Job queue for monitoring tasks |
| **Scheduler** | Celery or APScheduler | Periodic URL checks |
| **LLM** | OpenAI GPT-4o / Claude | Tool calling support |
| **Frontend** | Next.js or Streamlit | Chat UI (Streamlit for MVP speed) |
| **Email** | SendGrid or Gmail SMTP | Transactional emails |
| **Hosting** | Railway / Render / AWS | Simple deployment |

### Data Models

```python
# Core entities

class MonitoredURL:
    id: UUID
    user_id: UUID
    url: str
    name: str  # "Competitor A - Pricing Page"
    check_frequency: str  # "hourly", "daily"
    created_at: datetime
    last_checked_at: datetime

class ContentSnapshot:
    id: UUID
    url_id: UUID
    content_hash: str
    raw_content: str
    captured_at: datetime

class ChangeEvent:
    id: UUID
    url_id: UUID
    previous_snapshot_id: UUID
    current_snapshot_id: UUID
    diff_summary: str  # LLM-generated
    detected_at: datetime

class Conversation:
    id: UUID
    change_event_id: UUID
    user_id: UUID
    created_at: datetime

class Message:
    id: UUID
    conversation_id: UUID
    role: str  # "user" | "assistant"
    content: str
    tool_calls: JSON  # Optional: web fetches made
    created_at: datetime
```

### API Endpoints

```
# URL Management
POST   /api/urls              - Add URL to monitor
GET    /api/urls              - List monitored URLs
DELETE /api/urls/{id}         - Remove URL

# Changes
GET    /api/changes           - List detected changes
GET    /api/changes/{id}      - Get change details

# Conversations
POST   /api/conversations     - Start conversation about a change
POST   /api/conversations/{id}/messages - Send message
GET    /api/conversations/{id}/messages - Get conversation history

# Webhooks
POST   /api/webhooks/check    - Trigger manual check (for testing)
```

### LLM Agent Tools

The conversational AI will have access to these tools:

```python
tools = [
    {
        "name": "fetch_url",
        "description": "Fetch current content from a URL",
        "parameters": {"url": "string"}
    },
    {
        "name": "get_change_diff",
        "description": "Get the detailed diff for a change event",
        "parameters": {"change_id": "string"}
    },
    {
        "name": "search_web",
        "description": "Search the web for related information",
        "parameters": {"query": "string"}
    },
    {
        "name": "compare_competitors",
        "description": "Compare data across multiple monitored competitors",
        "parameters": {"urls": "array", "aspect": "string"}
    }
]
```

### Directory Structure

```
competitor-pulse/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI app
│   │   ├── models.py            # SQLAlchemy models
│   │   ├── schemas.py           # Pydantic schemas
│   │   ├── routers/
│   │   │   ├── urls.py
│   │   │   ├── changes.py
│   │   │   └── conversations.py
│   │   ├── services/
│   │   │   ├── scraper.py       # Web scraping logic
│   │   │   ├── differ.py        # Change detection
│   │   │   ├── summarizer.py    # LLM summarization
│   │   │   ├── notifier.py      # Email sending
│   │   │   └── agent.py         # LLM agent with tools
│   │   └── tasks/
│   │       └── monitor.py       # Celery tasks
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── app.py                   # Streamlit chat UI (MVP)
│   └── requirements.txt
├── docker-compose.yml
└── README.md
```

---

## MVP Milestones

1. **Week 1**: Core scraping + change detection + email alerts (current notebook)
2. **Week 2**: Database persistence + basic API
3. **Week 3**: Conversational UI with LLM agent + web tools
4. **Week 4**: Polish, deploy, test with real users

---

## Open Questions

- [ ] How to handle JavaScript-heavy sites? (Playwright vs. API-based scraping)
- [ ] What's the right granularity for change detection? (Full page vs. specific selectors)
- [ ] How to price? (Per URL monitored? Per conversation?)
- [ ] Should conversations be shareable/collaborative?
