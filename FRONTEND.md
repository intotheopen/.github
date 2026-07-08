```
intotheopen-frontend/
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── src/
│   ├── app/                        # Next.js App Router Architecture
│   │   ├── layout.tsx              # Global providers & Tailwind CSS imports
│   │   ├── page.tsx                # Dashboard Workspace Selector
│   │   └── studio/
│   │       └── page.tsx            # Main Content Creation Studio View
│   │
│   ├── components/                 # Modular UI Components
│   │   ├── ui/                     # Shadcn / Primitive Elements
│   │   │   ├── button.tsx
│   │   │   └── textarea.tsx
│   │   │
│   │   ├── studio/                 # Main Workspace UI
│   │   │   ├── ContentInput.tsx    # Text editor and asset dropzone
│   │   │   ├── LiveStreamLogs.tsx  # Server-Sent Events (SSE) live logger
│   │   │   └── MainWorkspace.tsx   # Panel coordinator
│   │   │
│   │   ├── audit/                  # Diagnostic Visualizations
│   │   │   ├── ScoreCard.tsx       # Numerical score gauges
│   │   │   ├── RadarChart.tsx      # Multi-agent metric breakdown
│   │   │   ├── DiagnosticList.tsx  # Agent JSON critique display
│   │   │   └── AudienceReaction.tsx# Persona feedback visualization
│   │   │
│   │   └── optimization/           # Variant Selection & Merging
│   │       ├── VariantSelector.tsx # Side-by-side cards (A, B, C)
│   │       ├── DiffViewer.tsx      # Text addition/deletion visual differences
│   │       └── ApplyButton.tsx     # Inject selected variant back into editor
│   │
│   ├── hooks/                      # Custom State & Event Stream Hooks
│   │   ├── useEventSource.ts       # Listens to real-time agent execution stream
│   │   └── useEvaluation.ts        # Dispatches optimization tasks to backend
│   │
│   ├── lib/                        # Formatting & Request Utilities
│   │   ├── api.ts                  # Axios wrapper pointing to the backend instance
│   │   └── textDiff.ts             # String diff calculator
│   │
│   └── types/                      # TypeScript Typing Interfaces
│       └── index.ts                # Typings matching Pydantic backend models
│
├── public/                         # Brand Graphic Elements
│   ├── favicon.ico
│   └── logo.svg
│
├── Dockerfile                      # Multi-stage production container configuration
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
```
# intotheopen-frontend 🎨

The visual Studio workspace for the **intotheopen** platform. This application consumes multi-agent metrics from the core engine and displays them via interactive dashboards, radar plots, and a side-by-side variant text diffing workflow.

*Note: This repository directly handles synchronization with Lovable for continuous component updates.*

## 🏗️ Tech Stack
- **Core Framework:** Next.js (App Router) & React 19
- **Typing System:** TypeScript
- **Styling Architecture:** Tailwind CSS & Framer Motion
- **Data Streaming:** Native Server-Sent Event (SSE) listeners

---

## 🛠️ Getting Started (Local Development)

### Prerequisites
- Node.js 20+ configured locally.
- Ensure the `intotheopen-backend` services are spun up on port `8000`.

### 1. Environment Setup
Create a `.env.local` file inside the root directory to direct client requests to the local API layer:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

### 2. Execution Run
Install required dependencies and activate the local development loop:

```bash
npm install
npm run dev
```

- **Local Interactive Studio url:** `http://localhost:3000`

---

## 🌿 Workflow Rules
- **Lovable Sync:** Automated visual pull requests will be initialized by the design layer. Review structures cleanly before merging into `main`.
- Manual features must follow standard PR branching (e.g., `feature/ui-radar-chart`) and require baseline approvals.
