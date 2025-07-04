# mod (src/api)

Path: `src/api/mod.rs`

## Table of Contents

* [mod index](#mod-index)
* [struct CpiState](#struct-CpiState)
* [async fn rocket](#async-fn-rocket)
* [async fn launch_rocket](#async-fn-launch_rocket)

## Public Items

### mod index

#### Definition

```rust
pub mod index;

// Plugin System state stored in application state
pub struct CpiState {
    pub plugin_system: Arc<PluginSystem>,
    pub executor: Arc<PluginExecutor>,
}

// Request format for plugin actions
#[derive(Debug, Deserialize)]
struct PluginActionRequest {
    provider: String, // new field for provider/plugin name
    feature: String,
    action: String,
    #[serde(default)]
    params: HashMap<String, Value>,
    #[serde(default = "default_timeout")]
    timeout_seconds: u64,
}

fn default_timeout() -> u64 {
    60
}

// Response format for plugin actions
#[derive(Debug, Serialize)]
struct PluginActionResponse {
    success: bool,
    result: Option<Value>,
    error: Option<String>,
    execution_time_ms: u64,
    feature: String,
    action: String,
}

// Custom error handling
#[derive(Debug, Responder)]
enum ApiError {
    #[response(status = 400)]
    BadRequest(String),

    #[response(status = 404)]
    NotFound(String),

    #[response(status = 500)]
    Internal(String),

    #[response(status = 408)]
    Timeout(String),
}

    // ... additional module content
}
```

### struct CpiState

#### Definition

```rust
pub struct CpiState {
    pub plugin_system: Arc<PluginSystem>,
    pub executor: Arc<PluginExecutor>,
}
```

### async fn rocket

#### Definition

```rust
pub async fn rocket(
    plugin_system: Arc<PluginSystem>,
    executor: Arc<PluginExecutor>,
) -> rocket::Rocket<rocket::Build> {
    // Load environment variables
    let host = env::var("HOST").unwrap_or_else(|_| "0.0.0.0".to_string());
    let port = env::var("PORT").unwrap_or_else(|_| "8081".to_string());

    println!("🌐 Server will run at http://{}:{}", host, &port);

    // Log system status
    let features = plugin_system.get_available_features().await;
    println!("📋 Loaded features: {:?}", features);

    // Configure Rocket
    let config = rocket::Config::figment()
        .merge(("address", host))
        .merge(("port", port.parse::<u16>().unwrap()));

    rocket::custom(config)
        .manage(CpiState {
    // ... function body
}
```

### async fn launch_rocket

#### Definition

```rust
pub async fn launch_rocket(
    plugin_system: Arc<PluginSystem>,
    executor: Arc<PluginExecutor>,
) {
    // Set up graceful shutdown handler
    let plugin_system_clone = Arc::clone(&plugin_system);
    let executor_clone = Arc::clone(&executor);
    
    tokio::spawn(async move {
        tokio::signal::ctrl_c().await.ok();
        println!("\n🛑 Received shutdown signal...");
        if let Err(e) = crate::shutdown_system(plugin_system_clone, executor_clone).await {
            eprintln!("❌ Shutdown error: {}", e);
        }
        std::process::exit(0);
    });

    rocket(plugin_system, executor).await.launch().await.unwrap();
    // ... function body
}
```

