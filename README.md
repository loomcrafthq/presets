# loomcrafthq/presets

Project presets for Loomcraft -- agents + skills + pipeline configurations.

Each preset is a self-contained project template that defines which agents to activate, which [skills.sh](https://skills.sh) skills to install, and how the development pipeline should run.

## Presets

| Preset | Description | Agents | Skills |
|--------|-------------|--------|--------|
| **saas** | Full-stack SaaS web application with auth, billing, and complete TDD pipeline. | 7 | 14 |
| **api** | API-only backend service with security, validation, and comprehensive testing. | 5 | 13 |
| **landing** | Marketing landing page with SEO, conversion optimization, and responsive design. | 4 | 13 |
| **mobile** | Mobile application with React Native, full agent pipeline, and cross-platform testing. | 7 | 12 |
| **ecommerce** | E-commerce application with payments, inventory, and full-stack TDD pipeline. | 7 | 15 |
| **cli** | Command-line tool with robust argument parsing, testing, and security hardening. | 4 | 12 |
| **extension** | Browser extension with content scripts, background workers, and security review. | 5 | 13 |
| **ai-app** | AI-powered application with LLM integration, prompt engineering, and full-stack pipeline. | 7 | 14 |
| **realtime** | Real-time application with WebSocket/SSE, live data sync, and concurrency testing. | 7 | 14 |
| **blog** | Blog and CMS with content management, SEO optimization, and responsive design. | 6 | 14 |

## Convention

Each preset lives in its own directory and contains a `preset.yaml` file with the following structure:

```yaml
name: SaaS
description: Full-stack SaaS web application with auth, billing, and complete TDD pipeline.

agents:
  - loomcrafthq/agents/database
  - loomcrafthq/agents/backend
  - loomcrafthq/agents/frontend

skills:
  - obra/superpowers/brainstorming
  - obra/superpowers/test-driven-development
  - anthropics/skills/frontend-design

pipeline:
  - agent: database
    when: "if migrations needed"
  - agent: tester
    mode: tdd
    scope: "database + backend"
  - agent: backend
  - agent: frontend

verification:
  - review-qa
  - tester
  - security

conventions:
  commits: conventional
  branches: "feat/<ticket-id>-<description>"
```

### Fields

- **name** / **description** -- Human-readable preset identity.
- **agents** -- Full refs to agent definitions (e.g. `loomcrafthq/agents/database`). These are the agents that participate in the workflow.
- **skills** -- skills.sh package refs. These get installed into the project to provide domain-specific knowledge and capabilities.
- **pipeline** -- Ordered steps that define the development workflow. Each step specifies an `agent`, and optionally `when` (condition to run), `mode` (e.g. `tdd`, `test-after`), and `scope` (what the agent targets).
- **verification** -- Agents that always run at the end of the pipeline, regardless of which steps were triggered. Typically includes QA, testing, and security review.
- **conventions** -- Project conventions for commits and branch naming.

## Usage

```bash
loomcraft add loomcrafthq/presets/saas
```

Replace `saas` with any preset slug from the table above.

## Community

You can create your own presets and share them from any repository. Follow the same convention:

1. Create a directory for your preset.
2. Add a `preset.yaml` with the fields described above.
3. Reference any agents and skills.sh packages your workflow needs.
4. Publish to any Git repository.

Anyone can then install your preset with:

```bash
loomcraft add your-org/your-repo/your-preset
```

There is no registry -- any public Git repository that follows the convention works.

## License

MIT
