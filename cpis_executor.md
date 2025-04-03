# executor (src/cpis)

Path: `src/cpis/executor.rs`

## Table of Contents

* [fn execute_action](#fn-execute_action)
* [fn execute_command_vm](#fn-execute_command_vm)

## Public Items

### fn execute_action

#### Definition

```rust
pub fn execute_action(
    provider: &Provider,
    action_name: &str,
    params: HashMap<String, Value>,
) -> Result<Value, CpiError> {
    // ... function body
}
```

### fn execute_command_vm

#### Definition

```rust
pub fn execute_command_vm(command: &str) -> Result<String, CpiError> {
    // Get SSH credentials from environment variables
    let host = env::var("OMNI_SSH_HOST").map_err(|_| {
    // ... function body
}
```

#### Documentation

Execute a command on a remote VM via SSH using the ssh2 crate  Retrieves SSH credentials from environment variables: - OMNI_SSH_HOST: Hostname or IP address - OMNI_SSH_USER: SSH username - OMNI_SSH_PASSWORD: SSH password 

##### Arguments

* `command` - The command to execute on the remote VM
##### Returns

* The command output as a string if successful
* A CpiError if any part of the operation fails
