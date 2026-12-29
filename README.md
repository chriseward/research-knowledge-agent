# Research knowledge agent: from proof of concept to production

A case study of an AI agent I designed, built and put into production for a life sciences tools company in June 2026. It answers questions about enterprise AI strategy from a curated set of research documents.

This repo has the architecture and the lessons. It has no company content, code or screenshots.

## The problem

The knowledge already existed in research reports, strategy frameworks, presentations and guidance documents. People struggled to find it, connect it and use it.

The harder question wasn't how to build an agent. It was how to build one people could trust, in a way the next team could repeat.

## Architecture

```mermaid
flowchart LR
    A[Curated SharePoint library] --> B[Retrieval and grounding]
    B --> C[Copilot Studio agent]
    C --> D[Structured answer]
    D --> E[Users in SharePoint]
```

**Stack:** Microsoft Copilot Studio, SharePoint Online, Microsoft Dataverse and Claude Sonnet 4.6. Teams was tested as a second channel.

## Design decisions

| Decision | Why |
|---|---|
| One domain, one repository, one agent | Keeps ownership, content review and troubleshooting simple, and leaves room for an orchestrator later |
| A small, curated library | Content quality affected the answers more than content quantity |
| Answers grounded in approved documents | Answers can be traced to a source, with less risk of made-up content |

## What testing showed

| Test | Result |
|---|---|
| Copilot Studio | Worked |
| SharePoint | Worked, and became the production channel |
| Teams | Runtime issue, so it wasn't the production channel |
| Response time | About 35% faster after tuning the repository and instructions (from about 56 seconds to about 36) |

Testers liked the quality and structure of the answers. The main complaint was the wait.

## Lessons

1. **Provision Dataverse first.** Copilot Studio environments didn't work properly without it. It became a formal requirement.
2. **Test every channel separately.** Working in one place doesn't mean it works in another.
3. **Grounding trades speed for confidence.** Tuning helps, but some of the wait remains.
4. **Curate before you index.** A small set of good sources beat a large unsorted one.

## What it left behind

- A repository standard for future agents: structure, environment requirements, grounding and channel testing
- An internal training program on the build, the decisions and the troubleshooting
- A repeatable pattern for the next agent

See the [build checklist](docs/build-checklist.md) for the reusable version.
