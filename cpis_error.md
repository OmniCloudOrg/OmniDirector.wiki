# error (src/cpis)

Path: `src/cpis/error.rs`

## Table of Contents

* [enum PluginError](#enum-PluginError)
* [type PluginResult](#type-PluginResult)
* [struct PluginErrorContext](#struct-PluginErrorContext)
* [trait PluginErrorExt](#trait-PluginErrorExt)

## Public Items

### enum PluginError

#### Definition

```rust
pub enum PluginError {
    #[error("Plugin initialization failed: {0}")]
    InitializationFailed(String),
    
    #[error("Plugin runtime error: {0}")]
    Runtime(String),
    
    #[error("Event system error: {0}")]
    EventSystem(String),
    
    #[error("Plugin not found: {0}")]
    PluginNotFound(String),
    
    #[error("Feature not supported: {0}")]
    FeatureNotSupported(String),
    
    #[error("Missing required parameter: {0}")]
    MissingParameter(String),
    
    #[error("Invalid parameter type for {param}: expected {expected}, got {actual}")]
    InvalidParameterType {
        param: String,
        expected: String,
        actual: String,
    },
    
    #[error("Event handler execution failed: {0}")]
    HandlerExecution(String),
    
    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
    
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("Dynamic library error: {0}")]
    LibLoading(String),
    
    #[error("Plugin validation failed: {0}")]
    ValidationFailed(String),
    
    #[error("Timeout waiting for event response: {0}")]
    Timeout(String),
    
    #[error("Plugin dependency not satisfied: {0}")]
    DependencyNotSatisfied(String),
}
```

### type PluginResult

#### Definition

```rust
pub type PluginResult<T> = Result<T, PluginError>;

/// Plugin-specific error with context
#[derive(Debug)]
pub struct PluginErrorContext {
    pub plugin_name: String,
    pub feature: Option<String>,
    pub event_key: Option<String>,
    pub error: PluginError,
}

    // ... definition continues
;
```

### struct PluginErrorContext

#### Definition

```rust
pub struct PluginErrorContext {
    pub plugin_name: String,
    pub feature: Option<String>,
    pub event_key: Option<String>,
    pub error: PluginError,
}
```

#### Documentation

Plugin-specific error with context

### trait PluginErrorExt

#### Definition

```rust
pub trait PluginErrorExt<T> {
    fn with_plugin_context(
        self,
        plugin_name: impl Into<String>,
        feature: Option<impl Into<String>>,
        event_key: Option<impl Into<String>>,
    ) -> Result<T, PluginErrorContext>;
}
```

#### Documentation

Helper trait for adding context to plugin errors

