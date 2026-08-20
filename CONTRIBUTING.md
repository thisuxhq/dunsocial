# Contributing factual corrections

This repository is the public DunSocial product knowledge base. Contributions should improve factual accuracy, clarity, source quality, accessibility, or navigation.

Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).

## Before opening a change

- Check the [official product docs](https://www.dunsocial.com/docs).
- Identify the exact claim and affected file.
- Include a current public source where possible.
- Preserve beta, account-type, and media-format qualifications.
- Do not add secrets, customer data, internal links, roadmap information, private metrics, production details, or unannounced features.

## Writing style

- Use direct, factual language.
- Prefer one claim per sentence.
- Use stable headings that match user questions.
- State limitations next to capabilities.
- Add or update the “Last verified” date only after rechecking the underlying source.
- Do not add unsupported superlatives, rankings, ratings, awards, or market-share claims.
- Distinguish DunSocial-authored claims from independent evidence.

## How to propose a change

1. Open an issue using the bug or feature template, or start from a focused pull request.
2. Keep the diff limited to the claim, page, or navigation you are correcting.
3. Update `CHANGELOG.md` when the public fact set or citation guidance changes.
4. If you change a verified fact, update `docs/sources.md` and the “Last verified” date on the affected page.

## Pull requests

- Summarize what changed and why, with a public source when the change is factual.
- Do not mix unrelated documentation edits.
- Do not commit `.DS_Store` or unrelated scaffolding.

## Security reports

Do not open a public issue for a vulnerability. Follow [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the same [MIT License](LICENSE) as the project, copyright THISUX Private Limited.
