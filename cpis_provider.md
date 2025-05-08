# provider (src/cpis)

Path: `src/cpis/provider.rs`

## Table of Contents

* [struct Provider](#struct-Provider)
* [struct ActionDef](#struct-ActionDef)
* [enum ActionTarget](#enum-ActionTarget)
* [struct Command](#struct-Command)
* [enum EndPointMethod](#enum-EndPointMethod)
* [fn to_reqwest_method](#fn-to_reqwest_method)
* [fn to_string](#fn-to_string)
* [enum ParseRules](#enum-ParseRules)
* [struct Pattern](#struct-Pattern)
* [struct ArrayPattern](#struct-ArrayPattern)
* [fn get_action](#fn-get_action)
* [fn list_actions](#fn-list_actions)
* [fn has_action](#fn-has_action)
* [fn from_json](#fn-from_json)
* [fn load_provider](#fn-load_provider)
* [fn load_providers_from_dir](#fn-load_providers_from_dir)

## Public Items

### struct Provider

#### Definition

```rust
pub struct Provider {
    pub name: String,
    #[serde(rename = "type")]
    pub provider_type: String,
    pub actions: HashMap<String, ActionDef>,
    pub default_settings: Option<HashMap<String, Value>>,
}
```

### struct ActionDef

#### Definition

```rust
pub struct ActionDef {
    pub target: ActionTarget,
    pub params: Option<Vec<String>>,
    pub pre_exec: Option<Vec<ActionDef>>,
    pub post_exec: Option<Vec<ActionDef>>,
    pub parse_rules: ParseRules,
}
```

### enum ActionTarget

#### Definition

```rust
pub enum ActionTarget {
    #[display("Endpoint(url={url}, method={method:?}, headers={headers:?})")]
    Endpoint {
        url: String,
        method: EndPointMethod,
        headers: Option<HashMap<String, String>>,
        body: Option<String>,
    },
    Command(Command),
}
```

### struct Command

#### Definition

```rust
pub struct Command {
    pub command: String,
    pub in_vm: Option<bool>,
}
```

### enum EndPointMethod

#### Definition

```rust
pub enum EndPointMethod {
    Get,
    Post,
    Put,
    Patch,
    Delete,
    Option,
    Custom(String),
}
```

### fn to_reqwest_method

#### Definition

```rust
    pub fn to_reqwest_method(&self) -> Result<reqwest::Method, CpiError> {
        match self {
    // ... function body
}
```

### fn to_string

#### Definition

```rust
    pub fn to_string(&self) -> String {
        match self {
    // ... function body
}
```

### enum ParseRules

#### Definition

```rust
pub enum ParseRules {
    #[serde(rename = "object")]
    Object { patterns: HashMap<String, Pattern> },
    #[serde(rename = "array")]
    Array {
        separator: String,
        patterns: HashMap<String, Pattern>,
    },
    #[serde(rename = "properties")]
    Properties {
        patterns: HashMap<String, Pattern>,
        array_patterns: Option<HashMap<String, ArrayPattern>>,
        array_key: Option<String>,
        related_patterns: Option<HashMap<String, Pattern>>,
    },
}
```

### struct Pattern

#### Definition

```rust
pub struct Pattern {
    pub regex: String,
    pub group: Option<usize>,
    pub transform: Option<String>,
    pub optional: Option<bool>,
    pub match_value: Option<String>,
}
```

### struct ArrayPattern

#### Definition

```rust
pub struct ArrayPattern {
    pub prefix: String,
    pub index: String,
    pub object: HashMap<String, Pattern>,
}
```

### fn get_action

#### Definition

```rust
    pub fn get_action(&self, action_name: &str) -> Result<&ActionDef, CpiError> {
        trace!(
            "Looking up action '{}' in provider '{}'",
            action_name,
            self.name
        );
```

#### Documentation

Get an action definition by name

### fn list_actions

#### Definition

```rust
    pub fn list_actions(&self) -> Vec<String> {
        self.actions.keys().cloned().collect()
    }

    /// Check if a provider has a specific action
    pub fn has_action(&self, action_name: &str) -> bool {
    // ... function body
}
```

#### Documentation

Get a list of all available actions

### fn has_action

#### Definition

```rust
    pub fn has_action(&self, action_name: &str) -> bool {
        self.actions.contains_key(action_name)
    }

    /// Create a new provider from a JSON value
    pub fn from_json(json: serde_json::Value) -> Result<Self, CpiError> {
    // ... function body
}
```

#### Documentation

Check if a provider has a specific action

### fn from_json

#### Definition

```rust
    pub fn from_json(json: serde_json::Value) -> Result<Self, CpiError> {
        // Then deserialize
        let provider: Provider =
            serde_json::from_value(json).map_err(|e| CpiError::SerdeError(Box::new(e)))?;
```

#### Documentation

Create a new provider from a JSON value

### fn load_provider

#### Definition

```rust
pub fn load_provider(path: PathBuf) -> Result<Provider, CpiError> {
    let start = Instant::now();
```

#### Documentation

Load a provider from a file path

### fn load_providers_from_dir

#### Definition

```rust
pub fn load_providers_from_dir(dir: &PathBuf) -> Result<Vec<Provider>, CpiError> {
    let start = Instant::now();
```

#### Documentation

Load all providers from a directory

