# Multi-Agent Orchestration System

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        MegaMind                              │
│              (Persistent Knowledge Store)                    │
│    Learns from all agents, maintains shared knowledge        │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │ sync learnings
         ┌────────────────────┼────────────────────┐
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Investigator  │  │    Developer    │  │ Project Manager │
│                 │  │   (ephemeral)   │  │                 │
│ - Audits code   │  │ - One per issue │  │ - Reviews PRs   │
│ - Creates issues│  │ - Creates PR    │  │ - Approves/merge│
│ - Spawns devs   │  │ - Waits merge   │  │ - Requests fixes│
└─────────────────┘  └─────────────────┘  └─────────────────┘
         │                    │                    │
         └────────────────────┴────────────────────┘
                              │
                              ▼
                    GitHub Repository
                    (holpsBot/proof-of-wake)
```

## Agent Lifecycle

### Investigator Agent (Persistent)
- **Label:** `investigator`
- **Purpose:** Continuously audits codebase, identifies issues
- **Actions:**
  1. Scan code for vulnerabilities, bugs, improvements
  2. Create GitHub issue with detailed description
  3. Spawn a Developer agent for that issue
  4. Log to MegaMind

### Developer Agent (Ephemeral)
- **Label:** `dev-issue-{N}` where N = issue number
- **Purpose:** Fix a single issue
- **Lifecycle:**
  1. Spawned by Investigator with issue context
  2. Create feature branch `fix/issue-{N}`
  3. Implement fix
  4. Push and create PR
  5. Wait for PM review
  6. If changes requested → address them
  7. If approved & merged → report to MegaMind, terminate
- **Archive:** Logs saved before termination

### Project Manager Agent (Persistent)
- **Label:** `project-manager`
- **Purpose:** Quality gate for all PRs
- **Actions:**
  1. Monitor open PRs
  2. Review code changes
  3. Run checks (if CI available)
  4. Request changes or approve
  5. Merge approved PRs
  6. Notify Developer agent of outcome

### MegaMind Agent (Persistent)
- **Label:** `megamind`
- **Purpose:** Central knowledge repository
- **Maintains:**
  - `learnings.md` - Patterns, anti-patterns, decisions
  - `agent-registry.md` - Active agents and their status
  - `archive/` - Completed agent session logs
- **Actions:**
  1. Receive updates from all agents
  2. Synthesize learnings
  3. Provide context to new agents

## Communication Protocol

Agents communicate via `sessions_send`:
```
sessions_send(label="megamind", message="LEARNING: ...")
sessions_send(label="project-manager", message="PR_READY: #123")
sessions_send(label="dev-issue-42", message="CHANGES_REQUESTED: ...")
```

## Message Types

| Type | From | To | Payload |
|------|------|-----|---------|
| `ISSUE_CREATED` | Investigator | MegaMind | Issue # and summary |
| `DEV_SPAWNED` | Investigator | MegaMind | Issue # and dev label |
| `PR_READY` | Developer | PM | PR # and issue # |
| `CHANGES_REQUESTED` | PM | Developer | PR # and feedback |
| `PR_APPROVED` | PM | Developer | PR # |
| `PR_MERGED` | PM | MegaMind | PR # and issue # |
| `LEARNING` | Any | MegaMind | Insight to store |
| `DEV_COMPLETE` | Developer | MegaMind | Summary before termination |

## Archive Structure

```
archive/
├── investigator/
│   └── sessions/
├── project-manager/
│   └── sessions/
├── megamind/
│   └── learnings.md
└── developers/
    ├── issue-1/
    ├── issue-2/
    └── ...
```
