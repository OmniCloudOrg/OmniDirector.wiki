# mod (src/api)

Path: `src/api/mod.rs`

## Table of Contents

* [mod index](#mod-index)
* [struct CpiState](#struct-CpiState)
* [async fn rocket](#async-fn-rocket)
* [async fn launch_rocket](#async-fn-launch_rocket)

## Public Items

### mod index

#### Definition

```rust
pub mod index;
```

### struct CpiState

#### Definition

```rust
pub struct CpiState {
    pub cpi_system: Arc<cpis::CpiSystem>,
}
```

### async fn rocket

#### Definition

```rust
pub async fn rocket() -> rocket::Rocket<rocket::Build> {
    // Load environment variables
    let host = env::var("HOST").unwrap_or_else(|_| "0.0.0.0".to_string());
```

### async fn launch_rocket

#### Definition

```rust
pub async fn launch_rocket() {
    rocket().await.launch().await.unwrap();
```

