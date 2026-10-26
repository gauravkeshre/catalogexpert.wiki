# Query language

> Target rules are stricter than the current two-valued evaluator; see [Query editor](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-03-query-editor).

## Fields and operators

Search name, app ID, title ID, developer, version, and observed nested properties. Suggest exact schema fields rather than silently correcting names. Operators: exists/missing, typed equality/inequality, text contains, and array contains. Distinguish missing, `null`, `false`, empty string, and empty array; reject invalid values and unsupported operators.

## Groups and truth values

First release supports AND/OR groups nested one level. Evaluate each group against one variant, never combine conditions across variants. Return True, False, or Unknown. Existence is always True/False; value comparisons against missing values are Unknown. AND is False if any child is False, True if all True, otherwise Unknown. OR is True if any child is True, False if all False, otherwise Unknown. Include True results; report Unknown counts separately. Reject empty groups.

## Saved definitions

Save the rule tree, name, source constraints, and format version—not result snapshots. Support Run, Edit, Rename, Duplicate, Delete, Import, Export. Execute against the selected dataset's current contents and show freshness and source constraints. Reject unsupported imported formats/operators. Queries contain no credentials and execute no code.

## Related

- [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-specification)
- [User stories](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-user-stories)
- [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance)
- [Query editor](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-03-query-editor)
- [Prompt-to-query proposal](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-09-prompt-search)
