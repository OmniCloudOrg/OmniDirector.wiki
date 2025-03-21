# mod (src/cpis)

Path: `src/cpis/mod.rs`

## Table of Contents

* [mod parser](#mod-parser)
* [mod executor](#mod-executor)
* [mod provider](#mod-provider)
* [mod error](#mod-error)
* [mod validator](#mod-validator)
* [mod logger](#mod-logger)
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

### mod parser

#### Definition

```rust
pub mod parser;
```

### mod executor

#### Definition

```rust
pub mod executor;
```

### mod provider

#### Definition

```rust
pub mod provider;
```

### mod error

#### Definition

```rust
pub mod error;
```

### mod validator

#### Definition

```rust
pub mod validator;
```

### mod logger

#### Definition

```rust
pub mod logger;
```

### fn initialize

#### Definition

```rust
pub fn initialize() -> Result<CpiSystem, error::CpiError> {
    info!("Initializing CPI system");
```

### struct CpiSystem

#### Definition

```rust
pub struct CpiSystem {
    providers: HashMap<String, Arc<Provider>>,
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
    pub fn load_all_providers(&mut self) -> Result<usize, CpiError> {
        // Try multiple possible locations for the CPIs directory
        let possible_paths = [
            Path::new("./CPIs"),
            Path::new("CPIs"),
            Path::new("../CPIs"),
            Path::new("./cpi_system/CPIs"),
            // Add current executable directory + CPIs
            &std::env::current_exe().par_iter().ok().map(|mut p| {
    // ... function body
}
```

### fn register_provider

#### Definition

```rust
    pub fn register_provider(&mut self, path: PathBuf, should_test: bool) -> Result<(), CpiError> {
        info!("Registering provider from: {:?}", path);
```

### fn get_providers

#### Definition

```rust
    pub fn get_providers(&self) -> Vec<String> {
        let providers = self.providers.keys().cloned().collect();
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
    pub fn get_action_params(&self, provider_name: &str, action_name: &str) -> Result<Vec<String>, CpiError> {
        let provider = self.get_provider(provider_name)?;
```

### fn execute

#### Definition

```rust
    pub fn execute(&self, provider_name: &str, action_name: &str, params: HashMap<String, Value>) -> Result<Value, CpiError> {
        let provider = self.get_provider(provider_name)?;
```

