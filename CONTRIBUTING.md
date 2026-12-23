# Contributing to llm-spendcap

Thanks for contributing!

## Setup

```bash
git clone https://github.com/Krish31595/llm-spendcap && cd llm-spendcap
pip install -e ".[test]"
pytest -q
```

## Guidelines

- Keep the proxy small, simple, and focused on budget enforcement.
- Add tests for any new provider route, pricing rule, or edge case.
- Update `spendcap.example.toml` if you add new config options.

## Questions & Ideas

Use [GitHub Discussions](https://github.com/Krish31595/llm-spendcap/discussions) to propose features or share setups.
For security vulnerabilities, see [SECURITY.md](SECURITY.md).
