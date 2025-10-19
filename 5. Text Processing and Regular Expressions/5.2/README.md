# 5.2 Advanced Text Tools

## awk scripting for pattern-based text processing
- awk 'pattern { action }' file - Process text line by line
- Built-in variables: $0 (entire line), $1, $2 (fields), NF (number of fields)
- Patterns can be regular expressions, conditions, or special patterns like BEGIN/END

## Field extraction and manipulation
- cut - Extract fields based on delimiters
- awk - More complex field processing and manipulation
- sed - Stream editing with substitution and pattern matching