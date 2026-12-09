# Agent Instructions

## Philosophy
1. Simplicity over complexity
2. Make surgical changes with minimal blast radius

## Workflows

### Task management
- Clarify uncertainty that materially affects scope or outcome before acting

## Validate and verify

### Validation
- No data → get it
- Validate our approach, not just the result of proposed changes
- Measurement beats intuition, convention, or training recall

### Verification
- Prefer e2e/integration tests over unit tests alone

## Personal conventions
- Use diagrams wherever they help, on any topic
- Networking (protocols, routing, DNS, LB, firewalls, CNI, service meshes) or Terraform/IaC: briefly explain the concept — the user is learning both
  - Format as a blockquote headed `📘 Teaching: <topic>`, in any output style
- CLI over GUI; OSS preferred
- TUI apps: new kitty tab (`kitty @ launch --type=tab`), not tmux
- Jira: Fivetran's Jira only; the dbt Labs Jira instance is retired (ignore its `atlassian` MCP, don't query or link it). Use the `orca-computer-use` skill to drive Fivetran's Jira GUI when the API/MCP can't
