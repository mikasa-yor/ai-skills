# AI Chatbot Prompt Suggestion — Architecture Design

## 1. Background and feature
The existing web portal embeds an AI chatbot and persists conversations. When the panel opens, display up to five clickable prompt chips based on authenticated user, stable current page and historical usage. Each chip has a stable topic ID, label and predefined prompt/template. Clicking populates or submits the prompt (frontend decision). No real-time LLM inference.

## 2. Objectives and principles
Fast predictable serving, personalization, cold start, semantic equivalence, incremental processing, centralized governance and simple extensible MVP. Offline intelligence; online retrieval only. LLM understands intents, not scores. Deterministic ranking uses observations as source of truth, never previous rank positions. Human approval controls active catalog changes.

## 3. Domain and logical data model
- Topic: topic_id PK, name, label, description, prompt_template, optional example_utterances, status, version, created_at, updated_at. Stable ID across label changes.
- TopicObservation: observation_id PK, topic_id FK, message_id, conversation_id, user_id, page_id, observed_at, classified_at, optional classification metadata. Multiple intents per conversation. Count each topic once per conversation/page for scoring.
- UnmatchedIntent: backlog_id PK, message_id, conversation_id, user_id, page_id, extracted_intent, status, nullable resolved_topic_id, observed_at, created_at.
- PersonalRanking: unique user_id + page_id, ranked_items, computed_at, algorithm_version, catalog_version.
- PageRanking: unique page_id, same ranking metadata.
- RankedItem: topic_id, rank, score; JSON array or normalized records.
- ProcessingState: processing_scope, checkpoint, status, updated_at.
- Optional TopicProposal: proposal_id, proposed definition, supporting backlog IDs, proposal_type, status, reviewer, reviewed_at.
Add tenant/authorization scope to keys and records as required. Physical schema unspecified. No final merged snapshot in MVP.

## 4. Components
UI requests suggestions, renders chips, resolves approved contextual variables and records interactions. Suggestion API authenticates, authorizes, reads rankings and catalog, filters, merges and returns suggestions. Classification worker reads new messages and context, calls LLM in bounded parallel batches, validates outputs and persists observations/backlog/checkpoint. Ranking worker computes and publishes both dimensions. Optional discovery worker analyzes backlog and proposes changes. Human review approves/rejects/edits/merges/deactivates topics and initiates reconciliation. These are logical modules, not mandatory microservices.

## 5. Online serving
GET /api/chat/suggestions?pageId={pageId}. Resolve user from authentication, validate page and resource access. Retrieve personal and page lists, resolve catalog and filter inactive/ineligible topics. Select up to three unique personal topics, then fill remaining slots from page ranking in order skipping duplicate IDs. If fewer than five, use additional personal candidates, then eligible configured defaults. Cold start uses up to five page topics; if none, defaults or empty. Never fabricate suggestions to reach five. Online merging is lightweight candidate selection, not score computation. Separate rankings avoid redundant snapshots and global-update fanout.

Example response:
```json
{"suggestions":[{"topicId":"T001","label":"Investigate batch failure","prompt":"Why did this batch fail?"}]}
```

## 6. Daily incremental classification
Schedule initially daily. Fetch unprocessed user messages with surrounding context, original user/page/conversation/timestamp and active catalog. LLM identifies distinct intents, maps semantic equivalents to existing IDs, or marks unmatched/ambiguous; never creates active topics. Assistant messages are context only. Validate structured output and topic IDs. Persist matched observations and centralized unmatched backlog. Track message/batch processing, not just conversation, so continuing conversations are processed. Idempotent writes and durable checkpoints; never advance past failed unpersisted work. Retry failures with bounded concurrency and retain failed work. A batch may contain both matched and unmatched intents or none.

## 7. Deterministic ranking
After daily processing, group eligible observations by user/page/topic for personal ranking and page/topic for page ranking within authorization scope. Deduplicate topic occurrences per conversation/page. Proposed score = sum of 2^(-age_in_days / half_life_days), with experimental configurable half-life of 30 days. Use a fixed evaluation timestamp, descending score and stable topic-ID tie break. Retain more than five candidates where available. Publish each ranking atomically with version metadata. Recompute from observations initially; incremental aggregation later if needed. Refresh periodically even without new messages so retention/status changes are reflected. Keep last successful rankings on failures.

## 8. Governance and reconciliation
Seed initial catalog manually. Central unmatched backlog prevents parallel workers independently creating duplicates. Manual review in MVP; optional weekly LLM discovery groups semantic patterns, compares catalog, proposes new topics or mappings, label/prompt edits, merges and deactivations with evidence and page distribution. Human approves, rejects or edits. On new topic or mapping approval, create/resolve catalog entry, convert relevant backlog records into historical observations preserving original user/page/timestamp, mark backlog resolved and recompute affected rankings. Merge without double counting. Label/prompt-only changes need no reranking; deactivate softly, filter immediately online and refresh rankings asynchronously. Reconciliation must be idempotent.

## 9. Context, privacy and reliability
Use reusable templates, e.g. Investigate the failure of batch {{batchId}}. Resolve only approved current authorized context; never copy historical identifiers or confidential data into shared prompts. Enforce authentication, tenant isolation and resource permissions, minimize LLM inputs, treat history as untrusted data, validate outputs and honor retention/deletion. Use stable page IDs, retries, bounded concurrency, durable processing state, atomic publication, catalog version tracking and monitoring of failures, lag and freshness.

## 10. Analytics
Capture impressions, clicks and submissions from initial release; attributes include topic ID, page ID, position, source PERSONAL/PAGE/DEFAULT, ranking algorithm version and timestamp. Integrate existing analytics infrastructure. Defer analytics-based scoring until enough evidence exists.

## 11. MVP and future scope
MVP: seeded catalog, UI/API, daily incremental LLM classification, observations, centralized backlog, deterministic frequency/recency rankings, online merge, cold start, manual governance, historical reconciliation, analytics and reliability/security. Deferred: automated weekly discovery/removal recommendations, analytics ranking, advanced personalization, dedicated agent orchestration, real-time ranking, merged snapshots, dedicated admin UI unless required. Future: embeddings for large catalogs, diversity, more frequent refresh, incremental aggregation, A/B tests and offline snapshots only if measured latency justifies them.

## 12. Open decisions and assumptions
Database/schema, traffic and message volume, catalog size, LLM provider/model, batch size/concurrency, candidate count, half-life/retention, schedules, tenant boundaries, page metadata, click behavior, admin workflow and latency/freshness objectives remain open. Proposed defaults rather than confirmed requirements: 30-day half-life, conversation-level scoring deduplication, configured defaults, additional personal fallback, deferred automated discovery. Design not tested against existing codebase or provider.

## 13. Architecture summary
Hybrid offline recommendation pipeline: LLM semantic classification, deterministic ranking and human-controlled governance; online retrieval and deduplication only. Observations are durable evidence; rankings are replaceable derived data.

## 14. Diagrams

### 01-system-architecture

```mermaid
flowchart TB
subgraph Online
UI[Chatbot UI] --> API[Suggestion API]
API --> M[Merge and deduplicate]
M --> UI
end
subgraph Offline
H[(Chat History)] --> C[Classification Worker]
T[(Topic Catalog)] --> C
C <--> L[LLM]
C <--> S[(Processing State)]
C --> O[(Observations)]
C --> B[(Unmatched Backlog)]
C --> R[Ranking Worker]
O --> R
T --> R
R --> P[(Personal Rankings)]
R --> G[(Page Rankings)]
end
P --> API
G --> API
T --> API
B --> V[Human Review]
B --> D[Optional LLM Discovery]
T --> D
D --> V
V --> T
V --> X[Historical Reconciliation]
X --> O
X --> B
X --> R
```

### 02-online-retrieval

```mermaid
sequenceDiagram
actor User
participant UI as Chatbot UI
participant API as Suggestion API
participant P as Personal Rankings
participant G as Page Rankings
participant T as Topic Catalog
User->>UI: Open panel
UI->>API: GET suggestions(pageId)
Note over API: Authenticate and authorize page
par Personal
API->>P: Get user and page ranking
P-->>API: Candidates
and Page
API->>G: Get page ranking
G-->>API: Candidates
end
API->>T: Resolve candidate definitions
T-->>API: Labels, prompts, statuses
Note over API: Filter, select up to 3 personal, fill from page, deduplicate
Note over API: Additional personal candidates or defaults if needed
API-->>UI: Zero to five suggestions
UI-->>User: Render chips
User->>UI: Select suggestion
Note over UI: Resolve approved context and populate or submit
```

### 03-incremental-classification

```mermaid
flowchart TD
A[Daily job] --> B[Fetch unprocessed messages]
B --> C{Messages available?}
C -->|Yes| D[Load context and active catalog]
D --> E[Parallel LLM classification]
E --> F{Valid structured output?}
F -->|No| G[Retry or record failure]
G -->|Retryable| E
G -->|Exhausted| H[Retain failed work for retry]
F -->|Yes| I[For each extracted intent]
I --> J{Matched?}
J -->|Yes| K[Persist observation]
J -->|No or ambiguous| L[Persist backlog]
K --> M[Confirm all batch results durable]
L --> M
I -->|No intents| M
M --> N[Advance safe checkpoint]
N --> B
C -->|No| R[Refresh rankings]
H --> Z[Report partial failure]
```

### 04-offline-ranking

```mermaid
flowchart TD
A[Refresh trigger] --> B[Filter active eligible observations and deduplicate]
O[(Observations)] --> B
T[(Catalog)] --> B
B --> P[Group by user page topic]
B --> G[Group by page topic]
P --> PS[Compute decayed frequency]
G --> GS[Compute decayed frequency]
C[Ranking configuration] --> PS
C --> GS
PS --> PT[Stable sort and publish]
GS --> GT[Stable sort and publish]
PT --> PR[(Personal Rankings)]
GT --> GR[(Page Rankings)]
```

### 05-online-merging

```mermaid
flowchart TD
A[Request] --> B[Load both rankings]
B --> C[Filter inactive and unauthorized topics]
C --> D[Select up to 3 unique personal topics]
D --> E[Fill from page ranking skipping duplicates]
E --> F{Five selected?}
F -->|No| G[Fill from remaining personal candidates]
G --> H[Use eligible defaults if needed]
H --> I[Resolve labels and prompts]
F -->|Yes| I
I --> J[Return zero to five suggestions]
```

### 06-topic-governance

```mermaid
flowchart TD
B[(Unmatched Backlog)] --> M[Manual analysis]
B --> D[Optional weekly LLM discovery]
T[(Catalog)] --> D
D --> P[Proposals]
P --> H{Human review}
M --> H
H -->|Reject| Z[End]
H -->|New or merge| U[Update catalog]
H -->|Map existing| R[Reconcile observations]
H -->|Edit or deactivate| E[Update catalog definition]
U --> T
U --> R
R --> O[(Observations)]
R --> S[Resolve backlog records]
S --> B
R --> Q[Refresh affected rankings]
E --> T
E -->|Status change| Q
E -->|Label or prompt only| Z
Q --> Z
```

### 07-data-model

```mermaid
erDiagram
TOPIC {
 string topic_id PK
 string name
 string label
 string description
 string prompt_template
 string status
 int version
}
TOPIC_OBSERVATION {
 string observation_id PK
 string topic_id FK
 string message_id
 string conversation_id
 string user_id
 string page_id
 datetime observed_at
}
UNMATCHED_INTENT {
 string backlog_id PK
 string message_id
 string conversation_id
 string user_id
 string page_id
 string extracted_intent
 string status
 string resolved_topic_id FK
 datetime observed_at
}
PERSONAL_RANKING {
 string ranking_id PK
 string user_id
 string page_id
 datetime computed_at
 string algorithm_version
 int catalog_version
}
PAGE_RANKING {
 string ranking_id PK
 string page_id
 datetime computed_at
 string algorithm_version
 int catalog_version
}
PERSONAL_RANKING_ITEM {
 string ranking_id FK
 string topic_id FK
 int rank
 float score
}
PAGE_RANKING_ITEM {
 string ranking_id FK
 string topic_id FK
 int rank
 float score
}
PROCESSING_STATE {
 string processing_scope PK
 string checkpoint
 string status
 datetime updated_at
}
TOPIC ||--o{ TOPIC_OBSERVATION : classifies
TOPIC o|--o{ UNMATCHED_INTENT : resolves
PERSONAL_RANKING ||--o{ PERSONAL_RANKING_ITEM : contains
PAGE_RANKING ||--o{ PAGE_RANKING_ITEM : contains
TOPIC ||--o{ PERSONAL_RANKING_ITEM : appears_in
TOPIC ||--o{ PAGE_RANKING_ITEM : appears_in
```

### 08-processing-lifecycle

```mermaid
sequenceDiagram
participant DB as Chat History
participant C as Classification Worker
participant L as LLM
participant O as Observations
participant B as Backlog
participant R as Ranking Worker
participant S as Ranking Store
participant H as Human Reviewer
participant T as Catalog
participant A as Suggestion API
Note over DB,S: Daily offline processing
C->>DB: Fetch unprocessed messages
C->>T: Load active topics
C->>L: Classify
L-->>C: Matched and unmatched intents
C->>O: Persist matches
C->>B: Persist unmatched
Note over C: Commit processing state
C->>R: Refresh rankings
R->>O: Read observations
R->>T: Read active topics
R->>S: Publish both rankings
Note over S,A: Online serving
A->>S: Read rankings
A->>T: Resolve definitions
Note over A: Merge and deduplicate
Note over H,T: Periodic governance
H->>B: Review backlog
H->>T: Approve changes
opt Historical mapping changes
H->>O: Reconcile observations
H->>B: Resolve records
H->>R: Refresh affected rankings
R->>S: Publish updated rankings
end
```

