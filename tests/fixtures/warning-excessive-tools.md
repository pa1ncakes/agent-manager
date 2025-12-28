---
name: warning-excessive-tools
description: This agent has too many tools, which should trigger a warning
tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch, WebSearch, Task, TodoWrite, AskUserQuestion, NotebookEdit, EnterPlanMode, ExitPlanMode, Skill
model: sonnet
---

# Warning Agent - Excessive Tools

## Purpose
This agent tests the validator's ability to detect excessive tool usage as a warning (not a critical error).

## Responsibilities
- Test tool count validation
- Demonstrate warning-level issues
- Show that warnings don't fail validation

## Workflow

### Phase 1: Load Everything
1. Use all the tools
2. Do everything possible
3. Kitchen sink approach

### Phase 2: Process
1. More processing
2. Even more tools

## Instructions
Use all available tools for maximum flexibility (not recommended in practice).

## Output Format

```json
{
  "status": "complete",
  "tools_used": 15
}
```

## Success Criteria
- ✅ All tools available
- ✅ Maximum flexibility achieved

## Constraints
- ❌ NEVER limit tool usage
- ✅ ALWAYS have all tools available
