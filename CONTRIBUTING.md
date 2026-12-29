# Contributing

## Report a wrong answer

Use [Report a wrong answer](../../issues/new?template=report-wrong-answer.yml). Say which language, what you asked and what was wrong. A link to the official documentation helps most. Remove names, addresses and anything private first.

## Fix a chamber

1. Edit the chamber's `.pack.json` in `code-languages/`. Every fact needs a source line pointing to an official page.
2. Run `python3 tools/make_belt.py code-languages/` to refresh the fingerprints in `belt.json`, then `python3 tools/check_belt.py code-languages` must print `All belts passed.`
3. Update `SHA256SUMS` (`sha256sum` of every file) and open a pull request.

Changing a chamber changes its fingerprint, so one pull request should fix one thing.

Everything here is published under CC-BY-4.0.
