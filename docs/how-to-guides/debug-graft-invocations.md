---
title: "Debug Graft invocations"
description: "Use GG_VERBOSITY=debug, Vision, and structured checks to diagnose Gateway and Graft failures."
articleTitle: "Debug Graft invocations"
---
# Debug Graft invocations

## 1. Enable debug logging

```bash
export GG_VERBOSITY=debug
gg <module>
```

You can also pass `--verbosity debug`.

**Warning:** debug output can include invocation data. Use only in controlled environments.

## 2. Verify the hosted surface

1. Confirm the intended runtime in Gateway output.
2. Open Vision on the configured HTTP port (default `81`).
3. Compare discovered types/methods with your source.
4. Re-copy the install command from this Gateway instance.

## 3. Verify Caller configuration

- Remote: `host`/`Host` set to `ws://` or `wss://` **before** the first call.
- In-memory: Receiver module locally resolvable.
- After config changes, restart the Caller process (context is cached).

## 4. Classify the failure

| Symptom | Likely cause |
| --- | --- |
| `FileNotFound` Receiver DLL | `inmemory` without local module |
| `422` package generation | unsupported public type |
| Connection timeout | wrong host, proxy, or TLS termination |
| Missing method | filters, stale package, or discovery gap |

See [Troubleshooting index](../troubleshooting/troubleshooting.md).

## Receiver example

```multi
```dotnet
dotnet build ./Pricing/Pricing.csproj
gg ./Pricing/bin/Debug/net9.0/Pricing.dll
```
```javascript
npm ci && npm run build
gg ./dist/index.js
```
```python
gg ./pricing/
```
```java
mvn package
gg ./target/pricing-1.0.0.jar
```
```php
composer install
gg ./src/
```
```ruby
bundle install
gg ./lib/
```
```

## Next steps

- [Vision mismatch](../troubleshooting/vision-and-runtime-disagree.md)
- [Connection and auth failures](../troubleshooting/connection-timeout-or-authentication-failure.md)
- [Observability](../operations/logging-metrics-and-tracing.md)
