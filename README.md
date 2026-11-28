# DittoDuo MCP bridge

Connects MCP hosts (Claude Desktop, Claude Code, Cursor and others) to the MCP server built into
[DittoDuo](https://dittoduo.io/mcp), a clipboard history manager for macOS 15 Sequoia or later.

This repo holds a launcher, not a server. `server/launcher.js` is about 200 lines of dependency-free Node. It finds
the helper inside the installed app, checks the helper's code signature, runs it, and checks the running process's
signature again before passing it any input. MCP messages pass straight through; the launcher never reads or changes
them. It is the entry point of the `.mcpb` bundle and the `bin` of the npm package `@dittoduo/mcp`.

## Requirements

- DittoDuo installed in `/Applications` or `~/Applications`.
- DittoDuo Pro, with MCP access turned on in DittoDuo Settings → MCP. It is off until you turn it on. Without both, the
  helper still starts and lists its tools, but answers every call with a short refusal.

## What an assistant can see

Read-only access to recent clips only (7 days by default, up to 90). Likely secrets such as tokens, API keys,
passwords, one-time codes and card numbers are redacted before anything leaves the helper. Redaction is pattern-based:
a safety net, not a guarantee. The helper makes no network calls, but what an assistant reads goes to its AI provider.
DittoDuo keeps a local log of recent assistant reads.

| Tool | What it does |
| --- | --- |
| `list_clips` | Recent clips, newest first, with redacted 80-character previews. Optional `limit` (1–50) and `kind` (`text`, `image`, `mixed`, `fileRef`). |
| `get_clip` | One clip by id. Optionally includes the redacted text (up to 32 KB), a thumbnail, and file paths. |

Every response stays under 64 KB.

## Install

The app's helper works with any MCP host directly, without this bridge.

**Claude Code:**

```bash
claude mcp add --scope user dittoduo -- /Applications/DittoDuo.app/Contents/Helpers/DittoDuoMCP
```

**Claude Desktop, Cursor and other hosts:** add this inside the `mcpServers` section of the host's configuration file:

```json
{
  "mcpServers": {
    "dittoduo": {
      "command": "/Applications/DittoDuo.app/Contents/Helpers/DittoDuoMCP",
      "args": [],
      "type": "stdio"
    }
  }
}
```

DittoDuo Settings → MCP shows the same path and copies the configuration for you. Setup guide:
[dittoduo.io/mcp](https://dittoduo.io/mcp).

**Through this bridge (not released yet):** the `.mcpb` bundle for Claude Desktop and the npm package aren't published.
Once they are, the bundle will be on this repo's releases page, and npm users should pin a version:
`npx -y @dittoduo/mcp@1.0.2`.

## What the launcher does

1. **Finds the helper.** It tries, in order:
   - `$DITTODUO_HELPER`, which must be an absolute path;
   - `/Applications/DittoDuo.app/Contents/Helpers/DittoDuoMCP`;
   - `~/Applications/DittoDuo.app/Contents/Helpers/DittoDuoMCP`.
2. **Checks the signature** with `/usr/bin/codesign --verify --strict` against this requirement:

   ```
   identifier "com.501coding.dittoduo.mcp" and anchor apple generic
     and certificate 1[field.1.2.840.113635.100.6.2.6] /* exists */
     and certificate leaf[field.1.2.840.113635.100.6.1.13] /* exists */
     and certificate leaf[subject.OU] = "473BT83344"
   ```

   The helper must therefore be signed with a Developer ID Application certificate issued by Apple to team `473BT83344`.
   An Apple Development signature doesn't pass. A helper chosen through `$DITTODUO_HELPER` gets the same check.
3. **Runs it, then checks the running process** (`codesign --verify --strict -R=<requirement> <pid>`) before any input
   reaches it. If that fails, the helper is killed.
4. **Pipes stdio** between the host and the helper, rather than letting the helper inherit it. Hosts that run the
   launcher inside their own Node runtime (Claude Desktop does) hand it streams that are not file descriptors 0 and 1.
   SIGTERM, SIGINT and SIGHUP are forwarded, and the launcher exits with the helper's code or signal.

On failure it writes one line to stderr and exits 1:

- `dittoduo-mcp: DittoDuo isn't installed. Get it at https://dittoduo.io/download`
- `dittoduo-mcp: The DittoDuo helper failed its signature check; reinstall DittoDuo.`
- `dittoduo-mcp: DITTODUO_HELPER must be an absolute path to the DittoDuoMCP helper.`

`DITTODUO_ALLOW_DEVELOPMENT_SIGNATURE=1` accepts any Apple-issued certificate for the same team, which is useful for
testing a local Apple Development build of DittoDuo. Released DittoDuo is always Developer ID signed and notarized.

## Security notes

- **No dependencies.** The npm package holds `server/launcher.js`, `package.json`, `README.md` and `LICENSE`. The
  bundle holds the launcher, `manifest.json` and `LICENSE`.
- **Built in CI.** Releases are built by `.github/workflows/release.yml` from a tag. npm releases use trusted publishing
  with a provenance attestation.
- **Check-then-run gap, closed.** A drag-installed `/Applications/DittoDuo.app` and `~/Applications` are writable by
  the user, so a same-user process could swap the helper between the file check and `spawn`. The launcher therefore
  also checks the running process before sending it anything, and the helper does nothing until its first message. What
  remains is a same-user attacker, who can already read the user's data.
- **No network.** Neither the launcher nor the helper makes network calls.

## Development

```sh
node --test                                         # unit + stdio pass-through tests
npx -y @anthropic-ai/mcpb@2.1.2 validate manifest.json
npx -y @anthropic-ai/mcpb@2.1.2 pack . dittoduo.mcpb  # files listed in .mcpbignore stay out
```

The tests fake `codesign` and `spawn`, except the process-level ones. Those run the real launcher against a stub helper
(byte-for-byte pass-through, host streams that are not fds 0/1, loading with `import()`), and on macOS check that the
real `codesign` rejects an unsigned helper both as a file and as a running pid.

Releasing and the MCP Registry: [RELEASING.md](RELEASING.md).

## License

MIT. See [LICENSE](LICENSE).
