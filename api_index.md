# index (src/api)

Path: `src/api/index.rs`

## Table of Contents

* [struct HtmlResponse](#struct-HtmlResponse)
* [fn index](#fn-index)

## Public Items

### struct HtmlResponse

#### Definition

```rust
pub struct HtmlResponse(String);
```

### fn index

#### Definition

```rust
pub fn index(cpi_state: &rocket::State<CpiState>) -> HtmlResponse {
    // Get version from cargo package
    let version = env!("CARGO_PKG_VERSION");
    let providers = cpi_state.cpi_system.get_providers();
    
    // Create a JSON string of providers for JavaScript
    let providers_json = serde_json::to_string(&providers).unwrap_or_else(|_| "[]".to_string());
    
    let html = format!(
        r#"<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CPI System API</title>
    <style>
        :root {{
            --bg-color: #121212;
            --surface-color: #1e1e1e;
            --primary-color: #3644d9;
            --primary-light: #4e59e6;
    // ... function body
}
```

