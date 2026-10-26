# Prompt-to-query proposal

> Deterministic English-to-query conversion is not implemented.

The UI has a Prompt to query TODO tab. It contains an example and a Back to editor button, but no parser or generated conditions. A Playwright test asserts that prompt generation is not implemented and no Run query control appears.

The 26 October proposal recommends a bounded browser parser, not an AI service. Curated aliases and longest-phrase matching should handle capabilities, developer, ownership flags, quoted comparisons, negation, and explicit groups. Examples include "Apps by Microsoft", "Teams-owned apps with bots", "bot-only apps", and apps whose name contains `"calendar"`. "Microsoft apps with bots or tabs" needs explicit grouping or a user choice.

Tokenize quoted text, parentheses, connectors, and known phrases; parse a bounded grammar and construct the existing schema-aware query tree. Validate field/operator/type/value, preserve source spans, and show the interpretation in the editor. Require explicit Run before execution; do not alter the draft until accepted. Return **converted**, **needs disambiguation**, or **unsupported**. Reject unparenthesized AND/OR mixtures and unknown words rather than dropping them. The same input and schema should produce the same semantic tree.

Preserve existing preset, ring, missing-field, and same-variant semantics. Do not infer app popularity, security, or suitability from unrelated properties. Test accepted phrases against expected query trees and result sets; reject ambiguous, unsupported, and partially understood input.

This is a future design proposal, not an approved feature. Preserve normal query semantics and keep conversion client-side. See [Query editor](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-03-query-editor) and [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance).

## Related

- [Roadmap](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-roadmap)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions)
