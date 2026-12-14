# Configuring comment rewriting

`code-jig humanize --rewrite --check PATH` lists flagged comment and docstring blocks locally. Omit `--check` to review the destination and confirm sending those blocks with the style instructions. For unattended use, pass `--yes`.

The first level with a configured destination wins. Setting both destinations at the same level stops the run before any text is sent.

1. Pass `--command` or `--url` on the command line.
2. Set `CODEJIG_REWRITE_COMMAND` or `CODEJIG_REWRITE_URL` in the environment.
3. Set `rewrite_command` in the overlay's `overlay.toml`.

The model comes from `--model`, then `CODEJIG_REWRITE_MODEL`. Model IDs pass through unchanged. The model name never selects the destination.

## Using the official agy CLI

Install and authenticate `agy` separately. A new personal overlay includes [rewrite_agy.py](../overlay-examples/personal/rewrite_agy.py). For an existing overlay, copy that script into it. Set the absolute script path in `overlay.toml` and use the Python executable available on your machine.

```toml
rewrite_command = ["python3", "/absolute/path/to/rewrite_agy.py"]
```

Run `code-jig humanize --rewrite PATH` to use the CLI's default model, or pass `--model` with an ID from `agy models`. The adapter sends the prompt over stdin, requests sandboxing, disables slash commands and requires one final successful result.

## Writing a runtime adapter

Use a JSON argument array for `--command` or `CODEJIG_REWRITE_COMMAND`. Code-jig runs the trusted command directly in an empty temporary directory. The command runs with your account's permissions and handles its own authentication. Keep credentials out of the argument list.

The adapter receives one UTF-8 JSON object on stdin for each file.

```json
{"model": "your-model", "persona": "style instructions", "blocks": [["comment text"]]}
```

Return one JSON object on stdout with a `blocks` array containing the same number of blocks and string lines in each block. The input `model` may be null. Each command has 120 seconds to finish.

## Using an API gateway

Set `CODEJIG_REWRITE_URL` to the full API base including any version path, and `CODEJIG_REWRITE_MODEL` to your model ID. You can also pass `--url` and `--model`. Code-jig appends `/chat/completions`. Use HTTPS or loopback HTTP. Redirects, embedded credentials, queries and fragments are refused.

If you used the old local default, set `CODEJIG_REWRITE_URL=http://localhost:20128/v1` explicitly. Move any `NINEROUTER_URL` setting to `CODEJIG_REWRITE_URL` and include the version path. Supply any required key through `CODEJIG_REWRITE_KEY`. Code-jig no longer reads `NINEROUTER_KEY` or `~/.config/9router.key`.

## Failure handling

A timeout, nonzero exit, network error or malformed reply stops the batch without switching destinations. The affected file and remaining files stay unchanged. Earlier successful writes remain in place. For a well-formed reply, the safety checks can still reject individual blocks.
