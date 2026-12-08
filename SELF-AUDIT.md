# Self-Audit: Data Collection and Transmission

## Scope

This audit covers the files in this repository as shipped:

- [index.html](index.html)
- [assets/index-YKcTHi3X.js](assets/index-YKcTHi3X.js)
- [assets/simplex_client_bg-B7De9rdh.wasm](assets/simplex_client_bg-B7De9rdh.wasm)
- [assets/index-DACocE7F.css](assets/index-DACocE7F.css)

The repository does not contain a server implementation, deployment manifest, privacy policy, or analytics configuration. It therefore cannot establish the logging, retention, or jurisdiction practices of the page host or network operators.

## Implicit data obtained

| Data | How it is obtained | Likely recipient(s) | Purpose or visibility |
|---|---|---|---|
| Page and asset request metadata | Loading the page and its same-origin module, CSS, and WASM assets | Page host and CDN/proxy infrastructure, if present | IP address, request time, URL/path, and HTTP headers may be logged. The referrer is disabled in [index.html](index.html#L3). |
| Browser user agent | Put into locally generated diagnostics only | User, because the export is downloaded locally; no automatic upload is present | Browser and platform information, without messages or keys. Export implementation is in [assets/index-YKcTHi3X.js](assets/index-YKcTHi3X.js#L1). |
| Engine version and timestamps | Generated locally for diagnostics | User, through local diagnostics download | Identifies the shipped client version and event timing. |
| Generic in-session event names and status codes | Recorded in an in-memory event array | User, through local diagnostics download | Includes message direction/status, connection, engine, and sanitized error codes; messages, keys, and links are not included in the export. |
| Fresh display name and ephemeral key material | Generated with `crypto.randomUUID()` when a session starts | Client-side profile and chosen network participants | A random `Browser-<8 characters>` profile name is displayed; random key material is passed to the WASM client. The value is in [assets/index-YKcTHi3X.js](assets/index-YKcTHi3X.js#L1). |
| Tunnel URL | Entered by the user or using the default | Tunnel operator | The selected WebSocket endpoint receives network traffic and connection metadata. |
| Receive-relay addresses | Entered by the user or default relays loaded by the WASM | Selected relay operators and intermediaries | Relay addresses reveal selected relay infrastructure and allow relay traffic to be associated with a connection. |
| Contact address or invitation | Pasted by the user | The corresponding peer and relay infrastructure | Used to establish or accept a conversation. The address is a connection identifier and may expose routing metadata. |
| Messages and delivery/update events | Entered or received through the chat UI | Selected peer(s), relays, and tunnel intermediaries as applicable | Chat content is user-specified, not implicit. The UI deliberately sends the text to the active chat. |
| Connection and traffic timing | Created by WebSocket and relay operations | Tunnel/relay operators and network observers | IP address, connection timing, destination, message timing/size, and connection-state metadata may be observable. |
| Session history | Held only in JavaScript/WASM memory | No automatic recipient | Reload or end clears UI and WASM state. [index.html](index.html#L16) and [assets/index-YKcTHi3X.js](assets/index-YKcTHi3X.js#L1). |

No account registration, email address, phone number, password, browser cookie, local storage, session storage, IndexedDB database, or persistent browser profile was found.

## Network destinations and third parties

### Page host and hosting infrastructure

- The page loads module, CSS, and WASM resources using same-origin relative URLs. These assets are in [assets/](assets/).
- Loading [index.html](index.html#L1-L4) sends ordinary HTTP request metadata to the page host, hosting provider, CDN, reverse proxy, or network intermediaries.
- The repository does not identify or encode a third-party analytics, crash-reporting, advertising, or tracking script.

### Default WebSocket tunnel

- The default tunnel is `wss://simplex-tunnel.citizen6775.workers.dev/v1`, visible in [index.html](index.html#L10).
- The page itself warns that this public experimental tunnel sees the user's IP and relay destinations at [index.html](index.html#L12).
- `citizen6775` appears to identify the tunnel/worker owner or account, but ownership and retention cannot be independently verified from this repository.
- `workers.dev` indicates Cloudflare Workers infrastructure. Cloudflare and/or the worker operator may have infrastructure, billing, security, or log access depending on deployment configuration. The repository does not establish the exact Cloudflare processing or retention terms.
- The tunnel value is editable, and the JavaScript accepts only `wss:` tunnels or a `ws:` tunnel on `localhost`, in [assets/index-YKcTHi3X.js](assets/index-YKcTHi3X.js#L1).
- The repository states that keys are owned by the WASM client and runs inner TLS. This reduces, but does not prove, tunnel visibility into message content.

### SimpleX message relays

The WASM contains default SMP relay addresses for both `smp*.simplex.im` and `smp*.simplexonflux.com`, with `.onion` alternatives. Representative strings are at byte offsets:

- `smp10.simplex.im` and related relays near WASM offset `30774`
- `simplexonflux.com` relays near WASM offset `30774`

Depending on where users run the `.im` or `.onion` endpoints, these relay operators can see relay-level routing and connection metadata, as well as IP information presented to their network interface. The repository does not establish that operators can read inner-encrypted message content.

### File-transfer relays

The WASM contains default XFTP addresses for `xftp*.simplex.im` and `xftp*.simplexonflux.com`, with `.onion` alternatives near WASM offsets `33898` and `33898` (representative: `xftp1.simplex.im`, `xftp1.simplexonflux.com`).

The current shipped UI does not expose file-transfer controls. These endpoints are therefore potential destinations for implementation features or future flows, not confirmed destinations for the currently visible chat UI.

### Peers and contact holders

The active peer intentionally receives shared profile data, contact/invitation data, messages, and connection identifiers needed for chat operation. The UI records generic message direction, send status, and friend/request events only for diagnostics. The peer may infer activity from the messages and timing it receives.

## Outbound behavior

The evidence in this repository establishes:

1. Initial JavaScript and WASM loading uses relative URLs and standard browser fetch/module loading.
2. Session creation generates in-memory profile/key material and creates a WebSocket to the selected tunnel.
3. The tunnel and/or configured relays carry chat traffic and relay destinations.
4. Contact addresses and invitations are accepted through the UI and passed to the WASM client.
5. Messages are sent through the active chat object to the peer/relay system.
6. Diagnostics are assembled locally and downloaded as `simplex-diagnostics.json`; no `sendBeacon`, `fetch`-based diagnostics upload, or analytics request was found.
7. Ending a session or triggering page hide closes the client and clears the chat/maps/state.

## Storage and retention

The repository explicitly states that no browser storage is used at [index.html](index.html#L16). The app implementation has no detected use of cookies, `localStorage`, `sessionStorage`, IndexedDB, or persistent profile storage.

Session keys, links, message history, friend/request state, and diagnostics event arrays are in memory. Reloading or closing the page, or clicking **End session**, discards session state. The browser, operating system, network cache, and network intermediaries may independently retain data outside this app's control.

## Third-party summary

| Third party or operator | Evidence | Information potentially obtained |
|---|---|---|
| Page host/CDN/proxy | Relative asset loading and HTTP serving | IP address, browser request headers, URL, time, asset access |
| Cloudflare Workers infrastructure / tunnel operator | `*.workers.dev` default tunnel | IP address, tunnel connection metadata, relay destinations, timing and traffic size |
| SimpleX relay operator(s): `simplex.im` | Embedded default SMP/XFTP endpoints | IP address and relay connection/routing metadata; delivery timing and traffic metadata |
| SimpleX Flux relay operator(s): `simplexonflux.com` | Embedded fallback/alternate SMP/XFTP endpoints | IP address and relay connection/routing metadata; delivery timing and traffic metadata |
| User-selected relay or tunnel operators | Editable tunnel and receive-relay inputs | Any metadata exposed by the selected protocol and endpoint, plus user-selected relay destinations |
| Chat contacts and peers | Contact/invitation and message UI | Shared profile name, contact/invitation identifiers, messages, and activity visible to the peer |
| Browser and OS | Standard browser APIs and network stack | User-agent details, random UUID generation, downloads, and network state outside repository control |

## Limitations

- Binary WASM behavior can expose only what is identifiable from embedded strings and module imports; full relay implementation, encryption behavior, and server-side handling cannot be verified in this checkout.
- The default tunnel and relay operators' privacy policies, logs, retention periods, access controls, and legal jurisdictions are not in the repository.
- No analytics/telemetry destination was found in the shipped JavaScript or HTML. Absence in this repository does not rule out logging by infrastructure outside the repository.
