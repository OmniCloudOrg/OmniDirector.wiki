# docker (src/backends)

Path: `src/backends/docker.rs`

## Table of Contents

* [fn new](#fn-new)
* [fn add_command](#fn-add_command)
* [fn generate](#fn-generate)
* [fn new](#fn-new)
* [fn add_feature](#fn-add_feature)
* [fn build_image](#fn-build_image)
* [fn create_dev_environment](#fn-create_dev_environment)

## Public Items

### fn new

#### Definition

```rust
    pub fn new(base_image: &str) -> Self {
        Self {
    // ... function body
}
```

### fn add_command

#### Definition

```rust
    pub fn add_command(&mut self, command: &str) {
        if command.is_empty() {
    // ... function body
}
```

### fn generate

#### Definition

```rust
    pub fn generate(&self) -> String {
        let mut dockerfile = format!("# syntax=docker/dockerfile:1\nFROM {}\n", self.base_image);
```

### fn new

#### Definition

```rust
    pub fn new(work_dir: impl AsRef<Path>) -> Self {
        let features_dir = work_dir.as_ref().join("features");
```

### fn add_feature

#### Definition

```rust
    pub fn add_feature(&mut self, repo_url: &str, feature_name: &str, version: &str) -> Result<(), Box<dyn Error>> {
        // Clone or update the feature repository
        let repo_path = self.clone_feature_repo(repo_url)?;
```

### fn build_image

#### Definition

```rust
    pub fn build_image(&self, tag: &str) -> Result<(), Box<dyn Error>> {
        // Create a temporary directory for the build context
        let build_context = self.features_dir.join("build_context");
```

### fn create_dev_environment

#### Definition

```rust
pub fn create_dev_environment(langs: Vec<String>, tag: &str) -> Result<(), Box<dyn Error>> {
    let mut builder = DevContainerBuilder::new("/tmp/devcontainer-builder");
```

