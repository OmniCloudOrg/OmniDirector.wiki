# executor (src/cpis)

Path: `src/cpis/executor.rs`

## Module Documentation

# Plugin Executor

Handles the execution of plugin actions through the event system.
No case statements - everything is handled through event callbacks.

## Table of Contents

* [struct PluginExecutor](#struct-PluginExecutor)
* [struct PendingRequest](#struct-PendingRequest)
* [struct ExecutionContext](#struct-ExecutionContext)
* [struct ExecutionResult](#struct-ExecutionResult)
* [fn new](#fn-new)
* [async fn initialize](#async-fn-initialize)
* [async fn execute_action](#async-fn-execute_action)
* [async fn execute_batch](#async-fn-execute_batch)
* [async fn get_execution_stats](#async-fn-get_execution_stats)
* [async fn cancel_request](#async-fn-cancel_request)
* [async fn get_pending_requests](#async-fn-get_pending_requests)
* [async fn cancel_all_requests](#async-fn-cancel_all_requests)
* [async fn execute_with_context](#async-fn-execute_with_context)
* [async fn complete_action](#async-fn-complete_action)
* [async fn get_execution_context](#async-fn-get_execution_context)
* [async fn start_cleanup_task](#async-fn-start_cleanup_task)
* [struct ExecutionStats](#struct-ExecutionStats)
* [struct ExecutionRequestBuilder](#struct-ExecutionRequestBuilder)
* [fn new](#fn-new)
* [fn feature](#fn-feature)
* [fn action](#fn-action)
* [fn argument](#fn-argument)
* [fn arguments](#fn-arguments)
* [fn timeout](#fn-timeout)
* [fn plugin_name](#fn-plugin_name)
* [async fn execute](#async-fn-execute)
* [async fn execute_with_context](#async-fn-execute_with_context)

## Public Items

### struct PluginExecutor

#### Definition

```rust
pub struct PluginExecutor {
    event_system: Arc<EventSystem>,
    feature_registry: Arc<FeatureRegistry>,
    argument_manager: Arc<ArgumentManager>,
    pending_requests: Arc<RwLock<HashMap<Uuid, PendingRequest>>>,
}
```

#### Documentation

Executes plugin actions through the event system

### struct PendingRequest

#### Definition

```rust
pub struct PendingRequest {
    pub request_id: Uuid,
    pub feature: String,
    pub action: String,
    pub arguments: HashMap<String, Value>,
    pub start_time: Instant,
    pub timeout: Duration,
    pub response_sender: tokio::sync::oneshot::Sender<Result<Value, PluginError>>,
}
```

#### Documentation

Represents a pending action request

### struct ExecutionContext

#### Definition

```rust
pub struct ExecutionContext {
    pub request_id: Uuid,
    pub plugin_name: String,
    pub feature: String,
    pub action: String,
    pub start_time: Instant,
    pub timeout: Duration,
}
```

#### Documentation

Execution context for actions

### struct ExecutionResult

#### Definition

```rust
pub struct ExecutionResult {
    pub request_id: Uuid,
    pub result: Result<Value, PluginError>,
    pub execution_time: Duration,
    pub plugin_name: String,
}
```

#### Documentation

Execution result with timing information

### fn new

#### Definition

```rust
    pub fn new(
        event_system: Arc<EventSystem>,
        feature_registry: Arc<FeatureRegistry>,
        argument_manager: Arc<ArgumentManager>,
    ) -> Self {
        Self {
            event_system,
            feature_registry,
            argument_manager,
            pending_requests: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    /// Initialize the executor by registering for completion events
    pub async fn initialize(&self) -> Result<(), PluginError> {
        let pending_requests = Arc::clone(&self.pending_requests);
        
        // Register handler for action completion events
        self.event_system.on_event::<FeatureActionCompleteEvent, _>(
            "feature:action:complete",
            move |event| {
    // ... function body
}
```

### async fn initialize

#### Definition

```rust
    pub async fn initialize(&self) -> Result<(), PluginError> {
        let pending_requests = Arc::clone(&self.pending_requests);
        
        // Register handler for action completion events
        self.event_system.on_event::<FeatureActionCompleteEvent, _>(
            "feature:action:complete",
            move |event| {
                let pending_requests = Arc::clone(&pending_requests);
                tokio::spawn(async move {
                    Self::handle_action_complete(pending_requests, event).await
                });
                Ok(())
            }
        ).await
            .map_err(|e| PluginError::EventError(e.to_string()))?;

        Ok(())
    }

    /// Execute a feature action for a specific provider (plugin)
    pub async fn execute_action(
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Initialize the executor by registering for completion events

### async fn execute_action

#### Definition

```rust
    pub async fn execute_action(
        &self,
        provider: &str,
        feature: &str,
        action: &str,
        arguments: HashMap<String, Value>,
        timeout: Option<Duration>,
    ) -> Result<Value, PluginError> {
        let request_id = Uuid::new_v4();
        let start_time = Instant::now();
        let timeout = timeout.unwrap_or(Duration::from_secs(30));

        // Validate that the feature and action exist for the provider
        self.feature_registry.validate_action(feature, action, &arguments).await?;

        // Create execution context
        let (response_sender, response_receiver) = tokio::sync::oneshot::channel();

        let pending_request = PendingRequest {
            request_id,
            feature: feature.to_string(),
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Execute a feature action for a specific provider (plugin)

### async fn execute_batch

#### Definition

```rust
    pub async fn execute_batch(
        &self,
        batch: Vec<(String, String, String, HashMap<String, Value>)>, // provider, feature, action, args
        timeout: Option<Duration>,
    ) -> Vec<Result<Value, PluginError>> {
        let futures = batch.into_iter().map(|(provider, feature, action, args)| {
            let executor = self;
            let timeout = timeout;
            async move {
                executor.execute_action(&provider, &feature, &action, args, timeout).await
            }
        });

        futures::future::join_all(futures).await
    }

    /// Handle action completion events
    async fn handle_action_complete(
        pending_requests: Arc<RwLock<HashMap<Uuid, PendingRequest>>>,
        event: FeatureActionCompleteEvent,
    ) {
    // ... function body
}
```

#### Documentation

Execute multiple actions in parallel, each with explicit provider

### async fn get_execution_stats

#### Definition

```rust
    pub async fn get_execution_stats(&self) -> ExecutionStats {
        let pending = self.pending_requests.read().await;
        let pending_count = pending.len();
        
        let mut total_wait_time = Duration::ZERO;
        let mut oldest_request = None;
        
        for request in pending.values() {
            let wait_time = request.start_time.elapsed();
            total_wait_time += wait_time;
            
            if oldest_request.is_none() || wait_time > oldest_request.unwrap() {
                oldest_request = Some(wait_time);
            }
        }
        
        let average_wait_time = if pending_count > 0 {
            total_wait_time / pending_count as u32
        } else {
            Duration::ZERO
        };
    // ... function body
}
```

#### Documentation

Get statistics about current executions

### async fn cancel_request

#### Definition

```rust
    pub async fn cancel_request(&self, request_id: Uuid) -> Result<(), PluginError> {
        let mut pending = self.pending_requests.write().await;
        
        if let Some(request) = pending.remove(&request_id) {
            let _ = request.response_sender.send(Err(PluginError::ExecutionFailed("Request cancelled".to_string())));
            Ok(())
        } else {
            Err(PluginError::ExecutionFailed("Request not found".to_string()))
        }
    }

    /// Get all pending request IDs
    pub async fn get_pending_requests(&self) -> Vec<Uuid> {
        let pending = self.pending_requests.read().await;
        pending.keys().copied().collect()
    }

    /// Cancel all pending requests
    pub async fn cancel_all_requests(&self) -> Result<usize, PluginError> {
        let mut pending = self.pending_requests.write().await;
        let count = pending.len();
    // ... function body
}
```

#### Documentation

Cancel a pending request

### async fn get_pending_requests

#### Definition

```rust
    pub async fn get_pending_requests(&self) -> Vec<Uuid> {
        let pending = self.pending_requests.read().await;
        pending.keys().copied().collect()
    }

    /// Cancel all pending requests
    pub async fn cancel_all_requests(&self) -> Result<usize, PluginError> {
        let mut pending = self.pending_requests.write().await;
        let count = pending.len();
        
        for (_, request) in pending.drain() {
            let _ = request.response_sender.send(Err(PluginError::ExecutionFailed("System shutdown".to_string())));
        }
        
        Ok(count)
    }

    /// Execute an action with argument resolution
    pub async fn execute_with_context(
        &self,
        context: Arc<dyn ServerContext>,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get all pending request IDs

### async fn cancel_all_requests

#### Definition

```rust
    pub async fn cancel_all_requests(&self) -> Result<usize, PluginError> {
        let mut pending = self.pending_requests.write().await;
        let count = pending.len();
        
        for (_, request) in pending.drain() {
            let _ = request.response_sender.send(Err(PluginError::ExecutionFailed("System shutdown".to_string())));
        }
        
        Ok(count)
    }

    /// Execute an action with argument resolution
    pub async fn execute_with_context(
        &self,
        context: Arc<dyn ServerContext>,
        plugin_name: &str,
        feature: &str,
        action: &str,
        user_arguments: HashMap<String, Value>,
        timeout: Option<Duration>,
    ) -> Result<Value, PluginError> {
    // ... function body
}
```

#### Documentation

Cancel all pending requests

### async fn execute_with_context

#### Definition

```rust
    pub async fn execute_with_context(
        &self,
        context: Arc<dyn ServerContext>,
        plugin_name: &str,
        feature: &str,
        action: &str,
        user_arguments: HashMap<String, Value>,
        timeout: Option<Duration>,
    ) -> Result<Value, PluginError> {
        let request_id = Uuid::new_v4();
        
        // Get action definition to resolve arguments
        let action_args = self.feature_registry.get_action_arguments(feature, action).await?;
        
        // Resolve all arguments using the argument manager
        let resolved_args = self.argument_manager.resolve_action_arguments(
            plugin_name,
            &action_args,
            &user_arguments,
            Some(&request_id.to_string()),
        ).await?;
    // ... function body
}
```

#### Documentation

Execute an action with argument resolution

### async fn complete_action

#### Definition

```rust
    pub async fn complete_action(
        &self,
        request_id: Uuid,
        result: Result<Value, String>,
        execution_time_ms: u64,
    ) -> Result<(), PluginError> {
        let completion_event = FeatureActionCompleteEvent {
            request_id,
            result,
            execution_time_ms,
        };

        self.event_system.emit_event("feature:action:complete", &completion_event).await
            .map_err(|e| PluginError::EventError(e.to_string()))?;

        Ok(())
    }

    /// Get execution context for a request
    pub async fn get_execution_context(&self, request_id: Uuid) -> Option<ExecutionContext> {
        let pending = self.pending_requests.read().await;
    // ... function body
}
```

#### Documentation

Execute an action and emit completion event (for use by plugins)

### async fn get_execution_context

#### Definition

```rust
    pub async fn get_execution_context(&self, request_id: Uuid) -> Option<ExecutionContext> {
        let pending = self.pending_requests.read().await;
        pending.get(&request_id).map(|request| {
            ExecutionContext {
                request_id,
                plugin_name: "".to_string(), // Would need to track this separately
                feature: request.feature.clone(),
                action: request.action.clone(),
                start_time: request.start_time,
                timeout: request.timeout,
            }
        })
    }

    /// Set up cleanup task for expired requests
    pub async fn start_cleanup_task(&self) -> tokio::task::JoinHandle<()> {
        let pending_requests = Arc::clone(&self.pending_requests);
        
        tokio::spawn(async move {
            let mut interval = tokio::time::interval(Duration::from_secs(30));
            
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get execution context for a request

### async fn start_cleanup_task

#### Definition

```rust
    pub async fn start_cleanup_task(&self) -> tokio::task::JoinHandle<()> {
        let pending_requests = Arc::clone(&self.pending_requests);
        
        tokio::spawn(async move {
            let mut interval = tokio::time::interval(Duration::from_secs(30));
            
            loop {
                interval.tick().await;
                
                let mut pending = pending_requests.write().await;
                let now = Instant::now();
                
                // Find expired requests
                let expired_ids: Vec<Uuid> = pending
                    .iter()
                    .filter(|(_, request)| now.duration_since(request.start_time) > request.timeout)
                    .map(|(id, _)| *id)
                    .collect();
                
                // Remove and notify expired requests
                for id in expired_ids {
    // ... function body
}
```

#### Documentation

Set up cleanup task for expired requests

### struct ExecutionStats

#### Definition

```rust
pub struct ExecutionStats {
    pub pending_requests: usize,
    pub average_wait_time: Duration,
    pub oldest_request_age: Duration,
}
```

#### Documentation

Statistics about plugin executions

### struct ExecutionRequestBuilder

#### Definition

```rust
pub struct ExecutionRequestBuilder {
    feature: Option<String>,
    action: Option<String>,
    arguments: HashMap<String, Value>,
    timeout: Option<Duration>,
    plugin_name: Option<String>,
}
```

#### Documentation

Helper for building execution requests

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
            feature: None,
            action: None,
            arguments: HashMap::new(),
            timeout: None,
            plugin_name: None,
        }
    }

    pub fn feature(mut self, feature: impl Into<String>) -> Self {
        self.feature = Some(feature.into());
        self
    }

    pub fn action(mut self, action: impl Into<String>) -> Self {
        self.action = Some(action.into());
        self
    }

    pub fn argument(mut self, name: impl Into<String>, value: Value) -> Self {
    // ... function body
}
```

### fn feature

#### Definition

```rust
    pub fn feature(mut self, feature: impl Into<String>) -> Self {
        self.feature = Some(feature.into());
        self
    }

    pub fn action(mut self, action: impl Into<String>) -> Self {
        self.action = Some(action.into());
        self
    }

    pub fn argument(mut self, name: impl Into<String>, value: Value) -> Self {
        self.arguments.insert(name.into(), value);
        self
    }

    pub fn arguments(mut self, arguments: HashMap<String, Value>) -> Self {
        self.arguments.extend(arguments);
        self
    }

    pub fn timeout(mut self, timeout: Duration) -> Self {
    // ... function body
}
```

### fn action

#### Definition

```rust
    pub fn action(mut self, action: impl Into<String>) -> Self {
        self.action = Some(action.into());
        self
    }

    pub fn argument(mut self, name: impl Into<String>, value: Value) -> Self {
        self.arguments.insert(name.into(), value);
        self
    }

    pub fn arguments(mut self, arguments: HashMap<String, Value>) -> Self {
        self.arguments.extend(arguments);
        self
    }

    pub fn timeout(mut self, timeout: Duration) -> Self {
        self.timeout = Some(timeout);
        self
    }

    pub fn plugin_name(mut self, plugin_name: impl Into<String>) -> Self {
    // ... function body
}
```

### fn argument

#### Definition

```rust
    pub fn argument(mut self, name: impl Into<String>, value: Value) -> Self {
        self.arguments.insert(name.into(), value);
        self
    }

    pub fn arguments(mut self, arguments: HashMap<String, Value>) -> Self {
        self.arguments.extend(arguments);
        self
    }

    pub fn timeout(mut self, timeout: Duration) -> Self {
        self.timeout = Some(timeout);
        self
    }

    pub fn plugin_name(mut self, plugin_name: impl Into<String>) -> Self {
        self.plugin_name = Some(plugin_name.into());
        self
    }

    pub async fn execute(self, executor: &PluginExecutor) -> Result<Value, PluginError> {
    // ... function body
}
```

### fn arguments

#### Definition

```rust
    pub fn arguments(mut self, arguments: HashMap<String, Value>) -> Self {
        self.arguments.extend(arguments);
        self
    }

    pub fn timeout(mut self, timeout: Duration) -> Self {
        self.timeout = Some(timeout);
        self
    }

    pub fn plugin_name(mut self, plugin_name: impl Into<String>) -> Self {
        self.plugin_name = Some(plugin_name.into());
        self
    }

    pub async fn execute(self, executor: &PluginExecutor) -> Result<Value, PluginError> {
        let feature = self.feature.ok_or_else(|| PluginError::InvalidArgument("Feature not specified".to_string()))?;
        let action = self.action.ok_or_else(|| PluginError::InvalidArgument("Action not specified".to_string()))?;

        // Use plugin_name if present, otherwise error
        let provider = self.plugin_name.as_deref().ok_or_else(|| PluginError::InvalidArgument("Plugin name not specified".to_string()))?;
    // ... function body
}
```

### fn timeout

#### Definition

```rust
    pub fn timeout(mut self, timeout: Duration) -> Self {
        self.timeout = Some(timeout);
        self
    }

    pub fn plugin_name(mut self, plugin_name: impl Into<String>) -> Self {
        self.plugin_name = Some(plugin_name.into());
        self
    }

    pub async fn execute(self, executor: &PluginExecutor) -> Result<Value, PluginError> {
        let feature = self.feature.ok_or_else(|| PluginError::InvalidArgument("Feature not specified".to_string()))?;
        let action = self.action.ok_or_else(|| PluginError::InvalidArgument("Action not specified".to_string()))?;

        // Use plugin_name if present, otherwise error
        let provider = self.plugin_name.as_deref().ok_or_else(|| PluginError::InvalidArgument("Plugin name not specified".to_string()))?;
        executor.execute_action(provider, &feature, &action, self.arguments, self.timeout).await
    }

    pub async fn execute_with_context(
        self, 
    // ... function definition continues
    // ... function body
}
```

### fn plugin_name

#### Definition

```rust
    pub fn plugin_name(mut self, plugin_name: impl Into<String>) -> Self {
        self.plugin_name = Some(plugin_name.into());
        self
    }

    pub async fn execute(self, executor: &PluginExecutor) -> Result<Value, PluginError> {
        let feature = self.feature.ok_or_else(|| PluginError::InvalidArgument("Feature not specified".to_string()))?;
        let action = self.action.ok_or_else(|| PluginError::InvalidArgument("Action not specified".to_string()))?;

        // Use plugin_name if present, otherwise error
        let provider = self.plugin_name.as_deref().ok_or_else(|| PluginError::InvalidArgument("Plugin name not specified".to_string()))?;
        executor.execute_action(provider, &feature, &action, self.arguments, self.timeout).await
    }

    pub async fn execute_with_context(
        self, 
        executor: &PluginExecutor, 
        context: Arc<dyn ServerContext>
    ) -> Result<Value, PluginError> {
        let feature = self.feature.ok_or_else(|| PluginError::InvalidArgument("Feature not specified".to_string()))?;
        let action = self.action.ok_or_else(|| PluginError::InvalidArgument("Action not specified".to_string()))?;
    // ... function body
}
```

### async fn execute

#### Definition

```rust
    pub async fn execute(self, executor: &PluginExecutor) -> Result<Value, PluginError> {
        let feature = self.feature.ok_or_else(|| PluginError::InvalidArgument("Feature not specified".to_string()))?;
        let action = self.action.ok_or_else(|| PluginError::InvalidArgument("Action not specified".to_string()))?;

        // Use plugin_name if present, otherwise error
        let provider = self.plugin_name.as_deref().ok_or_else(|| PluginError::InvalidArgument("Plugin name not specified".to_string()))?;
        executor.execute_action(provider, &feature, &action, self.arguments, self.timeout).await
    }

    pub async fn execute_with_context(
        self, 
        executor: &PluginExecutor, 
        context: Arc<dyn ServerContext>
    ) -> Result<Value, PluginError> {
        let feature = self.feature.ok_or_else(|| PluginError::InvalidArgument("Feature not specified".to_string()))?;
        let action = self.action.ok_or_else(|| PluginError::InvalidArgument("Action not specified".to_string()))?;
        let plugin_name = self.plugin_name.ok_or_else(|| PluginError::InvalidArgument("Plugin name not specified".to_string()))?;

        executor.execute_with_context(context, &plugin_name, &feature, &action, self.arguments, self.timeout).await
    }
}
    // ... function definition continues
    // ... function body
}
```

### async fn execute_with_context

#### Definition

```rust
    pub async fn execute_with_context(
        self, 
        executor: &PluginExecutor, 
        context: Arc<dyn ServerContext>
    ) -> Result<Value, PluginError> {
        let feature = self.feature.ok_or_else(|| PluginError::InvalidArgument("Feature not specified".to_string()))?;
        let action = self.action.ok_or_else(|| PluginError::InvalidArgument("Action not specified".to_string()))?;
        let plugin_name = self.plugin_name.ok_or_else(|| PluginError::InvalidArgument("Plugin name not specified".to_string()))?;

        executor.execute_with_context(context, &plugin_name, &feature, &action, self.arguments, self.timeout).await
    }
}

impl Default for ExecutionRequestBuilder {
    fn default() -> Self {
        Self::new()
    }
}

/// Macro for easy execution request building
#[macro_export]
    // ... function definition continues
    // ... function body
}
```

