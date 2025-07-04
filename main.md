# main (src)

Path: `src/main.rs`

## Table of Contents

* [mod proposal](#mod-proposal)
* [async fn shutdown_system](#async-fn-shutdown_system)

## Public Items

### mod proposal

#### Definition

```rust
pub mod proposal;
```

### async fn shutdown_system

#### Definition

```rust
pub async fn shutdown_system(
    plugin_system: Arc<PluginSystem>,
    executor: Arc<PluginExecutor>,
) -> Result<()> {
    // ... function body
}
```

#### Documentation

Graceful shutdown handler

