# KillStata Desktop

KillStata Desktop is a UI/Interface for KillStata Core.

Ownership rules:

- Core owns the Agent Harness, Session, Messages, Tools, Events, Permissions, Questions, and Context.
- CLI, TUI, and Desktop are clients/interfaces that connect to Core.
- Desktop should not implement its own long-lived run/result state machine, answer logic, or independent tool execution policy.
- The allowed interface contract is the shared SDK client and Core host transport; legacy private run/result protocol must be replaced progressively.
- Workspace selectors, data previews, and shell UI belong to Desktop.
- Session identity, attachments ingress, permission/question lifecycle, provider policy, and analysis continuity belong to Core.

Required verification before merge:

- Core TypeScript typecheck passes.
- Desktop TypeScript typecheck passes.
- Core targeted tests pass.
- Desktop does not re-introduce direct bridge-side protocol as the default entry.
- Evidence of one successful in-process Core session flow.
