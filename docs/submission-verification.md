# Submission verification — 13 December 2026 (IST)

## Reviewer entry points

- Live application: https://docground-review.onrender.com/
- Source repository: https://github.com/bpr-product/ViralLens--DocGround
- Architecture: [system design](system-design.md)
- API and security: [API contract](api.md), [security boundaries](security.md)
- AI-assisted engineering: [development log](../AI_DEVELOPMENT_LOG.md), [AI coding instructions](../CLAUDE.md)
- Demo: recorded separately and supplied with the assignment submission.

The public reviewer repository is a clean source snapshot, without the private development history or local environment files. The application code and test sources correspond to deployed development commit `0bda947b9d5c1c7091374b3df19b59dfa35670a1`; reviewer-facing Markdown is updated to distinguish historical development evidence from current results.

## Actual verification

Development CI run 49013158017 finished successfully on 12 December 2026 (UTC) for the exact deployed runtime commit.

| Gate | Result |
| --- | --- |
| Reproducible dependency installation | Passed |
| Dependency-aware TypeScript checking | Passed |
| Core application regression tests | 184 passed |
| Real native PDF/OCR tests | 17 passed |
| PostgreSQL system integration | 13 passed |
| Total | 214 passed, 0 failed, 0 skipped |
| Database migrations | Passed on disposable CI database |
| Static production build | Passed |

The included GitHub Actions workflow reproduces these checks using a disposable pgvector database, synthetic inputs and test-only settings. The development CI history is private; the included workflow provides a reproducible reviewer-repository check. These are controlled automated results, not a guarantee of correct answers on arbitrary PDFs or external-service availability.

Render reported the exact runtime commit live at 2026-12-12 19:00:12 UTC (13 December, 00:30:12 IST).

## Live findings and known limitations

- A synthetic three-page procurement handbook initially produced 93 chunks but zero structured rows. Re-ingestion after the native layout fix produced 57 chunks, 14 structured rows, no layout warnings, and initially 57 embeddings. Verified examples included the listed unit price, a quantity follow-up, and a stock reservation explanation. Some later conversational questions required clarification incorrectly.
- Subsequent hosted uploads encountered Cloudflare HTTP 429 / provider code 4006. One new copy of the same handbook retained all 57 chunks and 14 table rows but had zero embeddings. The application truthfully marked semantic indexing incomplete and retained text-search access. Groq is an independently metered optional generation fallback, not a replacement embedding model. A PostgreSQL integration test verifies the exact source-based pricing and quantity path with zero vectors and no additional provider inference calls.
- The workspace also hit its configured hourly question allowance during repeated manual testing. This and external provider restrictions are distinct from extraction failures.
- Full live conversational acceptance has not passed. General questions, broad summaries, unusual layouts and implicit references can still abstain or require clarification. The free deployment is not a production availability or universal accuracy guarantee. No additional paid services or limits were enabled for submission.
- The application uses heuristic PDF layout/OCR and bounded evidence retrieval. Review citations and the original PDF; unsupported content must not be presented as a verified answer. The security design reduces risk but is not a universal prompt-injection detector or malicious-PDF sandbox.

## How to review

Open the live application, create a personal account, upload a small non-sensitive PDF, and ask a factual question with a known answer. Open Answer details to examine the source page. Try an unsupported question and library metadata. For the local setup and test commands, follow the [README](../README.md). Do not use hosted reviewer data for disposable integration tests.
