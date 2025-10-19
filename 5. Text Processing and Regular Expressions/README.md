# Text Processing and Regular Expressions

## 5.1 Basic Regular Expressions

### Character sets, quantifiers, anchors
- [abc] - Match any character in the set
- [^abc] - Match any character not in the set
- . - Match any single character except newline
- ^ - Match beginning of line
- $ - Match end of line
- * - Match zero or more of preceding character
- + - Match one or more of preceding character
- ? - Match zero or one of preceding character
- {n,m} - Match between n and m occurrences

### Tools: grep, egrep, sed
- grep - Standard regular expression matching
- egrep - Extended regular expressions (equivalent to grep -E)
- sed - Stream editor with regular expression support

## 5.2 Advanced Text Tools

### awk scripting for pattern-based text processing
- awk 'pattern { action }' file - Process text line by line
- Built-in variables: $0 (entire line), $1, $2 (fields), NF (number of fields)
- Patterns can be regular expressions, conditions, or special patterns like BEGIN/END

### Field extraction and manipulation
- cut - Extract fields based on delimiters
- awk - More complex field processing and manipulation
- sed - Stream editing with substitution and pattern matching