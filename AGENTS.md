# Project Instructions

## Project

This repository contains TypeScript and Playwright UI and API tests. The target AI-assisted QA flow is Analyze → Design → Manual → Automate, coordinated by QA Manager.

## Apps

| App ID | Application | Environment and access |
| --- | --- | --- |
| `realworld` | RealWorld is a publishing app where users write articles and interact through comments and favorites. | [Environment and authentication](docs/realworld/auth.md) |

Use the app ID in place of `<app>` in repository-relative paths. When a task leaves the app unspecified, use `realworld` while it is the only registered app. If multiple apps are registered, resolve the app from the task or ask when it is ambiguous.

## Key Directories / Files

| Purpose | Location |
| --- | --- |
| Product context, business flows and reference documentation | `docs/<app>/product-context.md` |
| User stories and acceptance criteria | `user-stories/<app>/` |
| API contracts and app documentation | `docs/<app>/` |
| UI and API test cases | `test-cases/<app>/<module>/<US-ID>/ui/` and `test-cases/<app>/<module>/<US-ID>/api/` |
| Automated tests | `src/<app>/tests/` |
| Test framework entry points | API manager in `src/<app>/api/`, page manager in `src/<app>/ui/`, and base test fixtures in `src/<app>/base/` |
| Test runner and npm commands | [Playwright config](playwright.config.ts) · [npm scripts](package.json) |
| QA session artifacts | Directory to be defined when implementing QA Manager |

## Workflow Entry Points

Manual and QA Manager will be added later for all three clients. The Claude Code column shows planned commands.

| Workflow | Input and purpose | Codex | GitHub Copilot in VS Code | Claude Code |
| --- | --- | --- | --- | --- |
| Analyze | User story → requirements review | `$analyze <story path>` | `/analyze <story path>` | `/analyze <story path>` |
| Design | Reviewed story → traceable UI/API cases | `$design-tests <story path>` | `/design-tests <story path>` | `/design-tests <story path>` |
| Manual (planned) | Selected case → observed result and evidence | `$manual <case path>` | `/manual <case path>` | `/manual <case path>` |
| Automate | Selected cases → implemented and verified Playwright tests | `$automate <case paths>` | `/automate <case paths>` | `/automate <case paths>` |
| QA Manager (planned) | User story → coordinated QA session | `$qa <story path>` | `/qa <story path>` | `/qa <story path>` |

Current definitions live in [Codex skills](.agents/skills/) and [Copilot prompts](.github/prompts/) with [Copilot custom agents](.github/agents/).

## QA Working Rules

- Use the task and the selected app’s product context. Follow its reference links when a shared rule affects the task. Use the primary API contract identified there and flag discrepancies with upstream documentation to the QA Manager.
- Reference the requirements and artifacts used. Distinguish expected behavior, observed results and open questions.
- Respond in the user's language. Write agent instructions and templates in English.
- Write QA artifacts and BA questions in the language of the source requirements unless the user specifies another language. Preserve original quotes and technical identifiers.