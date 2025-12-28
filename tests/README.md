# Agent Validator Tests

This directory contains test fixtures and documentation for the agent-validator tool.

## Test Fixtures

The `fixtures/` directory contains sample agent files used to test the validator:

### Valid Agents

1. **valid-agent.md**
   - Fully compliant agent following all standards
   - Should pass all validation checks
   - Expected result: `validation_status: "pass"`

### Invalid Agents (Critical Errors)

2. **invalid-no-frontmatter.md**
   - Missing YAML frontmatter entirely
   - Expected result: `validation_status: "fail"`, critical error

3. **invalid-bad-model.md**
   - Invalid model field (`gpt-4` instead of `sonnet/haiku/opus`)
   - Expected result: `validation_status: "fail"`, frontmatter error

4. **invalid-missing-sections.md**
   - Missing required sections (Success Criteria, Constraints)
   - Expected result: `validation_status: "fail"`, section errors

### Warning-Level Issues

5. **warning-excessive-tools.md**
   - Too many tools listed (15 tools)
   - Expected result: `validation_status: "warning"`, best practice warning

## Running Tests

### Manual Testing

Test each fixture individually using Claude Code:

```bash
# In Claude Code
"Use the agent-validator to validate tests/fixtures/valid-agent.md"
"Use the agent-validator to validate tests/fixtures/invalid-no-frontmatter.md"
"Use the agent-validator to validate tests/fixtures/invalid-bad-model.md"
"Use the agent-validator to validate tests/fixtures/invalid-missing-sections.md"
"Use the agent-validator to validate tests/fixtures/warning-excessive-tools.md"
```

### Expected Results

| Fixture | Status | Critical Issues | Warnings |
|---------|--------|----------------|----------|
| valid-agent.md | pass | 0 | 0 |
| invalid-no-frontmatter.md | fail | 1 | 0 |
| invalid-bad-model.md | fail | 1 | 0 |
| invalid-missing-sections.md | fail | 2 | 0 |
| warning-excessive-tools.md | warning | 0 | 1 |

### Automated Testing (Future)

Once CI/CD is set up, tests will run automatically:

```bash
# Future automated test script
./tests/run_validation_tests.sh
```

## Test Coverage

The current test fixtures cover:

- ✅ Valid agent structure
- ✅ Missing frontmatter detection
- ✅ Invalid model field detection
- ✅ Missing required sections detection
- ✅ Excessive tool count warning

### Additional Test Cases Needed

- [ ] Invalid YAML syntax in frontmatter
- [ ] Invalid name format (spaces, uppercase, underscores)
- [ ] Description over 50 words
- [ ] Malformed tools field
- [ ] Empty sections (header exists but no content)
- [ ] Missing workflow numbering
- [ ] Missing JSON output format
- [ ] Non-measurable success criteria

## Creating New Test Fixtures

When adding new test fixtures:

1. Create the file in `tests/fixtures/`
2. Name it descriptively: `{valid|invalid|warning}-{issue-description}.md`
3. Document the expected validation result
4. Update this README with the new test case
5. Add to the Expected Results table

## Integration Testing

To test integration with agent-manager:

```bash
# In Claude Code
"Use the agent-manager to create a new test-integration agent"
# Then validate it
"Use the agent-validator to validate .claude/agents/test-integration.md"
```

The validator should:
- Accept newly created agents from agent-manager
- Return pass status for properly structured agents
- Catch any issues in agent-manager output

## Contributing

When contributing new validation rules:

1. Add corresponding test fixtures
2. Document expected behavior
3. Update this README
4. Ensure backward compatibility
