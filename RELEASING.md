# Releasing the DittoDuo MCP bridge

Maintainer steps. Users only need the [README](README.md).

## Release a version

The workflow runs the tests and `mcpb validate` on every push to `main` and every
pull request. A `v*` tag also runs the release job.

1. Bump `version` in `package.json`, `manifest.json` and `server.json` (the top-level
   `version` and the npm package's `version`) and the pinned `@dittoduo/mcp@x.y.z` version in README.md.
   Commit.
2. Tag and push: `git tag v1.0.2 && git push origin v1.0.2`.
3. The `release` job then:
   - packs `dittoduo.mcpb`;
   - checks the tag matches every version field and the README pin, and writes the
     release URL and the bundle's SHA-256 into `server.json` (`scripts/set-release.js`;
     with `--no-npm` it also drops the npm package from that file);
   - validates `server.json` against its published schema;
   - creates the GitHub release as a **draft** with `dittoduo.mcpb` and `server.json`;
   - runs `npm publish --provenance --access public`, only when the repository
     variable `PUBLISH_NPM` is `true`;
   - publishes the release. If any step fails, the release stays a draft.

The release job runs in the `release` environment. GitHub creates it on first use if
it is missing, but create it under Settings → Environments before the first tag:
that is where to add required reviewers (a manual approval before anything is
published) and a `v*` tag rule, and npm trusted publishing is scoped to it.

npm is deferred until the `dittoduo` npm scope exists. While `PUBLISH_NPM` is unset,
the release's `server.json` lists only the `.mcpb` package, so the Registry entry can
be published without npm. To turn npm on: create the `dittoduo` org with 2FA required,
publish the first version by hand, add a trusted publisher on npmjs.com for this
repository, workflow `release.yml`, environment `release`, set the package to
disallow token publishing, then set `PUBLISH_NPM` to `true`.

## Publish to the MCP Registry (run locally)

The Registry entry is `io.dittoduo/clipboard`. The `io.dittoduo` namespace is proven
by a DNS TXT record on the apex of `dittoduo.io`. Publishing is a manual step after
the release workflow finishes:

1. Once, create a key pair and the TXT record (Ed25519 needs OpenSSL 3; macOS's
   LibreSSL lacks it, so use `brew install openssl@3`). Keep `key.pem` out of this repo.

   ```sh
   OPENSSL=/opt/homebrew/opt/openssl@3/bin/openssl
   $OPENSSL genpkey -algorithm Ed25519 -out key.pem
   PUBLIC_KEY="$($OPENSSL pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
   echo "dittoduo.io. IN TXT \"v=MCPv1; k=ed25519; p=${PUBLIC_KEY}\""
   ```

   Add that record to the **apex** `dittoduo.io` (not a subdomain such as
   `_mcp-auth.dittoduo.io`). The record value is:

   ```
   v=MCPv1; k=ed25519; p=<base64 of the 32-byte Ed25519 public key>
   ```

   When rotating keys, remove the old record; a stale one makes verification fail.
2. Each release, download that release's `server.json` (it has the real SHA-256), then:

   ```sh
   brew install mcp-publisher
   PRIVATE_KEY="$($OPENSSL pkey -in key.pem -noout -text | grep -A3 "priv:" | tail -n +2 | tr -d ' :\n')"
   mcp-publisher login dns --domain dittoduo.io --private-key "$PRIVATE_KEY"
   mcp-publisher publish
   curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.dittoduo/clipboard"
   ```

When the npm package is listed, the Registry checks its ownership through `"mcpName": "io.dittoduo/clipboard"` in
`package.json`. For the `.mcpb` package it requires a GitHub or GitLab release URL that
contains "mcp", plus `fileSha256`.

The Registry is in preview and may reset its data; re-publishing is the same command.

## References

Checked on 2026-10-06.

- MCPB manifest spec: https://github.com/modelcontextprotocol/mcpb/blob/main/MANIFEST.md
- MCPB manifest schema (v0.3, the `latest` schema): https://github.com/modelcontextprotocol/mcpb/tree/main/schemas
- MCPB CLI: https://github.com/modelcontextprotocol/mcpb/blob/main/CLI.md
- server.json schema: https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json
- server.json format: https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/generic-server-json.md
- Official Registry requirements: https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/official-registry-requirements.md
- Package types and ownership checks: https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/package-types.mdx
- Registry authentication (DNS): https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/authentication.mdx
- Registry quickstart: https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/quickstart.mdx
- npm provenance: https://docs.npmjs.com/generating-provenance-statements
- npm trusted publishing: https://docs.npmjs.com/trusted-publishers
