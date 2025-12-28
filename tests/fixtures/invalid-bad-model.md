---
name: invalid-bad-model
description: This agent has an invalid model specified in frontmatter
tools: Read, Write
model: gpt-4
---

# Invalid Agent - Bad Model

## Purpose
This agent tests validator detection of invalid model field.

## Responsibilities
- Test model validation
- Demonstrate error handling

## Workflow

### Phase 1: Initialize
1. Load configuration
2. Validate inputs

## Instructions
Execute the workflow phases in order.

## Output Format

```json
{
  "status": "complete"
}
```

## Success Criteria
- ✅ Workflow completes

## Constraints
- ❌ NEVER skip validation
- ✅ ALWAYS return JSON
