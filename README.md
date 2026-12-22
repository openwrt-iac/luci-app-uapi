# luci-app-uapi

> [!IMPORTANT]
> This repository is archived. Since 2026-12-22, luci-app-uapi lives in
> openwrt/luci, at
> [`applications/luci-app-uapi`](https://github.com/openwrt/luci/tree/master/applications/luci-app-uapi),
> and OpenWrt builds it with the rest of its LuCI feed. Send changes there as
> openwrt/luci pull requests, and translate the app on
> [Weblate](https://hosted.weblate.org/projects/openwrt/).
>
> For OpenWrt 25.12, the apk feed of the project keeps serving 1.2.0, the last
> release of this repository. The app in openwrt/luci is newer: its review there
> changed the views and the rpcd plugin.

LuCI web interface for [uapi](https://github.com/openwrt-iac/uapi), the native
REST API for OpenWrt. It is a local config manager: every page reads and writes
state on the router (uci, the `uapi-token` CLI, marker files) through ubus/rpcd.
It is not an HTTP API client and makes no network calls; uapi runs inside uhttpd
and there is no login flow.

## Pages

Under **Services -> uAPI**:

- **Status** -- handler installed, contract version (read from the shipped
  `/usr/share/uapi/openapi.json`), whether the API prefix is wired into uhttpd
  (and which major it serves, such as `/api/v3` or `/api/v4`), active token
  count, the HTTPS-listener and insecure-bypass posture, plus a button to
  create/remove the `/etc/uapi.insecure` marker.
- **Tokens** -- list tokens (scopes, expiry, allowed CIDRs, rate limit, last
  use), create a token (name, scope picker, expiry, source-CIDR pinning, and an
  optional per-token rate/burst override on uapi 3.0.0+), and revoke. Token
  creation shells out to `uapi-token`; the cleartext bearer is shown once.
- **Settings** -- UCI form over `/etc/config/uapi`: logging (access/debug) and
  rate limiting (rate/burst). Token sections in the same file are left untouched.

## Screenshots

OpenWrt 25.12.5 with uapi 3.1.0 and three example tokens.

![Status page](docs/screenshots/status.png)

![Tokens page](docs/screenshots/tokens.png)

![Settings page](docs/screenshots/settings.png)

## Architecture

- `htdocs/luci-static/resources/view/uapi/*.js` -- client-side views.
- `root/usr/share/rpcd/ucode/uapi.uc` -- backend (`luci.uapi`): reads local
  state, shells out to the `uapi-token` CLI, toggles the insecure marker.
- `root/usr/share/rpcd/acl.d/luci-app-uapi.json` -- ACLs for the above.
- `root/usr/share/luci/menu.d/luci-app-uapi.json` -- menu entries.

## Build

The Makefile does `include ../../luci.mk`, so the package must live inside the
luci feed tree. To build a one-off apk against a pinned SDK without a full
checkout, use the helper (downloads + verifies the SDK, injects the package,
compiles):

```sh
SDK_URL=https://downloads.openwrt.org/releases/25.12.4/targets/x86/64/openwrt-sdk-25.12.4-x86-64_gcc-14.3.0_musl.Linux-x86_64.tar.zst \
SDK_SHA256=28e004c1be4d215d19c1f12a6aa4c8d8f80689549eb707d0ff5a71f16fa8d05f \
sh scripts/build-apk.sh
```

Or, inside an existing SDK with feeds set up:

```sh
cp -r . feeds/luci/applications/luci-app-uapi
./scripts/feeds update -i && ./scripts/feeds install -p luci luci-app-uapi
make package/luci-app-uapi/compile V=s
```

Depends on `luci-base` and `uapi`. Version is sourced from `VERSION`.

## CI / release

- `.github/workflows/ci.yml`:
  - **lint**: `scripts/lint.sh` (JSON validity, JS `node --check`, ucode syntax,
    no-em-dash house style, VERSION sanity). Runs on every push/PR.
  - **build**: builds the apk against the pinned SDK and uploads it as an
    artifact.
  - **release** (on a `v*` tag): verifies the tag is signed by a key in
    `.github/release-signers.asc`, checks the tag matches `VERSION`, rebuilds the
    apk, and attaches it to the GitHub Release. The signed apk feed at
    `openwrt-iac.github.io/feed/` picks the asset up on its next aggregator run.

Releasing: bump `VERSION`, add a `## [x.y.z]` section to `CHANGELOG.md`, then
push a signed tag `vx.y.z`.

## Versioning

luci-app-uapi is versioned **independently of uapi**, on its own semver line. A
release happens only when *this app* changes; a new uapi release never forces a
version bump here.

- **MAJOR**: breaking app change (e.g. dropping support for an older uapi, or a
  redesign that changes ACLs/menus).
- **MINOR**: backwards-compatible app features (new pages, fields, options).
- **PATCH**: app bug fixes.

The app is a thin local manager, so its compatibility with uapi is broad and is
expressed by the `+uapi` dependency, not by the version number. It works with
uapi **2.x, 3.x and 4.x**: it drives the `uapi-token` CLI and the
`/etc/config/uapi` schema, offers the scope tree the installed uapi reports, and
detects whichever API major is mounted (`/api/v2`, `/api/v3`, `/api/v4` or a
later one) rather than assuming a fixed prefix. If a future uapi breaks that
local surface, the app that handles it ships as a normal release and, if
enforcement is needed, gains a version-constrained dependency
(`+uapi (>= x.y.z)`, which OpenWrt supports).

`VERSION` is the single source of truth; `PKG_RELEASE` (in the Makefile) bumps
only for packaging-only rebuilds against an unchanged `VERSION`.
