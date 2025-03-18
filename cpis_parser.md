# parser (src/cpis)

Path: `src/cpis/parser.rs`

## Table of Contents

* [fn parse_output](#fn-parse_output)

## Public Items

### fn parse_output

#### Definition

```rust
pub fn parse_output(output: &str, parse_rules: &ParseRules, params: &HashMap<String, Value>) -> Result<Value, CpiError> {
    debug!("Parsing output with rule type: {:?}", parse_rule_type(parse_rules));
```

