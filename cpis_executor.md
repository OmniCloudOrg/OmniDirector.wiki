# executor (src/cpis)

Path: `src/cpis/executor.rs`

## Table of Contents

* [fn execute_action](#fn-execute_action)

## Public Items

### fn execute_action

#### Definition

```rust
pub fn execute_action(
    provider: &Provider,
    action_name: &str,
    params: HashMap<String, Value>,
) -> Result<Value, CpiError> {
    // ... function body
}
```

