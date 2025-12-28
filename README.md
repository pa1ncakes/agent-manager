# Agent Manager

A specialized Claude Code agent that creates and refactors other agents using Anthropic's latest 2025 best practices.

## What It Does

Agent Manager automates the creation and maintenance of Claude Code agents by:
- Fetching latest Anthropic documentation and best practices
- Applying standardized agent architecture patterns
- Optimizing tool selection and usage
- Ensuring progressive disclosure patterns
- Maintaining consistency across your agent ecosystem

## Installation

### Quick Install (Recommended)

```bash
curl -o ~/.claude/agents/agent-manager.md https://raw.githubusercontent.com/pa1ncakes/agent-manager/main/agent-manager.md
```

### Manual Install

1. Clone this repository:
```bash
git clone https://github.com/pa1ncakes/agent-manager.git
```

2. Copy the agent file:
```bash
cp agent-manager/agent-manager.md ~/.claude/agents/
```

### Verification

Open Claude Code and verify installation:
```bash
claude
# Then type: "list available agents"
```

You should see `agent-manager` in the list.

## Usage

### Creating a New Agent

```bash
# In Claude Code
"Use agent-manager to create a deployment-validator agent that checks if services are ready for deployment"
```

Agent Manager will:
1. Research existing patterns in your `.claude/agents/` directory
2. Fetch latest Anthropic best practices
3. Design the agent architecture
4. Create the agent file with proper structure
5. Update your agent documentation

### Refactoring Existing Agents

```bash
# In Claude Code
"Use agent-manager to refactor my test-runner agent to follow latest best practices"
```

Agent Manager will:
1. Analyze your current agent implementation
2. Compare against Anthropic's 2025 standards
3. Apply improvements while preserving functionality
4. Update documentation and tool configurations

## Features

### Anthropic 2025 Best Practices
- **Progressive Disclosure**: Three-level information loading
- **Orchestrator-Workers Pattern**: Clear delegation hierarchies
- **Tool Optimization**: Minimal, justified tool selection
- **Transparent Workflows**: Numbered phases with validation gates
- **Structured Outputs**: JSON-formatted results

### Agent Architecture Patterns
- Workflow patterns (prompt chaining, routing, parallelization)
- Agent patterns (orchestrator-workers, evaluator-optimizer)
- Tool design best practices (poka-yoke principles)
- Security-first approach

### Quality Assurance
- Validates YAML frontmatter
- Ensures all required sections present
- Checks against latest Anthropic documentation
- Maintains backward compatibility on refactors

### Agent Validator
The **agent-validator** is a specialized linter agent that validates agent files against Anthropic 2025 standards:
- Comprehensive frontmatter validation (fields, syntax, values)
- Required sections checking (7 mandatory sections)
- Best practices auditing (tool count, workflow structure, output format)
- Detailed JSON validation reports with actionable fixes
- Critical/Error/Warning/Suggestion severity levels

**Usage:**
```bash
# In Claude Code
"Use the agent-validator to validate .claude/agents/my-agent.md"
```

See [agent-validator.md](agent-validator.md) for full documentation.

## Requirements

- Claude Code CLI installed
- `.claude/agents/` directory in your home directory
- Internet connection (for fetching latest Anthropic docs)

## Examples

### Example 1: Create a Database Migration Agent
```
Input: "Use agent-manager to create a db-migration agent that validates and runs database migrations safely"

Output: Creates .claude/agents/db-migration.md with:
- Proper YAML frontmatter
- Multi-phase validation workflow
- Rollback procedures
- JSON status output
- Success criteria
```

### Example 2: Refactor Legacy Agent
```
Input: "Use agent-manager to refactor my api-tester agent"

Output: Updates existing agent with:
- Modern structure (adds missing sections)
- Optimized tools (removes redundancies)
- Progressive disclosure patterns
- Latest Anthropic best practices
- Backward compatible output
```

## Output Format

Agent Manager returns structured JSON:

```json
{
  "action": "create",
  "agent_name": "new-agent-name",
  "file_path": ".claude/agents/new-agent-name.md",
  "model": "sonnet",
  "tools": ["Read", "Write", "Bash"],
  "workflow_phases": 4,
  "anthropic_patterns_applied": [
    "Progressive disclosure",
    "Orchestrator-workers",
    "Clear tool boundaries"
  ],
  "status": "created"
}
```

## Architecture

Agent Manager follows its own best practices:
- **Model**: Sonnet (complex reasoning required)
- **Tools**: Read, Write, Edit, Glob, Grep, Bash, WebFetch, WebSearch
- **Pattern**: Orchestrator with 5-phase workflow
- **Output**: Structured JSON with validation results

## Troubleshooting

### Agent Not Found
```bash
# Ensure .claude/agents directory exists
mkdir -p ~/.claude/agents

# Reinstall
curl -o ~/.claude/agents/agent-manager.md https://raw.githubusercontent.com/pa1ncakes/agent-manager/main/agent-manager.md
```

### Permission Denied
```bash
# Fix permissions
chmod 644 ~/.claude/agents/agent-manager.md
```

### Cannot Fetch Anthropic Docs
- Check internet connection
- Verify WebFetch tool is available in Claude Code
- Manually review docs at https://www.anthropic.com/engineering

## Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Follow existing agent structure standards
4. Submit a pull request

## Roadmap

- [x] Add agent validation linter (see [agent-validator.md](agent-validator.md))
- [ ] Create agent template library
- [ ] Build agent dependency analyzer
- [ ] Add CI/CD for agent testing
- [ ] Create web dashboard for agent management

## References

### Anthropic Documentation
- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)

### Related Projects
- [Claude Code](https://claude.com/claude-code)
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk)

## License

MIT License - See [LICENSE](LICENSE) file for details

## Author

Built by [@pa1ncakes](https://github.com/pa1ncakes)

## Changelog

### v1.0.0 (2025-12-28)
- Initial release
- Full Anthropic 2025 best practices implementation
- Support for agent creation and refactoring
- Progressive disclosure architecture
- Comprehensive documentation

---

**Meta-automation**: An agent that builds agents 🤖
