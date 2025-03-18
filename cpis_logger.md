# logger (src/cpis)

Path: `src/cpis/logger.rs`

## Table of Contents

* [fn log_with_color](#fn-log_with_color)
* [fn configure_from_env](#fn-configure_from_env)
* [fn create_progress_bar](#fn-create_progress_bar)
* [fn log_success](#fn-log_success)
* [fn log_failure](#fn-log_failure)
* [struct GroupLogger](#struct-GroupLogger)
* [fn start](#fn-start)
* [fn end](#fn-end)
* [fn step](#fn-step)
* [fn success_step](#fn-success_step)
* [fn warn_step](#fn-warn_step)
* [fn error_step](#fn-error_step)

## Public Items

### fn log_with_color

#### Definition

```rust
pub fn log_with_color(level: Level, args: std::fmt::Arguments) {
    if level <= log::max_level() {
    // ... function body
}
```

### fn configure_from_env

#### Definition

```rust
pub fn configure_from_env() -> Result<(), SetLoggerError> {
    // Check for no-color flag or environment variable
    let use_colors = !env::var("NO_COLOR").is_ok() && !env::args().any(|arg| arg == "--no-color");
```

### fn create_progress_bar

#### Definition

```rust
pub fn create_progress_bar(total: usize) -> indicatif::ProgressBar {
    let pb = indicatif::ProgressBar::new(total as u64);
```

### fn log_success

#### Definition

```rust
pub fn log_success(message: &str) {
    println!("{}✓{} {}{}{}", GREEN, RESET, GREEN, message, RESET);
```

### fn log_failure

#### Definition

```rust
pub fn log_failure(message: &str) {
    println!("{}✗{} {}{}{}", RED, RESET, RED, message, RESET);
```

### struct GroupLogger

#### Definition

```rust
pub struct GroupLogger {
    name: String,
    start_time: std::time::Instant,
}
```

### fn start

#### Definition

```rust
    pub fn start(name: &str) -> Self {
        println!("{}▼{} Starting: {}", BLUE, RESET, name);
```

### fn end

#### Definition

```rust
    pub fn end(self) {
        let duration = self.start_time.elapsed();
```

### fn step

#### Definition

```rust
    pub fn step(&self, message: &str) {
        println!("{}│{} {}", CYAN, RESET, message);
```

### fn success_step

#### Definition

```rust
    pub fn success_step(&self, message: &str) {
        println!("{}│{} {}✓{} {}", CYAN, RESET, GREEN, RESET, message);
```

### fn warn_step

#### Definition

```rust
    pub fn warn_step(&self, message: &str) {
        println!("{}│{} {}⚠{} {}", CYAN, RESET, YELLOW, RESET, message);
```

### fn error_step

#### Definition

```rust
    pub fn error_step(&self, message: &str) {
        println!("{}│{} {}✖{} {}", CYAN, RESET, RED, RESET, message);
```

