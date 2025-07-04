# features (src/cpis)

Path: `src/cpis/features.rs`

## Module Documentation

# Features System

Manages feature definitions, schemas, and capabilities that plugins can declare.
Features are loaded from JSON files and define what actions are available.

## Table of Contents

* [struct FeatureDef](#struct-FeatureDef)
* [struct ActionDef](#struct-ActionDef)
* [struct ArgumentDef](#struct-ArgumentDef)
* [enum ArgumentType](#enum-ArgumentType)
* [struct ArgumentConstraints](#struct-ArgumentConstraints)
* [enum ReturnType](#enum-ReturnType)
* [struct FeatureRegistry](#struct-FeatureRegistry)
* [fn new](#fn-new)
* [async fn load_schemas](#async-fn-load_schemas)
* [async fn is_feature_supported](#async-fn-is_feature_supported)
* [async fn list_features](#async-fn-list_features)
* [async fn get_feature](#async-fn-get_feature)
* [async fn get_feature_actions](#async-fn-get_feature_actions)
* [async fn get_action_arguments](#async-fn-get_action_arguments)
* [async fn validate_action](#async-fn-validate_action)

## Public Items

### struct FeatureDef

#### Definition

```rust
pub struct FeatureDef {
    /// Feature name (e.g., "VM_Manage", "File_Storage")
    pub name: String,
    /// Human-readable description
    pub description: String,
    /// Version of the feature schema
    pub version: String,
    /// Available actions for this feature
    pub actions: HashMap<String, ActionDef>,
    /// Global settings for this feature
    pub global_settings: Option<HashMap<String, ArgumentDef>>,
}
```

#### Documentation

Feature definition loaded from JSON schema

### struct ActionDef

#### Definition

```rust
pub struct ActionDef {
    /// Action name (e.g., "create_vm", "delete_file")
    pub name: String,
    /// Human-readable description
    pub description: String,
    /// Required arguments for this action
    pub arguments: Vec<ArgumentDef>,
    /// Expected return type
    pub return_type: ReturnType,
    /// Whether this action modifies state
    pub is_mutating: bool,
    /// Estimated execution time in milliseconds
    pub estimated_duration_ms: Option<u64>,
}
```

#### Documentation

Action definition within a feature

### struct ArgumentDef

#### Definition

```rust
pub struct ArgumentDef {
    /// Argument name
    pub name: String,
    /// Argument description
    pub description: String,
    /// Argument type
    pub arg_type: ArgumentType,
    /// Whether this argument is required
    pub required: bool,
    /// Default value if not required
    pub default_value: Option<Value>,
    /// Validation constraints
    pub constraints: Option<ArgumentConstraints>,
}
```

#### Documentation

Argument definition for actions

### enum ArgumentType

#### Definition

```rust
pub enum ArgumentType {
    String { max_length: Option<usize> },
    Number { min: Option<f64>, max: Option<f64> },
    Boolean,
    Array { item_type: Box<ArgumentType> },
    Object { properties: HashMap<String, ArgumentType> },
    Enum { values: Vec<String> },
}
```

#### Documentation

Types of arguments that can be used

### struct ArgumentConstraints

#### Definition

```rust
pub struct ArgumentConstraints {
    /// Regex pattern for string validation
    pub pattern: Option<String>,
    /// Minimum value for numbers
    pub min: Option<f64>,
    /// Maximum value for numbers
    pub max: Option<f64>,
    /// Allowed values for enums
    pub allowed_values: Option<Vec<Value>>,
}
```

#### Documentation

Validation constraints for arguments

### enum ReturnType

#### Definition

```rust
pub enum ReturnType {
    Void,
    String,
    Number,
    Boolean,
    Object { schema: HashMap<String, ArgumentType> },
    Array { item_type: Box<ReturnType> },
}
```

#### Documentation

Expected return type for actions

### struct FeatureRegistry

#### Definition

```rust
pub struct FeatureRegistry {
    /// Map of feature name to feature definition
    features: RwLock<HashMap<String, FeatureDef>>,
}
```

#### Documentation

Registry for managing feature definitions

### fn new

#### Definition

```rust
    pub fn new() -> Self {
        Self {
            features: RwLock::new(HashMap::new()),
        }
    }

    /// Load feature schemas from a directory
    pub async fn load_schemas<P: AsRef<Path>>(&self, schemas_dir: P) -> Result<usize, PluginError> {
        let schemas_dir = schemas_dir.as_ref();
        
        if !schemas_dir.exists() {
            tokio::fs::create_dir_all(schemas_dir).await?;
            self.create_default_schemas(schemas_dir).await?;
        }

        let mut loaded_count = 0;
        let mut read_dir = tokio::fs::read_dir(schemas_dir).await?;

        while let Some(entry) = read_dir.next_entry().await? {
            let path = entry.path();
            
    // ... function definition continues
    // ... function body
}
```

### async fn load_schemas

#### Definition

```rust
    pub async fn load_schemas<P: AsRef<Path>>(&self, schemas_dir: P) -> Result<usize, PluginError> {
        let schemas_dir = schemas_dir.as_ref();
        
        if !schemas_dir.exists() {
            tokio::fs::create_dir_all(schemas_dir).await?;
            self.create_default_schemas(schemas_dir).await?;
        }

        let mut loaded_count = 0;
        let mut read_dir = tokio::fs::read_dir(schemas_dir).await?;

        while let Some(entry) = read_dir.next_entry().await? {
            let path = entry.path();
            
            if path.extension().and_then(|s| s.to_str()) == Some("json") {
                match self.load_feature_schema(&path).await {
                    Ok(_) => loaded_count += 1,
                    Err(e) => eprintln!("Failed to load feature schema from {:?}: {}", path, e),
                }
            }
        }
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Load feature schemas from a directory

### async fn is_feature_supported

#### Definition

```rust
    pub async fn is_feature_supported(&self, feature_name: &str) -> bool {
        let features = self.features.read().await;
        features.contains_key(feature_name)
    }

    /// Get list of all available features
    pub async fn list_features(&self) -> Vec<String> {
        let features = self.features.read().await;
        features.keys().cloned().collect()
    }

    /// Get feature definition
    pub async fn get_feature(&self, feature_name: &str) -> Option<FeatureDef> {
        let features = self.features.read().await;
        features.get(feature_name).cloned()
    }

    /// Get available actions for a feature
    pub async fn get_feature_actions(&self, feature_name: &str) -> Result<Vec<String>, PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Check if a feature is supported

### async fn list_features

#### Definition

```rust
    pub async fn list_features(&self) -> Vec<String> {
        let features = self.features.read().await;
        features.keys().cloned().collect()
    }

    /// Get feature definition
    pub async fn get_feature(&self, feature_name: &str) -> Option<FeatureDef> {
        let features = self.features.read().await;
        features.get(feature_name).cloned()
    }

    /// Get available actions for a feature
    pub async fn get_feature_actions(&self, feature_name: &str) -> Result<Vec<String>, PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        Ok(feature.actions.keys().cloned().collect())
    }

    /// Get arguments for a specific action
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get list of all available features

### async fn get_feature

#### Definition

```rust
    pub async fn get_feature(&self, feature_name: &str) -> Option<FeatureDef> {
        let features = self.features.read().await;
        features.get(feature_name).cloned()
    }

    /// Get available actions for a feature
    pub async fn get_feature_actions(&self, feature_name: &str) -> Result<Vec<String>, PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        Ok(feature.actions.keys().cloned().collect())
    }

    /// Get arguments for a specific action
    pub async fn get_action_arguments(&self, feature_name: &str, action_name: &str) -> Result<Vec<ArgumentDef>, PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        let action = feature.actions.get(action_name)
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get feature definition

### async fn get_feature_actions

#### Definition

```rust
    pub async fn get_feature_actions(&self, feature_name: &str) -> Result<Vec<String>, PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        Ok(feature.actions.keys().cloned().collect())
    }

    /// Get arguments for a specific action
    pub async fn get_action_arguments(&self, feature_name: &str, action_name: &str) -> Result<Vec<ArgumentDef>, PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        let action = feature.actions.get(action_name)
            .ok_or_else(|| PluginError::InvalidArgument(format!("Action {} not found in feature {}", action_name, feature_name)))?;
        
        Ok(action.arguments.clone())
    }

    /// Validate that an action exists and arguments are valid
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get available actions for a feature

### async fn get_action_arguments

#### Definition

```rust
    pub async fn get_action_arguments(&self, feature_name: &str, action_name: &str) -> Result<Vec<ArgumentDef>, PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        let action = feature.actions.get(action_name)
            .ok_or_else(|| PluginError::InvalidArgument(format!("Action {} not found in feature {}", action_name, feature_name)))?;
        
        Ok(action.arguments.clone())
    }

    /// Validate that an action exists and arguments are valid
    pub async fn validate_action(&self, feature_name: &str, action_name: &str, args: &HashMap<String, Value>) -> Result<(), PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        let action = feature.actions.get(action_name)
            .ok_or_else(|| PluginError::InvalidArgument(format!("Action {} not found in feature {}", action_name, feature_name)))?;
        
        // Validate required arguments are present
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Get arguments for a specific action

### async fn validate_action

#### Definition

```rust
    pub async fn validate_action(&self, feature_name: &str, action_name: &str, args: &HashMap<String, Value>) -> Result<(), PluginError> {
        let features = self.features.read().await;
        let feature = features.get(feature_name)
            .ok_or_else(|| PluginError::UnsupportedFeature(feature_name.to_string()))?;
        
        let action = feature.actions.get(action_name)
            .ok_or_else(|| PluginError::InvalidArgument(format!("Action {} not found in feature {}", action_name, feature_name)))?;
        
        // Validate required arguments are present
        for arg_def in &action.arguments {
            if arg_def.required && !args.contains_key(&arg_def.name) {
                return Err(PluginError::InvalidArgument(format!("Missing required argument: {}", arg_def.name)));
            }
            
            // Validate argument types if present
            if let Some(value) = args.get(&arg_def.name) {
                self.validate_argument_type(value, &arg_def.arg_type, &arg_def.name)?;
            }
        }
        
        Ok(())
    // ... function definition continues
    // ... function body
}
```

#### Documentation

Validate that an action exists and arguments are valid

