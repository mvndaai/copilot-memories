# Go Coding Preferences

See `/memories/programming-preferences.md` for general preferences that apply across all languages.

## Type Declarations
- Always use `any` instead of `interface{}` (Go 1.18+)
- Never use bare `interface{}` in new code

## Error Handling
- Check errors immediately after function calls
- Don't ignore errors with `_` unless intentional and documented

## Naming Conventions
- Use short variable names for limited scope (e.g., `i`, `err`, `ctx`)
- Use descriptive names for package-level declarations
- Avoid stuttering (e.g., `user.UserID` → `user.ID`)
