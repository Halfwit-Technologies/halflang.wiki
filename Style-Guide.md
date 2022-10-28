# Halflang style guide

## Naming

Use PascalCase 

## Comments
Use `//` for single-line comments 
Use `/*` and `*/` for multi-line comments

## Formatting
### Braces
Curly braces are not required when an `if` statement has only one 

```cs
if (string.isEmpty()) return
```

Braces are required for any `if`, `for`, and 'while' statements and expressions, even when the body is empty or contains only a single statement.

```cs
if (string.isEmpty())
    return  // WRONG!

if (string.isEmpty()) {
    return  // Okay
}

if (string.isEmpty()) return  // WRONG
else doLotsOfProcessingOn(string, otherParametersHere)

if (string.isEmpty()) {
    return  // Okay
} else {
    doLotsOfProcessingOn(string, otherParametersHere)
}
```