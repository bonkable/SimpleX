Hi! Welcome to my little toy-project to let random people contact me easier.

The [SimpleX protocol](https://simplex.chat/docs/simplex.html) is really cool and they are the current peak of secure messaging as far as I'm aware.

This project's goal is to offer instant access to chatting with other SimpleX users (particularly, me)!

---

When you [enter the page](https://bonkable.github.io/SimpleX/), you're given a randomly-generated profile, and when you leave/refresh the page, that profile is **DEAD.**
- The session isn't stored anywhere, not on a server and not in your browser
- If you sent a message to someone, you can't read their reply after you close the page
- If you want a permanent SimpleX profile, you should pick up the official app

The page is static, meaning no server-side code or downloads or tracking (keep reading).

Messages are encrypted end-to-end (E2EE) and communication is handled through the SimpleX protocol and network relays.

The network relays hide your IP address from recipients. However, the browser needs a websocket tunnel to connect to the first relay (because relays lack browser/websocket support), so your IP is necessarily visible to the tunnel operator and the first relay only. E2EE still protects your messages, and you can further hide your IP with a VPN.

The default tunnel is operated for free by [this repository](https://github.com/abdulrahman1s/simplex-client#browser-tunnel-cloudflare-worker), with no uptime guarantees. Its source code is available for self-hosting, and you can set a different tunnel.

The same repository provides a SimpleX client in WebAssembly (WASM) form so the browser can run it. It's bundled into the page hosted by this repository, so changes there won't affect this page.

---

Disclaimer: I'm not a security expert. This isn't a water-tight privacy solution for spies. Use the official app or find something else.

Disclaimer: I've used LLMs for testing and auditing the code. I make errors and want something triple-checking after me.
