# validator (src/cpis)

Path: `src/cpis/validator.rs`

## Table of Contents

* [fn validate_cpi_format](#fn-validate_cpi_format)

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

