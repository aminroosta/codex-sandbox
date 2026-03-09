# codex-sandbox

Thin macOS sandbox wrapper for running the `codex` CLI in a sandbox.

```bash
./codex-sandbox <codex-args>
```

- Sandbox rules are defined in `codex-dev-only.sb` and applied with `sandbox-exec -f`.
- Default file access: deny all `file-write*`; deny `file-read*`; explicit file access allowlist.
- Default process access: deny all `process-exec`; explicit process execution allowlist
- The process is started with a clean environment using `/usr/bin/env -i`.
- Only these variables are forwarded: `HOME`, `PATH`, `EDITOR`, `VISUAL`, `TERM`, `TMPDIR`.
