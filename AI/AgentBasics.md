## Core Concepts

These are my personal understandings,

* Sub-Agent: invoked by parent-agent to do focus, isolation, and parallel work.

  * Example: code-reviewer sub-agent can be invoked by coder agent.

* MCP: tools to access to external systems.

  * Example: agent can invoke Figma MCP tools to read entire frontend design instead of using screenshots.

* Context: loaded at the beginning of the task.

  * Example: agent can read the high level architecture of the project.

* Skill (SOP): loaded as needed by the agent to provide more context.

  * Example: coder agent can use the skill defined to write a daily development summary.

* Hooks: can be invoked pre- post- tool use for safety, style, and legal compliance.

  * Example: run prettier command after WRITE code operation to format the code.
