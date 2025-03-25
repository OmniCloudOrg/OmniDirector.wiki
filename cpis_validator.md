# validator (src/cpis)

Path: `src/cpis/validator.rs`

## Table of Contents

* [fn validate_cpi_format](#fn-validate_cpi_format)
* [fn parse_cpi_content](#fn-parse_cpi_content)
* [fn load_cpi_from_file](#fn-load_cpi_from_file)

## Public Items

### fn validate_cpi_format

#### Definition

```rust
pub fn validate_cpi_format(context: &str, json: &Value) -> Result<(), CpiError> {
    // Check if it's an object
    if !json.is_object() {
    // ... function body
}
```

### fn parse_cpi_content

#### Definition

```rust
pub fn parse_cpi_content(content: &str) -> Result<Value, CpiError> {
    // Try to identify and handle files that start with comments
    let trimmed_content = content.trim();
```

### fn load_cpi_from_file

#### Definition

```rust
pub fn load_cpi_from_file(file_path: &Path) -> Result<Value, CpiError> {
    use std::fs::File;
```

