# Configuring comment rewriting

`humanize --rewrite` sends only flagged comment and docstring text after confirmation or `--yes`. It has no default model, provider, endpoint or credential file.

For an installed runtime, set `rewrite_command` in your overlay's `overlay.toml`:

```toml
rewrite_command = ["python3", "/absolute/path/to/your-runtime-adapter.py"]
```

Alternatively, pass `--command` or set `CODEJIG_REWRITE_COMMAND` to a JSON argument array. Commands run directly, without a shell, in a temporary empty directory. Use absolute paths for adapter files. The adapter receives one JSON object on stdin:

```json
{"model": "your-model", "persona": "style instructions", "blocks": [["comment text"]]}
```

It returns one JSON object on stdout with a `blocks` array of the same shape. `model` may be null when the adapter supplies its own configured default. The command owns authentication and provider-specific flags; keep those details in the overlay. A timeout, nonzero exit or malformed response leaves the affected file unchanged and stops the remaining batch, without switching providers. A rewrite rejected by the comment safety checks leaves that block unchanged.

For an API gateway, explicitly pass `--url` and `--model`, or set `CODEJIG_REWRITE_URL` and `CODEJIG_REWRITE_MODEL`. Set `CODEJIG_REWRITE_KEY` when a key is required. An explicit API URL takes precedence over the overlay's runtime command. Passing both `--command` and `--url` is an error. Model IDs are passed unchanged; code-jig does not infer the authentication method from a model's name.

An API URL must use HTTPS or loopback HTTP, and redirects are refused. Runtime commands can use the network through their own supported authentication. The core does not inspect runtime session files.
