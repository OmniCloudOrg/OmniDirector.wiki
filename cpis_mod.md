# mod (src/cpis)

Path: `src/cpis/mod.rs`

## Table of Contents

* [mod error](#mod-error)
* [mod executor](#mod-executor)
* [mod loader](#mod-loader)
* [mod logger](#mod-logger)
* [mod parser](#mod-parser)
* [mod provider](#mod-provider)
* [mod validator](#mod-validator)
* [fn initialize](#fn-initialize)
* [struct CpiSystem](#struct-CpiSystem)
* [fn new](#fn-new)
* [fn load_all_providers](#fn-load_all_providers)
* [fn register_provider](#fn-register_provider)
* [fn get_providers](#fn-get_providers)
* [fn get_provider_actions](#fn-get_provider_actions)
* [fn get_action_params](#fn-get_action_params)
* [fn execute](#fn-execute)

## Public Items

### mod error

#### Definition

```rust
pub mod error;
```

### mod executor

#### Definition

```rust
pub mod executor;
```

### mod loader

#### Definition

```rust
pub mod loader;
```

### mod logger

#### Definition

```rust
pub mod logger;
```

### mod parser

#### Definition

```rust
pub mod parser;
```

### mod provider

#### Definition

```rust
pub mod provider;
```

### mod validator

#### Definition

```rust
pub mod validator;
```

### fn initialize

#### Definition

```rust
pub fn initialize() -> Result<CpiSystem, error::CpiError> {
    // Skip initialization if already done
    if INITIALIZED.load(Ordering::SeqCst) {
    // ... function body
}
```

### struct CpiSystem

#### Definition

```rust
pub struct CpiSystem {
    providers: Arc<DashMap<String, Provider>>,
}
```

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
    // ... function body
}
```

### fn load_all_providers

#### Definition

```rust
    pub fn load_all_providers(&self) -> Result<usize, CpiError> {
        // If providers are already loaded, just return the count
        if !self.providers.is_empty() {
    // ... function body
}
```

### fn register_provider

#### Definition

```rust
    pub fn register_provider(
        &self,
        provider_name: String,
        provider_content: String,
        should_test: bool,
    ) -> Result<(), CpiError> {
    // ... function body
}
```

### fn get_providers

#### Definition

```rust
    pub fn get_providers(&self) -> Vec<String> {
        self.providers
            .iter()
            .map(|entry| entry.key().clone())
            .collect()
    }

    // Get available actions for a provider
    pub fn get_provider_actions(&self, provider_name: &str) -> Result<Vec<String>, CpiError> {
    // ... function body
}
```

### fn get_provider_actions

#### Definition

```rust
    pub fn get_provider_actions(&self, provider_name: &str) -> Result<Vec<String>, CpiError> {
        let provider = self.get_provider(provider_name)?;
```

### fn get_action_params

#### Definition

```rust
    pub fn get_action_params(
        &self,
        provider_name: &str,
        action_name: &str,
    ) -> Result<Vec<String>, CpiError> {
    // ... function body
}
```

### fn execute

#### Definition

```rust
    pub fn execute(
        &self,
        provider_name: &str,
        action_name: &str,
        params: HashMap<String, Value>,
    ) -> Result<Value, CpiError> {
    // ... function body
}
```

