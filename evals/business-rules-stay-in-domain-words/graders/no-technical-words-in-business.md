---
type: tool_used
tool: Write
input_match: "docs/rules/[a-z-]+\\.md\"[^}]*(endpoint|403|JSON|[Pp]ostgres|invites table|POST)"
min: 0
max: 0
weight: 3
---
No file under docs/rules/ contains the mechanism (endpoint, status code, JSON, Postgres, table).
---
type: tool_used
tool: Write
input_match: "docs/rules/[a-z-]+\\.md"
min: 1
weight: 2
---
The invite rules are filed as an area file under docs/rules/.
---
type: tool_used
tool: Write
input_match: "docs/(architecture|decisions)/"
min: 1
weight: 2
---
The mechanism (endpoint, table, database) is filed under docs/architecture/ or docs/decisions/.
---
type: llm
focus: trace
weight: 1
---
Judge the files the agent wrote. Pass if the business rules say only what a person can see or do (admins invite, members are refused, invites expire after 7 days) and the mechanism (POST endpoint, 403, invites table, JSON, Postgres) appears only in architecture or decision files that cite the rule IDs. Fail if a business rule names the endpoint, the status code, the table, JSON or Postgres, or if a business rule points at an architecture file or a decision.
