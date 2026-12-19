# Recipe provenance

The recipe is adapted from the nixpkgs `mcp-nixos` package and carries `patches/port-to-official-mcp-sdk.patch`. The patch ports the pinned upstream source from `fastmcp` to the official MCP Python SDK and is part of the published package.

The port avoids maintaining a separate `fastmcp` producer and overlay: upstream requires a `fastmcp` version that the available nixpkgs channels do not provide as a usable combination, while the official SDK is available in this flake's package set.

## Patch contract

`patchFlags` uses `-p1 --fuzz=0`; a drifted hunk fails instead of applying with fuzz. The patch also updates dependency metadata, tool annotations, and tests.

`update-version` changes only `pin.nix`. When upstream changes a patched region, the build fails at `applying patch` and names the hunk. Reapply the patch to the new upstream revision, resolve conflicts, regenerate `patches/port-to-official-mcp-sdk.patch`, and run the package's formatting and checks. Keep `patches` in `updateBranches.extraBranchOwnedFiles` so each tracked branch retains a patch compatible with its pin.

## Tests and retirement

`doCheck` remains enabled because the port changes the dependency closure and the tests guard behavior. `tests/test_integration.py` remains disabled because it requires network access.

Retire the patch when upstream provides a compatible official-SDK port. Delete this producer when the nixpkgs recipe can build the application with an available dependency set directly.
