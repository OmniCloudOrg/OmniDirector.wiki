# mod (src/cpis)

Path: `src/cpis/mod.rs`

## Module Documentation

# CPI System Module

The CPI (Component Provider Interface) system provides a modular framework for
loading, validating, and executing actions from various providers.

This module implements a thread-safe, concurrent system for managing CPI providers,
handling initialization, registration, validation, and execution of provider actions.

## Key Features

* Thread-safe provider management using concurrent maps
* Parallel loading and validation of providers
* Error tracking and reporting
* Action execution with parameter validation

## Usage

```rust
// Initialize the CPI system
let cpi_system = omni_director::cpis::initialize()?;

// Execute an action on a provider
let result = cpi_system.execute("provider_name", "action_name", params)?;
```

## Table of Contents

* [mod error](#mod-error)
* [mod executor](#mod-executor)
* [mod extensions](#mod-extensions)
* [mod loader](#mod-loader)
* [mod logger](#mod-logger)
* [mod parser](#mod-parser)
* [mod provider](#mod-provider)
* [mod validator](#mod-validator)
* [fn initialize](#fn-initialize)
* [struct CpiSystem](#struct-CpiSystem)
* [fn new](#fn-new)
* [fn load_all_providers_and_extensions](#fn-load_all_providers_and_extensions)
* [fn load_all_providers](#fn-load_all_providers)
* [fn get_providers](#fn-get_providers)
* [fn get_provider_actions](#fn-get_provider_actions)
* [fn get_action_params](#fn-get_action_params)
* [fn execute](#fn-execute)
* [fn get_provider_source](#fn-get_provider_source)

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

### mod extensions

#### Definition

```rust
pub mod extensions;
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

#### Documentation

Initializes the CPI system and loads all providers  This function handles the initialization of the CPI system, ensuring that it only happens once, even when called from multiple threads. It configures  logging, loads all providers, and returns a usable CPI system instance. 

##### Returns

* `Result<CpiSystem, CpiError>` - A Result containing either a fully initialized 
 CPI system or an error if initialization failed 

##### Examples

 ``` let cpi_system = match cpis::initialize() { Ok(system) => system, Err(e) => { error!("Failed to initialize CPI system: {}", e); return Err(e.into()); } }; ```

### struct CpiSystem

#### Definition

```rust
pub struct CpiSystem {
    /// Map of provider names to Provider instances
    providers: Arc<DashMap<String, Provider>>,
    /// Map of provider names to their source file paths
    /// This enables proper error reporting and debugging
    provider_sources: Arc<DashMap<String, String>>,
    /// Extension manager for dynamically loaded extensions
    pub extensions: Arc<ExtensionManager>,
}
```

#### Documentation

Main struct representing the CPI system  This struct provides the public API for the CPI system, allowing clients to load, query, and execute provider actions. It uses thread-safe data structures to enable concurrent access from multiple threads.

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
    // ... function body
}
```

#### Documentation

Creates a new CPI system instance  This creates a new instance that shares the same underlying data with all other instances, enabling efficient sharing of providers across multiple parts of the application. 

##### Returns

 A new CPI system instance 

##### Examples

 ``` let cpi_system = CpiSystem::new(); ```

### fn load_all_providers_and_extensions

#### Definition

```rust
    pub fn load_all_providers_and_extensions(&self) -> Result<usize, CpiError> {
        // If providers are already loaded, just return the count
        if !self.providers.is_empty() {
    // ... function body
}
```

#### Documentation

Loads all providers from the ./CPIs directory and all extensions from the ./Extensions directory  This method scans the CPIs and Extensions directories, validates each provider file and extension, and registers valid providers. It handles errors gracefully and provides detailed error reporting. The method can be called from multiple threads safely due to the use of concurrent data structures. 

##### Returns

* `Result<usize, CpiError>` - The number of successfully loaded providers or an error
 

##### Errors

* `CpiError::NoProvidersLoaded` - If no valid providers were found
* Other errors from the validation and registration process
### fn load_all_providers

#### Definition

```rust
    pub fn load_all_providers(&self) -> Result<usize, CpiError> {
        self.load_all_providers_and_extensions()
    }

    /// Validates a provider file using a pre-parsed JSON value
    ///
    /// This is an optimized validation method that accepts a pre-parsed JSON value
    /// to avoid parsing the same content multiple times.
    ///
    /// # Arguments
    ///
    /// * `path` - The path to the provider file
    /// * `json` - The pre-parsed JSON value
    ///
    /// # Returns
    ///
    /// * `Result<(), CpiError>` - Ok if validation passed, or an error
    ///
    /// # Errors
    ///
    /// * `CpiError::InvalidPath` - If the path is invalid
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Loads all providers from the ./CPIs directory  This method is kept for backward compatibility but delegates to the new method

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

### fn get_provider_source

#### Definition

```rust
    pub fn get_provider_source(&self, provider_name: &str) -> Option<String> {
        self.provider_sources.get(provider_name).map(|s| s.value().clone())
    }
}

// Helper function for JSON error location not needed in optimized path
fn find_json_error_location(content: &str, error: &serde_json::Error) -> Option<(usize, usize)> {
    // ... function body
}
```

