# General Programming Preferences

These preferences apply to all programming languages unless overridden by language-specific preferences.

## Code Formatting
- No trailing whitespace at end of lines
- Remove trailing spaces before committing code

## Control Flow
- Use guard clauses (early returns) instead of `else` when possible
- Return early on error conditions or edge cases
- Keep the happy path at the lowest indentation level
- Minimize nesting depth

### Examples

**Good - guard clause:**
```javascript
function process(val) {
    if (!val) {
        return new Error("empty value");
    }
    // happy path continues
    return doWork(val);
}
```

**Avoid - unnecessary else:**
```javascript
function process(val) {
    if (!val) {
        return new Error("empty value");
    } else {
        return doWork(val);
    }
}
```

**Good - multiple guards:**
```javascript
function calculate(a, b, c) {
    if (a === 0) return 0;
    if (b === 0) return 0;
    if (c === 0) return 0;
    
    return a * b * c;
}
```
