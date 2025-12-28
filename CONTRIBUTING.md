# Contributing to Agent Manager

Thank you for your interest in contributing to Agent Manager! This document provides guidelines for contributing to this project.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/agent-manager.git
   cd agent-manager
   ```
3. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

### Making Changes

1. **Follow the agent structure standards** defined in [agent-manager.md](agent-manager.md)
2. **Test your changes** using the test fixtures in `tests/`
3. **Update documentation** as needed
4. **Validate your work** using the agent-validator

### Before Submitting

1. **Validate any new/modified agents**:
   ```bash
   # In Claude Code
   "Use the agent-validator to validate agent-validator.md"
   ```

2. **Ensure all test fixtures pass**:
   - Valid agents should pass validation
   - Invalid agents should fail with appropriate errors
   - Warnings should be properly categorized

3. **Update the README** if adding new features

4. **Follow commit message conventions**:
   ```
   feat: add agent validation linter
   fix: correct frontmatter parsing
   docs: update README with validator usage
   test: add test fixture for missing sections
   ```

## Pull Request Process

1. **Update the CHANGELOG** (if applicable) with your changes
2. **Ensure your PR description** explains:
   - What changes you made
   - Why you made them
   - How to test them
3. **Link any related issues**
4. **Wait for review** - maintainers will review and provide feedback

## Code Standards

### Agent File Structure

All agents must follow this structure:

```yaml
---
name: agent-name
description: Clear, concise description
tools: Tool1, Tool2, Tool3
model: sonnet|haiku|opus
---

# Agent Name

## Purpose
[What and why]

## Variables
[Constants]

## Responsibilities
[Bullet list]

## Workflow
[Numbered phases]

## Instructions
[Detailed guidance]

## Output Format
[JSON preferred]

## Success Criteria
[Measurable outcomes]

## Constraints
[Hard rules]
```

### Validation Requirements

- ✅ YAML frontmatter is valid
- ✅ All required sections present
- ✅ Model is sonnet, haiku, or opus
- ✅ Name is lowercase with hyphens
- ✅ Description under 50 words
- ✅ Tools are minimal and justified
- ✅ Workflow has numbered phases
- ✅ Success criteria are measurable

## Testing

### Running Tests

Test your changes against the test fixtures:

```bash
# Valid agent (should pass)
"Use the agent-validator to validate tests/fixtures/valid-agent.md"

# Invalid agents (should fail)
"Use the agent-validator to validate tests/fixtures/invalid-no-frontmatter.md"
"Use the agent-validator to validate tests/fixtures/invalid-bad-model.md"
"Use the agent-validator to validate tests/fixtures/invalid-missing-sections.md"

# Warning-level issues
"Use the agent-validator to validate tests/fixtures/warning-excessive-tools.md"
```

### Adding New Tests

When adding new validation rules:

1. Create test fixtures in `tests/fixtures/`
2. Document expected behavior in `tests/README.md`
3. Verify tests work as expected
4. Update test documentation

## Feature Requests

We welcome feature requests! Current roadmap items:

- [x] Agent validation linter
- [ ] Agent template library
- [ ] Agent dependency analyzer
- [ ] CI/CD for agent testing
- [ ] Web dashboard for agent management

To propose a new feature:

1. **Check existing issues** to avoid duplicates
2. **Open a new issue** with:
   - Clear description of the feature
   - Use cases and benefits
   - Proposed implementation approach
3. **Wait for feedback** before starting work

## Bug Reports

When reporting bugs:

1. **Search existing issues** first
2. **Provide details**:
   - Agent Manager version
   - Claude Code version
   - Steps to reproduce
   - Expected vs actual behavior
   - Relevant agent files (if applicable)
3. **Use the bug report template** (if available)

## Documentation

Good documentation is crucial! When contributing:

- Update README.md for user-facing changes
- Update agent files for technical changes
- Add examples where helpful
- Keep language clear and concise

## Community Guidelines

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn and grow
- Follow the code of conduct

## Questions?

- Open an issue for questions
- Tag with `question` label
- Maintainers will respond

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

## Acknowledgments

Thank you for contributing to Agent Manager! Every contribution helps make this tool better for the community.
