# context (src/cpis)

Path: `src/cpis/context.rs`

## Module Documentation

# Server Context

Provides plugins with access to core system services and capabilities.
This is the main interface plugins use to interact with the system.

## Table of Contents

* [trait ServerContext](#trait-ServerContext)
* [enum LogLevel](#enum-LogLevel)
* [fn as_str](#fn-as_str)
* [struct SystemCommandResult](#struct-SystemCommandResult)
* [struct SystemMetrics](#struct-SystemMetrics)
* [enum ServerError](#enum-ServerError)
* [struct CpiServerContext](#struct-CpiServerContext)
* [fn new](#fn-new)
* [struct ServerContextBuilder](#struct-ServerContextBuilder)
* [fn new](#fn-new)
* [fn with_event_system](#fn-with_event_system)
* [fn with_feature_registry](#fn-with_feature_registry)
* [fn with_argument_manager](#fn-with_argument_manager)
* [fn with_region_id](#fn-with_region_id)
* [fn build](#fn-build)

## Public Items

### trait ServerContext

#### Definition

```rust
pub trait ServerContext: Send + Sync + Debug {
    /// Get access to the event system
    fn events(&self) -> Arc<EventSystem>;
    
    /// Get the region/node identifier
    fn region_id(&self) -> &str;
    
    /// Log a message at the specified level
    fn log(&self, level: LogLevel, message: &str);
    
    /// Send data to a specific client/player
    async fn send_to_client(&self, client_id: &str, data: &[u8]) -> Result<(), ServerError>;
    
    /// Broadcast data to all clients
    async fn broadcast(&self, data: &[u8]) -> Result<(), ServerError>;
    
    /// Get access to the feature registry
    fn features(&self) -> Arc<FeatureRegistry>;
    
    /// Get access to the argument manager
    fn arguments(&self) -> Arc<ArgumentManager>;
    
    /// Execute a system command with elevated privileges
    async fn execute_system_command(&self, command: &str, args: &[&str]) -> Result<SystemCommandResult, ServerError>;
    
    /// Store persistent data for a plugin
    async fn store_plugin_data(&self, plugin_name: &str, key: &str, data: &Value) -> Result<(), ServerError>;
    
    /// Retrieve persistent data for a plugin
    async fn get_plugin_data(&self, plugin_name: &str, key: &str) -> Result<Option<Value>, ServerError>;
    
    /// Delete persistent data for a plugin
    async fn delete_plugin_data(&self, plugin_name: &str, key: &str) -> Result<(), ServerError>;
    
    /// Get system metrics
    async fn get_system_metrics(&self) -> Result<SystemMetrics, ServerError>;
    
    /// Schedule a task to run later
    async fn schedule_task(&self, delay_ms: u64, task_data: Value) -> Result<Uuid, ServerError>;
    
    /// Cancel a scheduled task
    async fn cancel_task(&self, task_id: Uuid) -> Result<(), ServerError>;
}
```

#### Documentation

Server context trait that provides plugins with system access

### enum LogLevel

#### Definition

```rust
pub enum LogLevel {
    Trace,
    Debug,
    Info,
    Warn,
    Error,
}
```

#### Documentation

Log levels for the logging system

### fn as_str

#### Definition

```rust
    pub fn as_str(&self) -> &'static str {
        match self {
            LogLevel::Trace => "TRACE",
            LogLevel::Debug => "DEBUG",
            LogLevel::Info => "INFO",
            LogLevel::Warn => "WARN",
            LogLevel::Error => "ERROR",
        }
    }
}

/// Result of a system command execution
#[derive(Debug, Clone)]
pub struct SystemCommandResult {
    pub exit_code: i32,
    pub stdout: String,
    pub stderr: String,
    pub execution_time_ms: u64,
}

/// System metrics for monitoring
    // ... function definition continues
    // ... function body
}
```

### struct SystemCommandResult

#### Definition

```rust
pub struct SystemCommandResult {
    pub exit_code: i32,
    pub stdout: String,
    pub stderr: String,
    pub execution_time_ms: u64,
}
```

#### Documentation

Result of a system command execution

### struct SystemMetrics

#### Definition

```rust
pub struct SystemMetrics {
    pub cpu_usage_percent: f64,
    pub memory_usage_mb: u64,
    pub memory_total_mb: u64,
    pub disk_usage_mb: u64,
    pub disk_total_mb: u64,
    pub network_rx_bytes: u64,
    pub network_tx_bytes: u64,
    pub uptime_seconds: u64,
    pub active_connections: u32,
}
```

#### Documentation

System metrics for monitoring

### enum ServerError

#### Definition

```rust
pub enum ServerError {
    #[error("Client not found: {0}")]
    ClientNotFound(String),
    
    #[error("Network error: {0}")]
    NetworkError(String),
    
    #[error("System command failed: {0}")]
    SystemCommandFailed(String),
    
    #[error("Data storage error: {0}")]
    DataStorageError(String),
    
    #[error("Permission denied: {0}")]
    PermissionDenied(String),
    
    #[error("Resource not available: {0}")]
    ResourceUnavailable(String),
    
    #[error("Internal error: {0}")]
    InternalError(String),
}
```

#### Documentation

Server errors that can occur in the context

### struct CpiServerContext

#### Definition

```rust
pub struct CpiServerContext {
    event_system: Arc<EventSystem>,
    feature_registry: Arc<FeatureRegistry>,
    argument_manager: Arc<ArgumentManager>,
    region_id: String,
    data_store: Arc<tokio::sync::RwLock<std::collections::HashMap<String, Value>>>,
    metrics: Arc<tokio::sync::RwLock<SystemMetrics>>,
}
```

#### Documentation

Default implementation of ServerContext for the CPI system

### fn new

#### Definition

```rust
    pub fn new(
        event_system: Arc<EventSystem>,
        feature_registry: Arc<FeatureRegistry>,
        argument_manager: Arc<ArgumentManager>,
        region_id: String,
    ) -> Self {
        Self {
            event_system,
            feature_registry,
            argument_manager,
            region_id,
            data_store: Arc::new(tokio::sync::RwLock::new(std::collections::HashMap::new())),
            metrics: Arc::new(tokio::sync::RwLock::new(SystemMetrics::default())),
        }
    }
}

#[async_trait]
impl ServerContext for CpiServerContext {
    fn events(&self) -> Arc<EventSystem> {
        Arc::clone(&self.event_system)
    // ... function definition continues
    // ... function body
}
```

### struct ServerContextBuilder

#### Definition

```rust
pub struct ServerContextBuilder {
    event_system: Option<Arc<EventSystem>>,
    feature_registry: Option<Arc<FeatureRegistry>>,
    argument_manager: Option<Arc<ArgumentManager>>,
    region_id: Option<String>,
}
```

#### Documentation

Helper context builder for creating server contexts

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
            event_system: None,
            feature_registry: None,
            argument_manager: None,
            region_id: None,
        }
    }
    
    pub fn with_event_system(mut self, event_system: Arc<EventSystem>) -> Self {
        self.event_system = Some(event_system);
        self
    }
    
    pub fn with_feature_registry(mut self, feature_registry: Arc<FeatureRegistry>) -> Self {
        self.feature_registry = Some(feature_registry);
        self
    }
    
    pub fn with_argument_manager(mut self, argument_manager: Arc<ArgumentManager>) -> Self {
        self.argument_manager = Some(argument_manager);
    // ... function body
}
```

### fn with_event_system

#### Definition

```rust
    pub fn with_event_system(mut self, event_system: Arc<EventSystem>) -> Self {
        self.event_system = Some(event_system);
        self
    }
    
    pub fn with_feature_registry(mut self, feature_registry: Arc<FeatureRegistry>) -> Self {
        self.feature_registry = Some(feature_registry);
        self
    }
    
    pub fn with_argument_manager(mut self, argument_manager: Arc<ArgumentManager>) -> Self {
        self.argument_manager = Some(argument_manager);
        self
    }
    
    pub fn with_region_id(mut self, region_id: String) -> Self {
        self.region_id = Some(region_id);
        self
    }
    
    pub fn build(self) -> Result<Arc<CpiServerContext>, ServerError> {
    // ... function body
}
```

### fn with_feature_registry

#### Definition

```rust
    pub fn with_feature_registry(mut self, feature_registry: Arc<FeatureRegistry>) -> Self {
        self.feature_registry = Some(feature_registry);
        self
    }
    
    pub fn with_argument_manager(mut self, argument_manager: Arc<ArgumentManager>) -> Self {
        self.argument_manager = Some(argument_manager);
        self
    }
    
    pub fn with_region_id(mut self, region_id: String) -> Self {
        self.region_id = Some(region_id);
        self
    }
    
    pub fn build(self) -> Result<Arc<CpiServerContext>, ServerError> {
        let event_system = self.event_system
            .ok_or_else(|| ServerError::InternalError("Event system not provided".to_string()))?;
        let feature_registry = self.feature_registry
            .ok_or_else(|| ServerError::InternalError("Feature registry not provided".to_string()))?;
        let argument_manager = self.argument_manager
    // ... function definition continues
    // ... function body
}
```

### fn with_argument_manager

#### Definition

```rust
    pub fn with_argument_manager(mut self, argument_manager: Arc<ArgumentManager>) -> Self {
        self.argument_manager = Some(argument_manager);
        self
    }
    
    pub fn with_region_id(mut self, region_id: String) -> Self {
        self.region_id = Some(region_id);
        self
    }
    
    pub fn build(self) -> Result<Arc<CpiServerContext>, ServerError> {
        let event_system = self.event_system
            .ok_or_else(|| ServerError::InternalError("Event system not provided".to_string()))?;
        let feature_registry = self.feature_registry
            .ok_or_else(|| ServerError::InternalError("Feature registry not provided".to_string()))?;
        let argument_manager = self.argument_manager
            .ok_or_else(|| ServerError::InternalError("Argument manager not provided".to_string()))?;
        let region_id = self.region_id
            .unwrap_or_else(|| "default".to_string());
        
        Ok(Arc::new(CpiServerContext::new(
    // ... function definition continues
    // ... function body
}
```

### fn with_region_id

#### Definition

```rust
    pub fn with_region_id(mut self, region_id: String) -> Self {
        self.region_id = Some(region_id);
        self
    }
    
    pub fn build(self) -> Result<Arc<CpiServerContext>, ServerError> {
        let event_system = self.event_system
            .ok_or_else(|| ServerError::InternalError("Event system not provided".to_string()))?;
        let feature_registry = self.feature_registry
            .ok_or_else(|| ServerError::InternalError("Feature registry not provided".to_string()))?;
        let argument_manager = self.argument_manager
            .ok_or_else(|| ServerError::InternalError("Argument manager not provided".to_string()))?;
        let region_id = self.region_id
            .unwrap_or_else(|| "default".to_string());
        
        Ok(Arc::new(CpiServerContext::new(
            event_system,
            feature_registry,
            argument_manager,
            region_id,
        )))
    // ... function definition continues
    // ... function body
}
```

### fn build

#### Definition

```rust
    pub fn build(self) -> Result<Arc<CpiServerContext>, ServerError> {
        let event_system = self.event_system
            .ok_or_else(|| ServerError::InternalError("Event system not provided".to_string()))?;
        let feature_registry = self.feature_registry
            .ok_or_else(|| ServerError::InternalError("Feature registry not provided".to_string()))?;
        let argument_manager = self.argument_manager
            .ok_or_else(|| ServerError::InternalError("Argument manager not provided".to_string()))?;
        let region_id = self.region_id
            .unwrap_or_else(|| "default".to_string());
        
        Ok(Arc::new(CpiServerContext::new(
            event_system,
            feature_registry,
            argument_manager,
            region_id,
        )))
    }
}

impl Default for ServerContextBuilder {
    fn default() -> Self {
    // ... function body
}
```

