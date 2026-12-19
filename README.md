# mcp-nixos

A Nix flake that packages [mcp-nixos](https://github.com/utensils/mcp-nixos), an MCP server that answers questions about NixOS packages and options, Home Manager, nix-darwin, and related Nix resources from published sources rather than from memory.

## Outputs

`packages.mcp-nixos`, also `packages.default`, on `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`: the MCP server, whose `bin/` holds `mcp-nixos`. Name that in an MCP client's command; the interpreter and its dependencies are already in the closure.

```sh
nix run .#mcp-nixos                                   # stdio transport, the default
MCP_NIXOS_TRANSPORT=http MCP_NIXOS_PORT=8000 mcp-nixos # HTTP, endpoint at /mcp
```

`MCP_NIXOS_HOST`, `MCP_NIXOS_PATH`, and `MCP_NIXOS_STATELESS_HTTP=1` shape the HTTP listener. On the default `127.0.0.1` bind the SDK also rejects a `Host` header outside `127.0.0.1`, `localhost` and `[::1]` with `421 Misdirected Request`; `MCP_NIXOS_HOST=0.0.0.0` validates no `Host` at all, which is what the pre-port server did on every bind.

## Behavior of the packaged build

This package is built from upstream with a standing patch that replaces its `fastmcp` dependency with the official MCP Python SDK ([PROVENANCE.md](PROVENANCE.md) carries the patch intent and update procedure). The packaged build has these client-visible differences from the pre-port `fastmcp` implementation:

- Unknown argument names are ignored instead of rejected; missing required arguments still fail, but validation error text differs.
- Tool titles are absent. Capabilities differ: `listChanged` is true for prompts, resources and tools, `resources.subscribe` is true, and `logging` and the UI extension are absent.
- Tool names, parameter names, result text, and `structuredContent` are unchanged. The `nix` tool description gains a trailing newline.
- On the default loopback HTTP bind, the SDK rejects a `Host` outside `127.0.0.1`, `localhost` and `[::1]` with `421 Misdirected Request`. `MCP_NIXOS_HOST=0.0.0.0` disables `Host` validation; `Origin` validation remains off.
- A nonexistent `SSL_CERT_FILE` prevents `fastmcp` HTTP startup; the SDK starts and serves requests.

## Notes

- The tools query public services over HTTPS (the NixOS search API, NixHub, cache.nixos.org, nix.dev, wiki.nixos.org, FlakeHub, NuschtOS, noogle.dev), so the host needs outbound HTTPS. The system CA bundle is baked into the wrapper.
- Noogle and Nixvim data are fetched whole and cached in the running process, so the first query against those sources pulls a full dataset before answering.
- The `flake-inputs` action shells out to `nix` and needs it on `PATH`. The `store` action reads the Nix store directly without Nix, and nothing else needs it.
- The published systems exclude `x86_64-darwin`.

See [LICENSE.md](LICENSE.md) for licensing and copyright, and [NOTICE.md](NOTICE.md) for the terms of upstream and distributed artifacts.
