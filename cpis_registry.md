# registry (src/cpis)

Path: `src/cpis/registry.rs`

## Module Documentation

# Plugin Registry

Manages plugin loading, registration, and lifecycle.
Handles dynamic loading of plugins from shared libraries.

## Table of Contents

* [struct PluginRegistry](#struct-PluginRegistry)
* [fn new](#fn-new)
* [async fn load_plugins](#async-fn-load_plugins)
* [async fn register_plugin](#async-fn-register_plugin)
* [async fn get_plugin](#async-fn-get_plugin)
* [async fn get_plugin_metadata](#async-fn-get_plugin_metadata)
* [async fn list_plugins](#async-fn-list_plugins)
* [async fn get_plugin_state](#async-fn-get_plugin_state)
* [async fn set_plugin_state](#async-fn-set_plugin_state)
* [async fn initialize_plugin](#async-fn-initialize_plugin)
* [async fn shutdown_plugin](#async-fn-shutdown_plugin)
* [async fn unload_plugin](#async-fn-unload_plugin)
* [async fn get_plugins_by_feature](#async-fn-get_plugins_by_feature)
* [async fn get_plugin_stats](#async-fn-get_plugin_stats)
* [async fn shutdown_all](#async-fn-shutdown_all)
* [struct PluginRegistryStats](#struct-PluginRegistryStats)

## Public Items

### struct PluginRegistry

#### Definition

```rust
pub struct PluginRegistry {
    /// Map of plugin name to plugin instance
plugins: RwLock<HashMap<String, Arc<tokio::sync::RwLock<PluginInstance>>>>,
    /// Loaded libraries to keep them in memory
    libraries: RwLock<Vec<Library>>,
}
```

#### Documentation

Registry for managing loaded plugins

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
            plugins: RwLock::new(HashMap::new()),
            libraries: RwLock::new(Vec::new()),
        }
    }

    /// Load plugins from a directory
    pub async fn load_plugins<P: AsRef<Path>>(
        &self,
        plugins_dir: P,
        event_system: Arc<EventSystem>,
        context: Arc<dyn super::ServerContext>,
    ) -> Result<usize, PluginError> {
        let plugins_dir = plugins_dir.as_ref();

        if !plugins_dir.exists() {
            tokio::fs::create_dir_all(plugins_dir).await?;
            return Ok(0);
        }

    // ... function definition continues
    // ... function body
}
```

### async fn load_plugins

#### Definition

```rust
    pub async fn load_plugins<P: AsRef<Path>>(
        &self,
        plugins_dir: P,
        event_system: Arc<EventSystem>,
        context: Arc<dyn super::ServerContext>,
    ) -> Result<usize, PluginError> {
        let plugins_dir = plugins_dir.as_ref();

        if !plugins_dir.exists() {
            tokio::fs::create_dir_all(plugins_dir).await?;
            return Ok(0);
        }

        let mut loaded_count = 0;
        let mut read_dir = tokio::fs::read_dir(plugins_dir).await?;

        while let Some(entry) = read_dir.next_entry().await? {
            let path = entry.path();

            // Check for plugin libraries
            #[cfg(target_os = "windows")]
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Load plugins from a directory

### async fn register_plugin

#### Definition

```rust
    pub async fn register_plugin(&self, plugin: Box<dyn Plugin>) -> Result<(), PluginError> {
        let plugin_name = plugin.name().to_string();
        let plugin_version = plugin.version().to_string();
        let plugin_features = plugin.declared_features();

        // Create metadata
        let metadata = PluginMetadata::new(plugin_name.clone(), plugin_version, plugin_features);

        // Create plugin instance
        let plugin_instance = PluginInstance::new(plugin, metadata);

        // Store the plugin
        let mut plugins = self.plugins.write().await;
        if plugins.contains_key(&plugin_name) {
            return Err(PluginError::InitializationFailed(format!(
                "Plugin with name '{}' already registered",
                plugin_name
            )));
        }
        plugins.insert(plugin_name.clone(), Arc::new(tokio::sync::RwLock::new(plugin_instance)));

    // ... function definition continues
    // ... function body
}
```

#### Documentation

Register a plugin directly (for in-process plugins)

### async fn get_plugin

#### Definition

```rust
    pub async fn get_plugin(&self, name: &str) -> Option<Arc<tokio::sync::RwLock<PluginInstance>>> {
        let plugins = self.plugins.read().await;
        plugins.get(name).cloned()
    }

    /// Get plugin metadata by name
    pub async fn get_plugin_metadata(&self, name: &str) -> Option<PluginMetadata> {
        let plugins = self.plugins.read().await;
        if let Some(instance) = plugins.get(name) {
            let instance = instance.read().await;
            Some(instance.metadata().clone())
        } else {
            None
        }
    }

    /// List all loaded plugin names
    pub async fn list_plugins(&self) -> Vec<String> {
        let plugins = self.plugins.read().await;
        plugins.keys().cloned().collect()
    }
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get a plugin by name

### async fn get_plugin_metadata

#### Definition

```rust
    pub async fn get_plugin_metadata(&self, name: &str) -> Option<PluginMetadata> {
        let plugins = self.plugins.read().await;
        if let Some(instance) = plugins.get(name) {
            let instance = instance.read().await;
            Some(instance.metadata().clone())
        } else {
            None
        }
    }

    /// List all loaded plugin names
    pub async fn list_plugins(&self) -> Vec<String> {
        let plugins = self.plugins.read().await;
        plugins.keys().cloned().collect()
    }

    /// Get plugin state
    pub async fn get_plugin_state(&self, name: &str) -> Option<PluginState> {
        let plugins = self.plugins.read().await;
        if let Some(instance) = plugins.get(name) {
            let instance = instance.read().await;
    // ... function body
}
```

#### Documentation

Get plugin metadata by name

### async fn list_plugins

#### Definition

```rust
    pub async fn list_plugins(&self) -> Vec<String> {
        let plugins = self.plugins.read().await;
        plugins.keys().cloned().collect()
    }

    /// Get plugin state
    pub async fn get_plugin_state(&self, name: &str) -> Option<PluginState> {
        let plugins = self.plugins.read().await;
        if let Some(instance) = plugins.get(name) {
            let instance = instance.read().await;
            Some(instance.state().clone())
        } else {
            None
        }
    }

    /// Set plugin state
    pub async fn set_plugin_state(
        &self,
        name: &str,
        state: PluginState,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

List all loaded plugin names

### async fn get_plugin_state

#### Definition

```rust
    pub async fn get_plugin_state(&self, name: &str) -> Option<PluginState> {
        let plugins = self.plugins.read().await;
        if let Some(instance) = plugins.get(name) {
            let instance = instance.read().await;
            Some(instance.state().clone())
        } else {
            None
        }
    }

    /// Set plugin state
    pub async fn set_plugin_state(
        &self,
        name: &str,
        state: PluginState,
    ) -> Result<(), PluginError> {
        let plugins = self.plugins.read().await;
        let instance = plugins
            .get(name)
            .ok_or_else(|| PluginError::PluginNotFound(name.to_string()))?;
        let mut instance_mut = instance.write().await;
    // ... function body
}
```

#### Documentation

Get plugin state

### async fn set_plugin_state

#### Definition

```rust
    pub async fn set_plugin_state(
        &self,
        name: &str,
        state: PluginState,
    ) -> Result<(), PluginError> {
        let plugins = self.plugins.read().await;
        let instance = plugins
            .get(name)
            .ok_or_else(|| PluginError::PluginNotFound(name.to_string()))?;
        let mut instance_mut = instance.write().await;
        instance_mut.set_state(state);
        Ok(())
    }

    /// Initialize a plugin
    pub async fn initialize_plugin(
        &self,
        name: &str,
        context: Arc<dyn super::ServerContext>,
    ) -> Result<(), PluginError> {
        // Pre-init and Init phase
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Set plugin state

### async fn initialize_plugin

#### Definition

```rust
    pub async fn initialize_plugin(
        &self,
        name: &str,
        context: Arc<dyn super::ServerContext>,
    ) -> Result<(), PluginError> {
        // Pre-init and Init phase
        let plugins = self.plugins.read().await;
        let instance = plugins
            .get(name)
            .ok_or_else(|| PluginError::PluginNotFound(name.to_string()))?;
        let mut instance_mut = instance.write().await;
        instance_mut.set_state(PluginState::PreInitialized);
        instance_mut.plugin_mut().pre_init(Arc::clone(&context)).await?;
        instance_mut.set_state(PluginState::Initialized);
        instance_mut.plugin_mut().init(Arc::clone(&context)).await?;
        instance_mut.set_state(PluginState::Running);
        Ok(())
    }

    /// Shutdown a plugin
    pub async fn shutdown_plugin(
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Initialize a plugin

### async fn shutdown_plugin

#### Definition

```rust
    pub async fn shutdown_plugin(
        &self,
        name: &str,
        context: Arc<dyn super::ServerContext>,
    ) -> Result<(), PluginError> {
        let plugins = self.plugins.read().await;
        let instance = plugins
            .get(name)
            .ok_or_else(|| PluginError::PluginNotFound(name.to_string()))?;

        let mut instance_mut = instance.write().await;
        instance_mut.set_state(PluginState::Stopping);

        match instance_mut.plugin_mut().shutdown(context).await {
            Ok(_) => {
                instance_mut.set_state(PluginState::Stopped);
                Ok(())
            }
            Err(e) => {
                instance_mut.set_state(PluginState::Failed(e.to_string()));
                Err(e)
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Shutdown a plugin

### async fn unload_plugin

#### Definition

```rust
    pub async fn unload_plugin(&self, name: &str) -> Result<(), PluginError> {
        let mut plugins = self.plugins.write().await;

        if let Some(instance) = plugins.remove(name) {
            let instance = instance.read().await;
            // Ensure plugin is stopped
            if instance.is_running() {
                return Err(PluginError::ExecutionFailed(format!(
                    "Cannot unload running plugin: {}",
                    name
                )));
            }

            println!("Unloaded plugin: {}", name);
            Ok(())
        } else {
            Err(PluginError::PluginNotFound(name.to_string()))
        }
    }

    /// Get plugins that support a specific feature
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Remove a plugin from the registry

### async fn get_plugins_by_feature

#### Definition

```rust
    pub async fn get_plugins_by_feature(&self, feature: &str) -> Vec<String> {
        let plugins = self.plugins.read().await;
        let mut result = Vec::new();
        for (name, instance) in plugins.iter() {
            let instance = instance.read().await;
            if instance.metadata().features.contains(&feature.to_string()) {
                result.push(name.clone());
            }
        }
        result
    }

    /// Get all plugin statistics
    pub async fn get_plugin_stats(&self) -> PluginRegistryStats {
        let plugins = self.plugins.read().await;
        let total_plugins = plugins.len();

        let mut running_plugins = 0;
        let mut failed_plugins = 0;
        let mut stopped_plugins = 0;

    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get plugins that support a specific feature

### async fn get_plugin_stats

#### Definition

```rust
    pub async fn get_plugin_stats(&self) -> PluginRegistryStats {
        let plugins = self.plugins.read().await;
        let total_plugins = plugins.len();

        let mut running_plugins = 0;
        let mut failed_plugins = 0;
        let mut stopped_plugins = 0;

        for instance in plugins.values() {
            let instance = instance.read().await;
            match instance.state() {
                PluginState::Running => running_plugins += 1,
                PluginState::Failed(_) => failed_plugins += 1,
                PluginState::Stopped => stopped_plugins += 1,
                _ => {}
            }
        }

        PluginRegistryStats {
            total_plugins,
            running_plugins,
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get all plugin statistics

### async fn shutdown_all

#### Definition

```rust
    pub async fn shutdown_all(
        &self,
        context: Arc<dyn super::ServerContext>,
    ) -> Result<(), PluginError> {
        let plugin_names = self.list_plugins().await;

        for plugin_name in plugin_names {
            if let Err(e) = self
                .shutdown_plugin(&plugin_name, Arc::clone(&context))
                .await
            {
                eprintln!("Failed to shutdown plugin {}: {}", plugin_name, e);
            }
        }

        Ok(())
    }
}

/// Plugin registry statistics
#[derive(Debug, Clone)]
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Shutdown all plugins gracefully

### struct PluginRegistryStats

#### Definition

```rust
pub struct PluginRegistryStats {
    pub total_plugins: usize,
    pub running_plugins: usize,
    pub failed_plugins: usize,
    pub stopped_plugins: usize,
}
```

#### Documentation

Plugin registry statistics

