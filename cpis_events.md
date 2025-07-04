# events (src/cpis)

Path: `src/cpis/events.rs`

## Module Documentation

# Event System

Type-safe event system with O(1) lookup and compile-time guarantees.
All plugin communication happens through events.

## Table of Contents

* [trait Event](#trait-Event)
* [trait EventHandler](#trait-EventHandler)
* [struct TypedEventHandler](#struct-TypedEventHandler)
* [fn new](#fn-new)
* [struct EventSystem](#struct-EventSystem)
* [fn new](#fn-new)
* [async fn on_event](#async-fn-on_event)
* [async fn emit_event](#async-fn-emit_event)
* [async fn get_stats](#async-fn-get_stats)
* [struct EventSystemStats](#struct-EventSystemStats)
* [enum EventError](#enum-EventError)
* [struct PluginConnectedEvent](#struct-PluginConnectedEvent)
* [struct PluginDisconnectedEvent](#struct-PluginDisconnectedEvent)
* [struct FeatureActionEvent](#struct-FeatureActionEvent)
* [struct FeatureActionCompleteEvent](#struct-FeatureActionCompleteEvent)
* [struct ArgumentRegisteredEvent](#struct-ArgumentRegisteredEvent)

## Public Items

### trait Event

#### Definition

```rust
pub trait Event: Send + Sync + Any + Debug {
    fn type_name() -> &'static str where Self: Sized;
    fn serialize(&self) -> Result<Vec<u8>, EventError>;
    fn deserialize(data: &[u8]) -> Result<Self, EventError> where Self: Sized;
    fn as_any(&self) -> &dyn Any;
}
```

#### Documentation

Core event trait that all events must implement

### trait EventHandler

#### Definition

```rust
pub trait EventHandler: Send + Sync + Debug {
    async fn handle(&self, data: &[u8]) -> Result<(), EventError>;
    fn expected_type_id(&self) -> TypeId;
    fn handler_name(&self) -> &str;
}
```

#### Documentation

Generic event handler trait for type erasure

### struct TypedEventHandler

#### Definition

```rust
pub struct TypedEventHandler<T, F>
```

#### Documentation

Typed event handler implementation

### fn new

#### Definition

```rust
    pub fn new(handler_name: String, handler_fn: F) -> Self {
        Self {
            handler_name,
            handler_fn,
            _phantom: std::marker::PhantomData,
        }
    }
}

#[async_trait]
impl<T, F> EventHandler for TypedEventHandler<T, F>
where
    T: Event + 'static,
    F: Fn(T) -> Result<(), EventError> + Send + Sync + 'static,
{
    async fn handle(&self, data: &[u8]) -> Result<(), EventError> {
        let event = T::deserialize(data)?;
        (self.handler_fn)(event)
    }

    fn expected_type_id(&self) -> TypeId {
    // ... function body
}
```

### struct EventSystem

#### Definition

```rust
pub struct EventSystem {
    /// Map of event keys to handlers
    handlers: RwLock<HashMap<String, Vec<Arc<dyn EventHandler>>>>,
    /// Event system statistics
    stats: RwLock<EventSystemStats>,
}
```

#### Documentation

Main event system for managing event handlers and emission

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
            handlers: RwLock::new(HashMap::new()),
            stats: RwLock::new(EventSystemStats::default()),
        }
    }

    /// Register an event handler for a specific event type and key
    pub async fn on_event<T, F>(&self, event_key: &str, handler: F) -> Result<(), EventError>
    where
        T: Event + 'static,
        F: Fn(T) -> Result<(), EventError> + Send + Sync + 'static,
    {
        let handler_name = format!("{}::{}", event_key, T::type_name());
        println!("[EventSystem] on_event: registering handler for key='{}' type='{}' handler_name='{}' instance={:p}", event_key, T::type_name(), handler_name, self);
        let typed_handler = TypedEventHandler::new(handler_name.clone(), handler);

        let mut handlers = self.handlers.write().await;
        handlers.entry(event_key.to_string())
            .or_insert_with(Vec::new)
            .push(Arc::new(typed_handler));
    // ... function body
}
```

### async fn on_event

#### Definition

```rust
    pub async fn on_event<T, F>(&self, event_key: &str, handler: F) -> Result<(), EventError>
    where
        T: Event + 'static,
        F: Fn(T) -> Result<(), EventError> + Send + Sync + 'static,
    {
        let handler_name = format!("{}::{}", event_key, T::type_name());
        println!("[EventSystem] on_event: registering handler for key='{}' type='{}' handler_name='{}' instance={:p}", event_key, T::type_name(), handler_name, self);
        let typed_handler = TypedEventHandler::new(handler_name.clone(), handler);

        let mut handlers = self.handlers.write().await;
        handlers.entry(event_key.to_string())
            .or_insert_with(Vec::new)
            .push(Arc::new(typed_handler));

        // Update stats
        let mut stats = self.stats.write().await;
        stats.total_handlers += 1;

        Ok(())
    }

    // ... function definition continues
    // ... function body
}
```

#### Documentation

Register an event handler for a specific event type and key

### async fn emit_event

#### Definition

```rust
    pub async fn emit_event<T>(&self, event_key: &str, event: &T) -> Result<(), EventError>
    where
        T: Event,
    {
        // Debug: Print event emission
        println!("[EventSystem] emit_event: key='{}' type='{}'", event_key, T::type_name());
        let data = event.serialize()?;
        let handlers = self.handlers.read().await;

        if let Some(event_handlers) = handlers.get(event_key) {
            println!("[EventSystem] Found {} handler(s) for key '{}'", event_handlers.len(), event_key);
            for handler in event_handlers {
                println!("[EventSystem] Invoking handler: {}", handler.handler_name());
                if let Err(e) = handler.handle(&data).await {
                    // Log error but continue processing other handlers
                    eprintln!("Handler {} failed: {}", handler.handler_name(), e);
                }
            }
        } else {
            println!("[EventSystem] No handlers registered for key '{}'", event_key);
        }
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Emit an event to all registered handlers

### async fn get_stats

#### Definition

```rust
    pub async fn get_stats(&self) -> EventSystemStats {
        self.stats.read().await.clone()
    }
}

/// Event system statistics
#[derive(Debug, Default, Clone)]
pub struct EventSystemStats {
    pub total_handlers: usize,
    pub events_emitted: u64,
}

/// Event system errors
#[derive(Error, Debug)]
pub enum EventError {
    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
    #[error("Handler execution error: {0}")]
    HandlerExecution(String),
}

    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get current event system statistics

### struct EventSystemStats

#### Definition

```rust
pub struct EventSystemStats {
    pub total_handlers: usize,
    pub events_emitted: u64,
}
```

#### Documentation

Event system statistics

### enum EventError

#### Definition

```rust
pub enum EventError {
    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
    #[error("Handler execution error: {0}")]
    HandlerExecution(String),
}
```

#### Documentation

Event system errors

### struct PluginConnectedEvent

#### Definition

```rust
pub struct PluginConnectedEvent {
    pub plugin_name: String,
    pub declared_features: Vec<String>,
    pub timestamp: chrono::DateTime<chrono::Utc>,
}
```

#### Documentation

Core system events for plugin lifecycle Event emitted when a plugin connects to the system

### struct PluginDisconnectedEvent

#### Definition

```rust
pub struct PluginDisconnectedEvent {
    pub plugin_name: String,
    pub reason: String,
    pub timestamp: chrono::DateTime<chrono::Utc>,
}
```

#### Documentation

Event emitted when a plugin disconnects from the system

### struct FeatureActionEvent

#### Definition

```rust
pub struct FeatureActionEvent {
    pub feature: String,
    pub action: String,
    pub arguments: HashMap<String, Value>,
    pub request_id: Uuid,
}
```

#### Documentation

Event for feature action execution

### struct FeatureActionCompleteEvent

#### Definition

```rust
pub struct FeatureActionCompleteEvent {
    pub request_id: Uuid,
    pub result: Result<Value, String>,
    pub execution_time_ms: u64,
}
```

#### Documentation

Event for feature action completion

### struct ArgumentRegisteredEvent

#### Definition

```rust
pub struct ArgumentRegisteredEvent {
    pub plugin_name: String,
    pub argument_name: String,
    pub argument_type: String,
    pub is_global: bool,
}
```

#### Documentation

Event for argument registration

