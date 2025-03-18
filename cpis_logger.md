# logger (src/cpis)

Path: `src/cpis/logger.rs`

## Table of Contents

* [fn init](#fn-init)
* [fn configure_from_env](#fn-configure_from_env)

## Public Items

### fn init

#### Definition

```rust
pub fn init(level: LevelFilter) -> Result<(), SetLoggerError> {
    let mut result = Ok(());
```

### fn configure_from_env

#### Definition

```rust
pub fn configure_from_env() {
    let level = match std::env::var("CPI_LOG_LEVEL").unwrap_or_default().to_uppercase().as_str() {
    // ... function body
}
```

