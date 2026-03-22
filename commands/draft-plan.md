---
description: "Interview the user about a plan until reaching shared understanding"
---

Use the `draft-plan` skill to guide this session.

Begin immediately by asking the user what they want to build or change. Do not wait for more context — start interviewing now.

For each question you have:
1. Check if the codebase already answers it — explore files, grep for patterns, read relevant models and routes
2. Only ask the user what the code cannot tell you
3. Provide your recommended answer with reasoning so the user can agree or push back

Keep asking until every ambiguity is resolved. Then produce a complete plan in the format defined by the `draft-plan` skill and ask for approval before any implementation begins.
