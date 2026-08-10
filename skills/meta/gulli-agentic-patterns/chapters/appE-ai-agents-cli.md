# Appendix E: AI Agents on the CLI

## Core Idea
CLI agents turn a text-based, scriptable, sandboxable environment into an agent workspace. Product choice should follow task shape, repository integration, model access, safety, and auditability rather than a universal “best tool.”

## Tool Profiles from the Book
- **Claude Code**: conversational, architecture-aware work across large codebases.
- **Gemini CLI**: open-source, broad context, multimodal and Google ecosystem integration.
- **Aider**: direct file editing with a Git-centric, auditable workflow.
- **GitHub Copilot CLI**: repository/issue integration and GitHub-native workflows.
- **Terminal-Bench**: evaluates agents on realistic command-line tasks.

## Decision Rules
| Need | Favor |
|---|---|
| Deep cross-repository reasoning | Architecture-aware agent |
| Multimodal/large-context exploration | Multimodal CLI |
| Explicit local Git editing | Git-centric pair programmer |
| Issue-to-PR workflow | GitHub-integrated agent |
| Comparable task performance | Reproducible benchmark |

## Safety Checklist
- Work in a scoped repository or sandbox.
- Review diffs and run tests before commit/push.
- Store prompts and task briefs as versioned context.
- Keep secrets out of transcripts and tool output.
- Record command/action logs and use least privilege.

## Connects To
- **Ch 5**: shell and Git are powerful tools requiring controls.
- **Ch 16**: compare cost, latency, and model capability.
- **Ch 19**: benchmark end-to-end coding outcomes.
