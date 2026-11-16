<h1 align="center">RSS Feeds</h1>

<p align="center">
  <strong>Poll RSS/Atom feeds with filters and enqueue matching items.</strong>
</p>

<p align="center">
  <a href="https://github.com/krate-apps/fleet"><img src="https://img.shields.io/badge/Fleet-official%20extension-0B1220?logo=go&logoColor=white" alt="Fleet official extension" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/version-1.0.0-informational" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/engine-rTorrent-brightgreen" alt="rTorrent" />
</p>

<p align="center">
  <a href="#configuration">Configuration</a> ·
  <a href="#install">Install</a> ·
  <a href="https://github.com/krate-apps/fleet">Fleet</a> ·
  <a href="https://github.com/krate-apps/fleet-official-bucket">Official bucket</a> ·
  <a href="https://github.com/krate-apps/fleet-official-bucket/blob/main/extensions.md">All extensions</a> ·
  <a href="https://github.com/krate-apps/fleet/blob/main/docs/developer/create-extension.md">Create an extension</a>

</p>

---

<p align="center"><code>org.fleet.rssfeeds</code> · official Fleet extension · SDK worker package</p>


<!-- fleet-config:start -->
## Configuration

Turn this extension **on/off** with **Extensions → Activate / Deactivate**. There is no separate Enabled checkbox in settings; Apply only saves options. After a Fleet host upgrade, use **Reload workers** if RPC returns `extension worker not active`.

### Parameters

#### Add or update feed

Add a feed URL, then optionally filter titles and pick where torrents land.

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| Feed URL (`url`) | url | yes | Placeholder: `https://example.com/feed.xml` |
| Torrent label (`label`) | text | no | Placeholder: `movies` |
| loginmgr account name (optional) (`loginAccount`) | text | no | Placeholder: `tracker-account` Advanced (under More options). |
| Include title regex (RE2) (`includeRegex`) | text | no | Placeholder: `1080p\|Bluray` Advanced (under More options). |
| Exclude title regex (RE2) (`excludeRegex`) | text | no | Placeholder: `CAM\|TS` Advanced (under More options). |
| Poll interval seconds (min 60) (`intervalSec`) | number | no | How often the worker wakes up. Placeholder: `60` Advanced (under More options). |
| Intake gatewayId (optional) (`gatewayId`) | text | no | Registered client id (local-rtorrent, or a gateway id). Placeholder: `local-rtorrent` Advanced (under More options). |

### Actions

| Action | Notes |
| --- | --- |
| Poll feeds now | Primary; Target: `global` |
| Show feed status | Target: `global` |

<!-- fleet-config:end -->

## Install

Requires a running [Fleet](https://github.com/krate-apps/fleet) host (rTorrent via SCGI).

### From the Official bucket

1. Enable the **Fleet Official** bucket (`org.fleet.official`) if it is not already on.
2. Open **Extensions** → find **`org.fleet.rssfeeds`** → Install.
3. Configure from the extension’s page / Configure UI.

Listings live in [`fleet-official-bucket`](https://github.com/krate-apps/fleet-official-bucket) (`bucket/org.fleet.rssfeeds.json`).  
`package.url` / `sha256` are filled when a GitHub Release asset is published.

### Local development

```bash
make build
```

Place the built worker under Fleet’s `extensions-src/` (or install from the Official bucket).

## Package layout

```text
fleet-ext-rssfeeds/
  fleet.ext.yaml          # manifest (id, capabilities, frontend/backend)
  ui/extension.json       # declarative UI
  bin/*-worker            # JSON-RPC worker (stdin/stdout), when present
  cmd/                    # Go worker sources, when present
  LICENSE
```

## Related

| | |
| --- | --- |
| Host | [krate-apps/fleet](https://github.com/krate-apps/fleet) |
| Docs | [Create an extension](https://github.com/krate-apps/fleet/blob/main/docs/developer/create-extension.md) |
| All extensions | [Catalogue](https://github.com/krate-apps/fleet-official-bucket/blob/main/extensions.md) |
| Bucket listing | [fleet-official-bucket/bucket/org.fleet.rssfeeds.json](https://github.com/krate-apps/fleet-official-bucket/blob/main/bucket/org.fleet.rssfeeds.json) |
| Manifest API | `>=1.0.0 <2.0.0` |

---

<p align="center">
  Developed by the <a href="https://runkrate.com">Krate</a> team.<br />
  Released under the MIT License.
</p>

## Pack / release

```bash
make pack   # dist/<id>-linux-amd64.tar.gz + dist/SHA256SUMS
```

Tag `v*` to run `.github/workflows/release.yml` (uploads archive + `SHA256SUMS`).
