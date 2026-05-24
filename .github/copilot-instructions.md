# Go Coding Standards & Conventions

## Architecture & Design
- Adhere strictly to idiomatic Go (Go Proverbs).
- Accept interfaces, return concrete types.
- Keep packages flat; avoid deeply nested package hierarchies.

## Error Handling
- Never ignore errors; explicitly check `if err != nil`.
- Wrap errors with context using `fmt.Errorf("context: %w", err)` instead of raw errors.
- Return errors as the last value in multi-value returns.

## Concurrency & Performance
- Always use `context.Context` for cancellation, timeouts, and tracing in APIs.
- Prevent goroutine leaks; ensure channels and tickers are properly closed.
- Prefer `sync.Pool` for highly allocated, short-lived objects if performance is critical.

## Code Style
- Follow standard `gofmt` and `goimports` formatting rules.
- Keep functions short and focused on a single responsibility.