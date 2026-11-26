# FNode-sing

A [sing-box](https://github.com/SagerNet/sing-box) fork carrying the small patch set that
[FNode](https://github.com/tavut846/FNode) (a node agent between an Xboard panel and sing-box)
needs. It is **not** an official sing-box release and has no affiliation with the sing-box authors.
FNode uses it through a `replace` in its `go.mod`; the Go module path stays
`github.com/sagernet/sing-box`.

## Branches and tags

| Branch | Base | Use |
| --- | --- | --- |
| `fnode` (default) | upstream `v1.15.0-alpha.13` (**alpha**) | tags `v1.15.0-alpha.13-fnode.N` |
| `fnode-1.14` | upstream `v1.14.4` (latest stable) | tags `v1.14.4-fnode.N` |

## Patches (one commit each, on top of the upstream tag)

1. `adapter`: `Remove()` and start-after-boot for the inbound and outbound managers, so nodes and
   panel outbounds can be added, replaced and removed while the box runs.
2. `route`: `Router.UpdateRules` swaps rules and rule-sets at runtime; on an error nothing changes.
3. `protocol`: `UpdateUsers` on inbounds (`adapter.UpdatableInbound[T]`,
   `UpdatableShadowsocksInbound`) to replace the user list without recreating the inbound.
   (On the 1.15 branch the `http` inbound is skipped: its authenticator moved into sing's HTTP server
   and FNode does not manage HTTP users.)
4. `route`: `override_destination` on the `sniff` rule action (restores the old inbound
   `sniff_override_destination`).

`git log upstream-tag..fnode` shows exactly these commits. Rebase them onto a newer upstream tag
to update.

## License

Same as upstream: GNU General Public License v3.0 or later, with sing-box's additional term that
no derivative work may use the name or imply association with the application without prior
consent (see `LICENSE`). The corresponding source of any FNode build is this repository at the tag
named in FNode's `go.mod`.

## Upstream README

See https://sing-box.sagernet.org and https://github.com/SagerNet/sing-box.
