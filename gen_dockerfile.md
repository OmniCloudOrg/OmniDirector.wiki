# gen_dockerfile (src)

Path: `src/gen_dockerfile.rs`

## Table of Contents

* [struct FeatureBuilder](#struct-FeatureBuilder)
* [fn new](#fn-new)
* [fn build_feature](#fn-build_feature)

## Public Items

### struct FeatureBuilder

#### Definition

```rust
pub struct FeatureBuilder {
    base_dir: PathBuf,
}
```

### fn new

#### Definition

```rust
    pub fn new<P: AsRef<Path>>(base_dir: P) -> Self {
        FeatureBuilder {
    // ... function body
}
```

### fn build_feature

#### Definition

```rust
    pub fn build_feature(&self, feature_name: &str, tag: Option<&str>) -> Result<String, Box<dyn Error>> {
        let feature_dir = self.base_dir.join(feature_name);
```

