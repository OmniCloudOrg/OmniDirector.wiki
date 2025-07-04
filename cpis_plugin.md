# plugin (src/cpis)

Path: `src/cpis/plugin.rs`

## Module Documentation

# Plugin System Core

Defines the core plugin trait and lifecycle management.
Plugins implement this trait to register event handlers and declare features.

## Table of Contents

* [trait Plugin](#trait-Plugin)
* [type PluginFactory](#type-PluginFactory)
* [fn new](#fn-new)
* [trait PluginConfig](#trait-PluginConfig)
* [struct BasePlugin](#struct-BasePlugin)
* [fn new](#fn-new)
* [struct PluginMetadata](#struct-PluginMetadata)
* [fn new](#fn-new)
* [fn with_description](#fn-with_description)
* [fn with_author](#fn-with_author)
* [fn with_license](#fn-with_license)
* [fn with_dependencies](#fn-with_dependencies)
* [enum PluginState](#enum-PluginState)
* [struct PluginInstance](#struct-PluginInstance)
* [fn new](#fn-new)
* [fn plugin](#fn-plugin)
* [fn plugin_mut](#fn-plugin_mut)
* [fn metadata](#fn-metadata)
* [fn state](#fn-state)
* [fn set_state](#fn-set_state)
* [fn is_running](#fn-is_running)
* [fn is_failed](#fn-is_failed)
* [fn failure_reason](#fn-failure_reason)

## Public Items

### trait Plugin

#### Definition

```rust
pub trait Plugin: Send + Sync {
    /// Plugin name (must be unique)
    fn name(&self) -> &str;
    
    /// Plugin version
    fn version(&self) -> &str;
    
    /// Features this plugin declares (e.g., ["VM_Manage", "File_Storage"])
    fn declared_features(&self) -> Vec<String>;
    
    /// Pre-initialization phase: register event handlers
    /// This is where plugins register their event handlers using the event system
    async fn pre_init(&mut self, context: Arc<dyn ServerContext>) -> Result<(), PluginError>;
    
    /// Initialization phase: setup and register arguments
    /// This is where plugins register their dynamic arguments and perform setup
    async fn init(&mut self, context: Arc<dyn ServerContext>) -> Result<(), PluginError>;
    
    /// Shutdown phase: cleanup resources
    async fn shutdown(&mut self, context: Arc<dyn ServerContext>) -> Result<(), PluginError>;
}
```

#### Documentation

Core plugin trait that all plugins must implement

### type PluginFactory

#### Definition

```rust
pub type PluginFactory = fn() -> Box<dyn Plugin>;

/// Macro to help create plugins with feature declarations
/// 
/// Usage:
/// ```rust
/// use crate::plugin_impl;
/// 
/// plugin_impl! {
///     MyCloudPlugin,
///     version: "1.0.0",
    // ... definition continues
;
```

#### Documentation

Plugin factory function type for dynamic loading

### fn new

#### Definition

```rust
            pub fn new($($field: $field_type),*) -> Self {
                Self {
                    $($field,)*
                }
            }
        }

        #[async_trait::async_trait]
        impl $crate::Plugin for $struct_name {
            fn name(&self) -> &str {
                stringify!($plugin_name)
            }

            fn version(&self) -> &str {
                $version
            }

            fn declared_features(&self) -> Vec<String> {
                vec![$($feature.to_string()),*]
            }

    // ... function definition continues
    // ... function body
}
```

### trait PluginConfig

#### Definition

```rust
pub trait PluginConfig: Send + Sync {
    /// Load configuration from a file or environment
    fn load_config(&mut self) -> Result<(), PluginError>;
    
    /// Validate configuration
    fn validate_config(&self) -> Result<(), PluginError>;
}
```

#### Documentation

Helper trait for plugin configuration

### struct BasePlugin

#### Definition

```rust
pub struct BasePlugin {
    name: String,
    version: String,
    features: Vec<String>,
}
```

#### Documentation

Base plugin implementation that provides common functionality

### fn new

#### Definition

```rust
    pub fn new(name: String, version: String, features: Vec<String>) -> Self {
        Self {
            name,
            version,
            features,
        }
    }
}

#[async_trait]
impl Plugin for BasePlugin {
    fn name(&self) -> &str {
        &self.name
    }

    fn version(&self) -> &str {
        &self.version
    }

    fn declared_features(&self) -> Vec<String> {
        self.features.clone()
    // ... function definition continues
    // ... function body
}
```

### struct PluginMetadata

#### Definition

```rust
pub struct PluginMetadata {
    pub name: String,
    pub version: String,
    pub features: Vec<String>,
    pub description: Option<String>,
    pub author: Option<String>,
    pub license: Option<String>,
    pub dependencies: Vec<String>,
}
```

#### Documentation

Plugin metadata for registration

### fn new

#### Definition

```rust
    pub fn new(name: String, version: String, features: Vec<String>) -> Self {
        Self {
            name,
            version,
            features,
            description: None,
            author: None,
            license: None,
            dependencies: Vec::new(),
        }
    }

    pub fn with_description(mut self, description: String) -> Self {
        self.description = Some(description);
        self
    }

    pub fn with_author(mut self, author: String) -> Self {
        self.author = Some(author);
        self
    }
    // ... function definition continues
    // ... function body
}
```

### fn with_description

#### Definition

```rust
    pub fn with_description(mut self, description: String) -> Self {
        self.description = Some(description);
        self
    }

    pub fn with_author(mut self, author: String) -> Self {
        self.author = Some(author);
        self
    }

    pub fn with_license(mut self, license: String) -> Self {
        self.license = Some(license);
        self
    }

    pub fn with_dependencies(mut self, dependencies: Vec<String>) -> Self {
        self.dependencies = dependencies;
        self
    }
}

    // ... function definition continues
    // ... function body
}
```

### fn with_author

#### Definition

```rust
    pub fn with_author(mut self, author: String) -> Self {
        self.author = Some(author);
        self
    }

    pub fn with_license(mut self, license: String) -> Self {
        self.license = Some(license);
        self
    }

    pub fn with_dependencies(mut self, dependencies: Vec<String>) -> Self {
        self.dependencies = dependencies;
        self
    }
}

/// Plugin state for lifecycle management
#[derive(Debug, Clone, PartialEq)]
pub enum PluginState {
    Unloaded,
    Loading,
    // ... function definition continues
    // ... function body
}
```

### fn with_license

#### Definition

```rust
    pub fn with_license(mut self, license: String) -> Self {
        self.license = Some(license);
        self
    }

    pub fn with_dependencies(mut self, dependencies: Vec<String>) -> Self {
        self.dependencies = dependencies;
        self
    }
}

/// Plugin state for lifecycle management
#[derive(Debug, Clone, PartialEq)]
pub enum PluginState {
    Unloaded,
    Loading,
    PreInitialized,
    Initialized,
    Running,
    Stopping,
    Stopped,
    // ... function definition continues
    // ... function body
}
```

### fn with_dependencies

#### Definition

```rust
    pub fn with_dependencies(mut self, dependencies: Vec<String>) -> Self {
        self.dependencies = dependencies;
        self
    }
}

/// Plugin state for lifecycle management
#[derive(Debug, Clone, PartialEq)]
pub enum PluginState {
    Unloaded,
    Loading,
    PreInitialized,
    Initialized,
    Running,
    Stopping,
    Stopped,
    Failed(String),
}

/// Plugin instance wrapper for state management
pub struct PluginInstance {
    // ... function body
}
```

### enum PluginState

#### Definition

```rust
pub enum PluginState {
    Unloaded,
    Loading,
    PreInitialized,
    Initialized,
    Running,
    Stopping,
    Stopped,
    Failed(String),
}
```

#### Documentation

Plugin state for lifecycle management

### struct PluginInstance

#### Definition

```rust
pub struct PluginInstance {
    plugin: Box<dyn Plugin>,
    metadata: PluginMetadata,
    state: PluginState,
}
```

#### Documentation

Plugin instance wrapper for state management

### fn new

#### Definition

```rust
    pub fn new(plugin: Box<dyn Plugin>, metadata: PluginMetadata) -> Self {
        Self {
            plugin,
            metadata,
            state: PluginState::Unloaded,
        }
    }
    pub fn plugin(&self) -> &dyn Plugin {
        self.plugin.as_ref()
    }

    pub fn plugin_mut(&mut self) -> &mut dyn Plugin {
        self.plugin.as_mut()
    }

    pub fn metadata(&self) -> &PluginMetadata {
        &self.metadata
    }

    pub fn state(&self) -> &PluginState {
        &self.state
    // ... function definition continues
    // ... function body
}
```

### fn plugin

#### Definition

```rust
    pub fn plugin(&self) -> &dyn Plugin {
        self.plugin.as_ref()
    }

    pub fn plugin_mut(&mut self) -> &mut dyn Plugin {
        self.plugin.as_mut()
    }

    pub fn metadata(&self) -> &PluginMetadata {
        &self.metadata
    }

    pub fn state(&self) -> &PluginState {
        &self.state
    }

    pub fn set_state(&mut self, state: PluginState) {
        self.state = state;
    }

    /// Check if plugin is in a running state
    // ... function definition continues
    // ... function body
}
```

### fn plugin_mut

#### Definition

```rust
    pub fn plugin_mut(&mut self) -> &mut dyn Plugin {
        self.plugin.as_mut()
    }

    pub fn metadata(&self) -> &PluginMetadata {
        &self.metadata
    }

    pub fn state(&self) -> &PluginState {
        &self.state
    }

    pub fn set_state(&mut self, state: PluginState) {
        self.state = state;
    }

    /// Check if plugin is in a running state
    pub fn is_running(&self) -> bool {
        matches!(self.state, PluginState::Running)
    }

    // ... function definition continues
    // ... function body
}
```

### fn metadata

#### Definition

```rust
    pub fn metadata(&self) -> &PluginMetadata {
        &self.metadata
    }

    pub fn state(&self) -> &PluginState {
        &self.state
    }

    pub fn set_state(&mut self, state: PluginState) {
        self.state = state;
    }

    /// Check if plugin is in a running state
    pub fn is_running(&self) -> bool {
        matches!(self.state, PluginState::Running)
    }

    /// Check if plugin is in a failed state
    pub fn is_failed(&self) -> bool {
        matches!(self.state, PluginState::Failed(_))
    }
    // ... function definition continues
    // ... function body
}
```

### fn state

#### Definition

```rust
    pub fn state(&self) -> &PluginState {
        &self.state
    }

    pub fn set_state(&mut self, state: PluginState) {
        self.state = state;
    }

    /// Check if plugin is in a running state
    pub fn is_running(&self) -> bool {
        matches!(self.state, PluginState::Running)
    }

    /// Check if plugin is in a failed state
    pub fn is_failed(&self) -> bool {
        matches!(self.state, PluginState::Failed(_))
    }

    /// Get failure reason if plugin is failed
    pub fn failure_reason(&self) -> Option<&str> {
        match &self.state {
    // ... function body
}
```

### fn set_state

#### Definition

```rust
    pub fn set_state(&mut self, state: PluginState) {
        self.state = state;
    }

    /// Check if plugin is in a running state
    pub fn is_running(&self) -> bool {
        matches!(self.state, PluginState::Running)
    }

    /// Check if plugin is in a failed state
    pub fn is_failed(&self) -> bool {
        matches!(self.state, PluginState::Failed(_))
    }

    /// Get failure reason if plugin is failed
    pub fn failure_reason(&self) -> Option<&str> {
        match &self.state {
            PluginState::Failed(reason) => Some(reason),
            _ => None,
        }
    }
    // ... function definition continues
    // ... function body
}
```

### fn is_running

#### Definition

```rust
    pub fn is_running(&self) -> bool {
        matches!(self.state, PluginState::Running)
    }

    /// Check if plugin is in a failed state
    pub fn is_failed(&self) -> bool {
        matches!(self.state, PluginState::Failed(_))
    }

    /// Get failure reason if plugin is failed
    pub fn failure_reason(&self) -> Option<&str> {
        match &self.state {
            PluginState::Failed(reason) => Some(reason),
            _ => None,
        }
    }
    // ... function body
}
```

#### Documentation

Check if plugin is in a running state

### fn is_failed

#### Definition

```rust
    pub fn is_failed(&self) -> bool {
        matches!(self.state, PluginState::Failed(_))
    }

    /// Get failure reason if plugin is failed
    pub fn failure_reason(&self) -> Option<&str> {
        match &self.state {
            PluginState::Failed(reason) => Some(reason),
            _ => None,
        }
    }
    // ... function body
}
```

#### Documentation

Check if plugin is in a failed state

### fn failure_reason

#### Definition

```rust
    pub fn failure_reason(&self) -> Option<&str> {
        match &self.state {
            PluginState::Failed(reason) => Some(reason),
            _ => None,
        }
    }
    // ... function body
}
```

#### Documentation

Get failure reason if plugin is failed

