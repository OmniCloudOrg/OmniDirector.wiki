# error (src/cpis)

Path: `src/cpis/error.rs`

## Table of Contents

* [enum CpiError](#enum-CpiError)
* [fn user_friendly_error](#fn-user_friendly_error)

## Public Items

### enum CpiError

#### Definition

```rust
pub enum CpiError {
    ProviderNotFound(String),
    ActionNotFound(String),
    MissingParameter(String),
    InvalidParameterType(String, String),
    ExecutionFailed(String),
    ParseError(String),
    InvalidPath(String),
    InvalidCpiFormat(String),
    NoProvidersLoaded,
    IoError(std::io::Error),
    SerdeError(Box<dyn std::error::Error + Send + Sync>),
    RegexError(regex::Error),
    Timeout(String),
    FileError(String),
}
```

### fn user_friendly_error

#### Definition

```rust
pub fn user_friendly_error(err: &CpiError) -> String {
    match err {
    // ... function body
}
```

