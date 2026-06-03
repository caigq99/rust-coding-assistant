# Rust Coding Patterns

## Project Setup Templates

Default to Rust 2024 for new projects. Preserve the existing `Cargo.toml` edition for edits inside an existing codebase unless the user asks to migrate.


### Simple binary

```toml
[package]
name = "app"
version = "0.1.0"
edition = "2024"

[dependencies]
```

```rust
fn main() {
    println!("hello");
}
```

### Library with public error type

```toml
[dependencies]
thiserror = "1"
```

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum MyError {
    #[error("invalid input: {0}")]
    InvalidInput(String),
}

pub fn do_work(input: &str) -> Result<String, MyError> {
    if input.trim().is_empty() {
        return Err(MyError::InvalidInput("empty input".into()));
    }
    Ok(input.trim().to_owned())
}
```

### CLI application

Use `clap` for non-trivial argument parsing. Use `anyhow` for top-level application errors.

```toml
[dependencies]
anyhow = "1"
clap = { version = "4", features = ["derive"] }
```

```rust
use anyhow::Result;
use clap::Parser;

#[derive(Debug, Parser)]
struct Args {
    #[arg(short, long)]
    name: String,
}

fn main() -> Result<()> {
    let args = Args::parse();
    println!("hello {}", args.name);
    Ok(())
}
```

### Tokio service skeleton

```toml
[dependencies]
tokio = { version = "1", features = ["macros", "rt-multi-thread", "signal", "sync", "time"] }
anyhow = "1"
```

```rust
use anyhow::Result;
use tokio::sync::watch;

#[tokio::main]
async fn main() -> Result<()> {
    let (shutdown_tx, shutdown_rx) = watch::channel(false);

    let worker = tokio::spawn(run_worker(shutdown_rx));

    tokio::signal::ctrl_c().await?;
    let _ = shutdown_tx.send(true);

    worker.await??;
    Ok(())
}

async fn run_worker(mut shutdown: watch::Receiver<bool>) -> Result<()> {
    loop {
        tokio::select! {
            _ = shutdown.changed() => {
                if *shutdown.borrow() {
                    break;
                }
            }
            _ = tokio::time::sleep(std::time::Duration::from_secs(1)) => {
                // do work
            }
        }
    }
    Ok(())
}
```

## API Design Defaults

- Use `&str` for read-only text input.
- Use `&[T]` for read-only list input.
- Return owned values when the result is newly created.
- Return references only when they clearly borrow from an input and the relationship is simple.
- Keep public generic bounds minimal and close to the function that needs them.
- Prefer `impl Trait` in argument position for ergonomic APIs and named generics when the same type relationship appears more than once.

## Error Handling Choices

- Binary/application: `anyhow::Result<T>` is acceptable for quick propagation with context.
- Library: define a public error enum with `thiserror` or a hand-written error type.
- Do not expose `anyhow::Error` from library APIs unless the library is intentionally application-specific.
- Add context at boundary operations such as file I/O, parsing, network calls, and database calls.

## Borrow Checker Repair Patterns

### Shorten a borrow

```rust
let len = value.name.len();
value.count += len;
```

Prefer this over keeping `let name = &value.name;` alive while mutating `value`.

### Use ownership for returned data

```rust
fn first_word_owned(s: &str) -> Option<String> {
    s.split_whitespace().next().map(str::to_owned)
}
```

Use this when the caller needs data independent of the original input.

### Split mutable borrows

Use methods like `split_at_mut`, field-level borrowing, or helper functions when mutating disjoint parts of a structure.

## Async Safety Checklist

- No blocking I/O in async tasks unless wrapped in `spawn_blocking`.
- No mutex guard held across `.await` unless using an async-aware mutex and the critical section is intentionally async.
- Spawned task outputs are awaited, logged, or supervised.
- Channels are bounded when producers can outpace consumers.
- Shutdown path is explicit.

## Testing Templates

### Unit test

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn handles_valid_input() {
        assert_eq!(do_work(" abc ").unwrap(), "abc");
    }

    #[test]
    fn rejects_empty_input() {
        assert!(do_work(" ").is_err());
    }
}
```

### CLI smoke test

Recommend `assert_cmd` and `predicates` for CLI integration tests when external dev-dependencies are acceptable.

```toml
[dev-dependencies]
assert_cmd = "2"
predicates = "3"
```

## Validation Commands

```bash
cargo fmt --all -- --check
cargo check --all-targets --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```
