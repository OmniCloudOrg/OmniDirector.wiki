# logging (src)

Path: `src/logging.rs`

## Table of Contents

* [struct Logger](#struct-Logger)
* [fn new](#fn-new)
* [fn info](#fn-info)
* [fn success](#fn-success)
* [fn warn](#fn-warn)
* [fn error](#fn-error)
* [fn debug](#fn-debug)
* [fn json](#fn-json)
* [fn error_chain](#fn-error_chain)
* [fn pretty_json](#fn-pretty_json)
* [fn example](#fn-example)

## Public Items

### struct Logger

#### Definition

```rust
pub struct Logger {
    show_timestamp: bool,
}
```

### fn new

#### Definition

```rust
    pub fn new(show_timestamp: bool) -> Self {
        Self { show_timestamp }
    }

    fn timestamp(&self) -> String {
    // ... function body
}
```

### fn info

#### Definition

```rust
    pub fn info<T: Display>(&self, message: T) {
        println!(
            "{}{}{}",
            self.timestamp(),
            "INFO ".bright_blue().bold(),
            message
        );
```

### fn success

#### Definition

```rust
    pub fn success<T: Display>(&self, message: T) {
        println!(
            "{}{}{}",
            self.timestamp(),
            "SUCCESS ".bright_green().bold(),
            message
        );
```

### fn warn

#### Definition

```rust
    pub fn warn<T: Display>(&self, message: T) {
        println!(
            "{}{}{}",
            self.timestamp(),
            "WARN ".yellow().bold(),
            message
        );
```

### fn error

#### Definition

```rust
    pub fn error<T: Display>(&self, message: T) {
        eprintln!(
            "{}{}{}",
            self.timestamp(),
            "ERROR ".bright_red().bold(),
            message
        );
```

### fn debug

#### Definition

```rust
    pub fn debug<T: Display>(&self, message: T) {
        println!(
            "{}{}{}",
            self.timestamp(),
            "DEBUG ".bright_magenta().bold(),
            message
        );
```

### fn json

#### Definition

```rust
    pub fn json(&self, prefix: &str, value: &Value) {
        let formatted = self.format_json(value, 0);
```

### fn error_chain

#### Definition

```rust
    pub fn error_chain(&self, error: &Error) {
        let mut current: Option<&(dyn std::error::Error + 'static)> = Some(error.as_ref());
```

### fn pretty_json

#### Definition

```rust
    pub fn pretty_json<T: serde::Serialize>(&self, prefix: &str, value: &T) -> Result<()> {
        let json_value = serde_json::to_value(value)?;
```

### fn example

#### Definition

```rust
pub fn example() -> Result<()> {
    let logger = Logger::new(true);
```

