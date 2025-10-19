# 4.1 Shell Expansion and Operators

## Wildcards, brace expansion, tilde expansion
- * - Matches any number of characters
- ? - Matches a single character
- [abc] - Matches any character in brackets
- {1,2,3} - Brace expansion for multiple values
- ~ - Tilde expansion for home directory

## Command substitution, quoting, and escaping
- $(command) - Execute command and substitute output
- `command` - Older syntax for command substitution
- " " - Double quotes preserve literal value except for $, `, \
- ' ' - Single quotes preserve exact literal value
- \ - Escape character to treat next character literally