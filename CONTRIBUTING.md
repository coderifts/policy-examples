# Contributing to CodeRifts Policy Examples

We welcome community contributions! If you have a `.coderifts.yml` configuration that works well for your team, share it so others can benefit.

## How to Contribute

1. **Fork** this repository
2. **Add** your `.yml` file to the `examples/` directory
3. **Include a comment header** at the top of your file explaining the use case
4. **Submit a pull request** with a brief description of your configuration

## File Guidelines

- **Naming:** Use lowercase with hyphens, e.g., `my-company-api.yml`
- **Location:** Place your file in the `examples/` directory
- **Header comment:** Start your file with a comment block describing the use case, team size, and key decisions
- **Valid YAML:** Ensure your file is valid YAML before submitting
- **No secrets:** Do not include real webhook URLs, API keys, or team names — use placeholders like `${SLACK_WEBHOOK_URL}` or generic team names

## Comment Header Format

```yaml
# CodeRifts Policy: <Name>
# Use case: <Brief description>
# Team size: <Approximate team size>
# Key decisions:
#   - <Decision 1>
#   - <Decision 2>
#   - <Decision 3>
```

## What Makes a Good Example

- Solves a real-world governance challenge
- Includes domain definitions with realistic path patterns
- Uses features like freeze periods, approval matrix, or risk scoring weights
- Has clear comments explaining non-obvious choices
- Is different enough from existing examples to add value

## Templates vs. Examples

- **Templates** (`templates/` directory) are maintained by the CodeRifts team and ship with the CLI. Do not submit PRs to modify templates.
- **Examples** (`examples/` directory) are community-contributed real-world configurations. This is where your contribution goes.

## Questions?

Open an issue or reach out at [coderifts.com](https://coderifts.com).
