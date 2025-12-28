# Agent Validator Quick Reference

A quick guide for using the agent-validator to validate your Claude Code agents.

## What is the Agent Validator?

The agent-validator is a specialized linter that checks your agent files against:
- Anthropic 2025 best practices
- Agent Manager standards
- Required structure and sections
- Best practice guidelines

## Quick Start

```bash
# In Claude Code
"Use the agent-validator to validate .claude/agents/my-agent.md"
```

## Understanding Validation Results

The validator returns a JSON report with four severity levels:

### 1. 🔴 CRITICAL (Must Fix)
- Missing frontmatter
- Invalid YAML syntax
- Missing required frontmatter fields

**Action:** Fix immediately - agent won't work without these

### 2. 🟠 ERROR (Should Fix)
- Invalid model value (not sonnet/haiku/opus)
- Missing required sections
- Incorrect field formats

**Action:** Fix before deploying - violates standards

### 3. 🟡 WARNING (Recommended)
- Excessive tool count (>10 tools)
- Missing optional sections
- Suboptimal patterns

**Action:** Consider fixing - improves quality

### 4. 🔵 SUGGESTION (Nice to Have)
- Additional improvements
- Style enhancements
- Extra documentation

**Action:** Optional - enhances maintainability

## Common Validation Errors

### Error: Missing Frontmatter

```
{
  "frontmatter": {
    "status": "invalid",
    "errors": [{
      "issue": "No YAML frontmatter found",
      "fix": "Add frontmatter at top of file between --- delimiters",
      "severity": "critical"
    }]
  }
}
```

**Fix:**
```yaml
---
name: my-agent
description: Brief description of what this agent does
tools: Read, Write, Bash
model: sonnet
---
```

### Error: Invalid Model

```
{
  "frontmatter": {
    "errors": [{
      "field": "model",
      "issue": "Invalid model value 'gpt-4'",
      "fix": "Use one of: sonnet, haiku, opus",
      "severity": "critical"
    }]
  }
}
```

**Fix:**
```yaml
model: sonnet  # or haiku, or opus
```

### Error: Missing Required Sections

```
{
  "sections": {
    "missing_required": ["Success Criteria", "Constraints"],
    "errors": [{
      "section": "Success Criteria",
      "issue": "Required section missing",
      "severity": "error"
    }]
  }
}
```

**Fix:** Add the missing sections:
```markdown
## Success Criteria
- ✅ Agent completes task successfully
- ✅ Output format is valid
- ✅ All validations pass

## Constraints
- ❌ NEVER skip validation steps
- ✅ ALWAYS return JSON output
```

### Warning: Excessive Tools

```
{
  "best_practices": {
    "issues": [{
      "category": "Tool Selection",
      "issue": "Tools list includes 15 tools (excessive)",
      "recommendation": "Minimize to essential tools only",
      "severity": "warning"
    }]
  }
}
```

**Fix:** Remove unnecessary tools from frontmatter:
```yaml
# Before (too many)
tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch, WebSearch, Task, TodoWrite, AskUserQuestion, NotebookEdit, EnterPlanMode, ExitPlanMode, Skill

# After (minimal)
tools: Read, Write, Bash
```

## Required Frontmatter Fields

```yaml
---
name: agent-name              # lowercase, hyphenated
description: Short description # under 50 words
tools: Tool1, Tool2           # comma-separated
model: sonnet                 # sonnet, haiku, or opus
---
```

## Required Sections Checklist

- [ ] `## Purpose` - What and why
- [ ] `## Responsibilities` - Bullet list of duties
- [ ] `## Workflow` - Numbered phases
- [ ] `## Instructions` - Detailed guidance
- [ ] `## Output Format` - Expected structure (JSON preferred)
- [ ] `## Success Criteria` - Measurable outcomes (✅/❌)
- [ ] `## Constraints` - Hard rules (❌/✅)

## Optional But Recommended Sections

- `## Variables` - Constants used throughout
- `## References` - Related documentation
- `## Examples` - Usage examples
- `## Integration` - How this agent connects to others

## Validation Score

The validator provides a pass rate:

- **100%**: Perfect! All checks passed
- **90-99%**: Excellent, minor improvements possible
- **75-89%**: Good, some issues to address
- **50-74%**: Needs work, multiple violations
- **<50%**: Major issues, significant refactoring needed

## Best Practices for Validation

### 1. Validate Early and Often
```bash
# After creating a new agent
"Use the agent-validator to validate the new agent"

# After making changes
"Use the agent-validator to validate the updated agent"
```

### 2. Fix Critical Issues First
- Start with frontmatter errors
- Then fix missing sections
- Finally address warnings and suggestions

### 3. Use Validation in Your Workflow
1. Create/modify agent
2. Validate with agent-validator
3. Fix issues
4. Validate again
5. Commit when passing

### 4. Integrate with Agent Manager
```bash
# Agent Manager can use the validator during creation
"Use the agent-manager to create a new agent, then validate it"
```

## Example Validation Flow

```bash
# Step 1: Create or modify agent
"Use the agent-manager to create a new data-processor agent"

# Step 2: Validate
"Use the agent-validator to validate .claude/agents/data-processor.md"

# Step 3: Review output
# {
#   "validation_status": "warning",
#   "score": {"pass_rate": "95%"},
#   "best_practices": {
#     "issues": [{
#       "category": "Output Format",
#       "recommendation": "Consider adding JSON structure example"
#     }]
#   }
# }

# Step 4: Fix issues
"Update the data-processor agent to include JSON output example"

# Step 5: Validate again
"Use the agent-validator to validate .claude/agents/data-processor.md"

# Step 6: Commit when passing
# {
#   "validation_status": "pass",
#   "score": {"pass_rate": "100%"}
# }
```

## Validation Report Structure

```json
{
  "validation_status": "pass|fail|warning",
  "agent_name": "agent-name",
  "file_path": "/path/to/agent.md",
  "score": {
    "total_checks": 25,
    "passed": 24,
    "failed": 0,
    "warnings": 1,
    "pass_rate": "96%"
  },
  "frontmatter": {
    "status": "valid",
    "errors": [],
    "warnings": []
  },
  "sections": {
    "status": "valid",
    "missing_required": [],
    "errors": []
  },
  "best_practices": {
    "status": "warning",
    "issues": [
      {
        "category": "Documentation",
        "recommendation": "Add usage examples",
        "severity": "suggestion"
      }
    ]
  },
  "summary": {
    "overall_status": "pass",
    "critical_issues": 0,
    "can_proceed": true,
    "next_steps": []
  }
}
```

## Tips for Writing Validation-Friendly Agents

1. **Start with the template** from agent-manager.md
2. **Use the standard section headers** exactly as shown
3. **Keep tools minimal** (fewer than 10)
4. **Use JSON for output formats** when possible
5. **Make success criteria measurable** with checkboxes
6. **Number workflow phases** clearly
7. **Keep description under 50 words**
8. **Use lowercase-hyphenated names**

## Troubleshooting

### Validator Not Found
```bash
# Ensure agent-validator.md is in the right place
ls ~/.claude/agents/agent-validator.md

# If missing, copy it
cp agent-validator.md ~/.claude/agents/
```

### Validation Hangs
- Check file path is correct
- Ensure agent file is readable
- Verify no syntax errors in YAML

### False Positives
- Report issues on GitHub
- Provide the agent file
- Include validation output

## Resources

- [Agent Manager Documentation](README.md)
- [Agent Validator Specification](agent-validator.md)
- [Test Fixtures](tests/fixtures/)
- [Contributing Guide](CONTRIBUTING.md)
- [Anthropic Best Practices](https://www.anthropic.com/engineering/building-effective-agents)

## Quick Command Reference

```bash
# Validate an agent
"Use the agent-validator to validate PATH"

# Validate after creation
"Use the agent-manager to create AGENT, then validate it"

# Validate all test fixtures
"Use the agent-validator to validate tests/fixtures/valid-agent.md"
"Use the agent-validator to validate tests/fixtures/invalid-no-frontmatter.md"
```

---

**Remember:** The validator is a tool to help you, not a strict gatekeeper. Use it to improve your agents, but apply judgment for your specific use case.
