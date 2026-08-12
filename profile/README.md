## TrickyBird

A web proxy that opens a site in an ordinary browser tab. Nothing to install, no account, and no
list of countries to choose from.

The product runs at [trickybird.com](https://trickybird.com).

### What we build

The proxy itself is a service that serves a site through our own domain, rewriting HTML, CSS and
JavaScript as they pass and injecting a Service Worker, so the address of the site you open never
appears in your URL bar or on the page you see. It carries applications rather than pages: video,
WebSocket traffic, and single-page apps that never do a full navigation. Around it sit the console
people actually use, a suite that opens named sites and reports what worked, and the infrastructure
that keeps more than one gateway answering.

How completely any given site works varies by site. The [status page](https://trickybird.com/status)
says which is which rather than leaving you to find out, and you can run the
[leak test](https://trickybird.com/proof) yourself instead of taking our word for what leaves the tab.

### What is open here

**[chrome-extension](https://github.com/Trickybird/chrome-extension)** routes one tab through the
proxy and leaves every other tab alone. It asks for access to no site at all, and that is a property
of how its rules are built rather than a promise: Chrome requires host access for two actions, and
the extension uses neither. Manifest V3, no runtime dependencies, and the archive it ships can be
rebuilt from this source byte for byte.

The rest is closed, and the reason is worth stating plainly. What a rewriting proxy is worth to the
people who block it is its rewriting rules and the list of addresses it answers on; publishing those
buys a reader nothing they cannot get by using the product, and spends the only asymmetry we have.
The extension is the opposite case. It already ships to every user as readable source, so keeping it
closed would protect nothing while hiding the one thing worth checking, which is what it asks your
browser for.

### Contact

[Support](https://trickybird.com/support) ·
[Privacy](https://trickybird.com/privacy) ·
[Terms](https://trickybird.com/terms) ·
Security reports to security@trickybird.com
