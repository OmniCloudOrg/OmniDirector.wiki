# extensions (src/cpis)

Path: `src/cpis/extensions.rs`

## Table of Contents

* [struct ExtensionManager](#struct-ExtensionManager)
* [fn new](#fn-new)
* [fn load_all_extensions](#fn-load_all_extensions)
* [fn load_extension](#fn-load_extension)
* [fn get_extensions](#fn-get_extensions)
* [fn has_extension](#fn-has_extension)
* [fn extension_to_provider](#fn-extension_to_provider)
* [fn execute_action](#fn-execute_action)
* [fn is_extension_command](#fn-is_extension_command)
* [fn extract_extension_action](#fn-extract_extension_action)

## Public Items

### struct ExtensionManager

#### Definition

```rust
pub struct ExtensionManager {
    // We need to keep the libraries loaded while we use the extensions
    libraries: Mutex<Vec<Library>>,
    extensions: Mutex<HashMap<String, LoadedExtension>>,
}
```

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
            libraries: Mutex::new(Vec::new()),
            extensions: Mutex::new(HashMap::new()),
        }
    }
    
    // Load all extensions from the specified directory
    pub fn load_all_extensions(&self, dir: &Path) -> Result<usize, CpiError> {
        if !dir.exists() || !dir.is_dir() {
            return Err(CpiError::InvalidPath(format!(
                "Extension directory does not exist: {:?}",
                dir
            )));
        }
        
        let entries = std::fs::read_dir(dir).map_err(|e| {
            error!("Failed to read extension directory {:?}: {}", dir, e);
            CpiError::IoError(e)
        })?;
        
    // ... function definition continues
    // ... function body
}
```

### fn load_all_extensions

#### Definition

```rust
    pub fn load_all_extensions(&self, dir: &Path) -> Result<usize, CpiError> {
        if !dir.exists() || !dir.is_dir() {
            return Err(CpiError::InvalidPath(format!(
                "Extension directory does not exist: {:?}",
                dir
            )));
        }
        
        let entries = std::fs::read_dir(dir).map_err(|e| {
            error!("Failed to read extension directory {:?}: {}", dir, e);
            CpiError::IoError(e)
        })?;
        
        let mut count = 0;
        for entry in entries {
            let entry = match entry {
                Ok(entry) => entry,
                Err(e) => {
                    warn!("Failed to read directory entry: {}", e);
                    continue;
                }
    // ... function definition continues
    // ... function body
}
```

### fn load_extension

#### Definition

```rust
    pub fn load_extension(&self, path: &Path) -> Result<(), CpiError> {
        debug!("Loading extension from: {:?}", path);
        
        // Attempt to load the library
        let lib = unsafe {
            Library::new(path).map_err(|e| {
                error!("Failed to load library {:?}: {}", path, e);
                CpiError::InvalidCpiFormat(format!("Failed to load library: {}", e))
            })?
        };
        
        // Get the extension function
        let get_extension: Symbol<GetExtensionFn> = unsafe {
            lib.get(b"get_extension").map_err(|e| {
                error!("Failed to find get_extension function in {:?}: {}", path, e);
                CpiError::InvalidCpiFormat(format!("Failed to find get_extension function: {}", e))
            })?
        };
        
        // Call the function to get the extension
        let extension_ptr = unsafe { get_extension() };
    // ... function body
}
```

### fn get_extensions

#### Definition

```rust
    pub fn get_extensions(&self) -> Vec<String> {
        let extensions = self.extensions.lock().unwrap();
        extensions.keys().cloned().collect()
    }
    
    // Check if an extension is loaded
    pub fn has_extension(&self, name: &str) -> bool {
        let extensions = self.extensions.lock().unwrap();
        extensions.contains_key(name)
    }
    
    // Convert an extension to a Provider
    pub fn extension_to_provider(&self, name: &str) -> Result<Provider, CpiError> {
        let extensions = self.extensions.lock().unwrap();
        let extension = extensions.get(name).ok_or_else(|| {
            error!("Extension not found: {}", name);
            CpiError::ProviderNotFound(name.to_string())
        })?;
        
        // Get all actions from the extension
        let action_names = extension.list_actions();
    // ... function body
}
```

### fn has_extension

#### Definition

```rust
    pub fn has_extension(&self, name: &str) -> bool {
        let extensions = self.extensions.lock().unwrap();
        extensions.contains_key(name)
    }
    
    // Convert an extension to a Provider
    pub fn extension_to_provider(&self, name: &str) -> Result<Provider, CpiError> {
        let extensions = self.extensions.lock().unwrap();
        let extension = extensions.get(name).ok_or_else(|| {
            error!("Extension not found: {}", name);
            CpiError::ProviderNotFound(name.to_string())
        })?;
        
        // Get all actions from the extension
        let action_names = extension.list_actions();
        let mut actions = HashMap::new();
        
        // Convert actions to the Provider's format
        for action_name in action_names {
            if let Some(action_def) = extension.get_action_definition(&action_name) {
                let action = self.convert_action_definition(action_def, action_name.clone())?;
    // ... function body
}
```

### fn extension_to_provider

#### Definition

```rust
    pub fn extension_to_provider(&self, name: &str) -> Result<Provider, CpiError> {
        let extensions = self.extensions.lock().unwrap();
        let extension = extensions.get(name).ok_or_else(|| {
            error!("Extension not found: {}", name);
            CpiError::ProviderNotFound(name.to_string())
        })?;
        
        // Get all actions from the extension
        let action_names = extension.list_actions();
        let mut actions = HashMap::new();
        
        // Convert actions to the Provider's format
        for action_name in action_names {
            if let Some(action_def) = extension.get_action_definition(&action_name) {
                let action = self.convert_action_definition(action_def, action_name.clone())?;
                actions.insert(action_name, action);
            }
        }
        
        // Convert default settings
        let default_settings = extension.default_settings();
    // ... function body
}
```

### fn execute_action

#### Definition

```rust
    pub fn execute_action(&self, extension_name: &str, action: &str, params: HashMap<String, Value>) -> Result<Value, CpiError> {
        let extensions = self.extensions.lock().unwrap();
        let extension = extensions.get(extension_name).ok_or_else(|| {
            error!("Extension not found: {}", extension_name);
            CpiError::ProviderNotFound(extension_name.to_string())
        })?;

        println!("Executing action '{}' on extension '{}'", action, extension_name);
        
        // Execute the action
        extension.execute_action(action, &params).map_err(|e| {
            error!("Extension execution failed: {}", e);
            CpiError::ExecutionFailed(e)
        })
    }
}

// Extension function to determine if a command is for an extension
pub fn is_extension_command(command: &str) -> bool {
    command.starts_with("__extension__:")
}
    // ... function definition continues
    // ... function body
}
```

### fn is_extension_command

#### Definition

```rust
pub fn is_extension_command(command: &str) -> bool {
    command.starts_with("__extension__:")
}

// Extension function to extract the action name from a command
pub fn extract_extension_action(command: &str) -> Option<&str> {
    if command.starts_with("__extension__:") {
        Some(&command[14..]) // 13 is the length of "__extension__:"
    } else {
        None
    }
    // ... function body
}
```

### fn extract_extension_action

#### Definition

```rust
pub fn extract_extension_action(command: &str) -> Option<&str> {
    if command.starts_with("__extension__:") {
        Some(&command[14..]) // 13 is the length of "__extension__:"
    } else {
        None
    }
    // ... function body
}
```

