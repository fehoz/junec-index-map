# junec-index-map design notes

These design notes explain why junec-index-map keeps its index map report sorted, small and free of runtime dependencies.

Goals: index map for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
