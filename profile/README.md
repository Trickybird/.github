## TrickyBird

A web proxy. It opens a site in an ordinary browser tab, and it says where it does not work.

Routing your browsing through somebody else's machine is something you should be able to check
rather than be asked to trust. Most of what follows is about how you check it.

### What you can check yourself

- The [status page](https://trickybird.com/status) reports per site, written by a suite that opens
  those sites rather than by whoever is feeling optimistic that week. Where video plays but signing
  in does not, it says exactly that.
- The [leak test](https://trickybird.com/proof) runs in your own browser. The address of the site you
  open never appears in your URL bar or on the page you see, and that page is where you confirm it.
- The [extension](https://github.com/Trickybird/chrome-extension) is here in full, and the archive it
  ships can be rebuilt from this source byte for byte. It asks for access to no site at all, which
  falls out of how its rules are built: Chrome requires host access for two actions, and it uses
  neither.

### What we build

The proxy serves a site through our own domain, rewriting HTML, CSS and JavaScript as they pass and
injecting a Service Worker. It carries applications rather than pages: video, WebSocket traffic, and
single-page apps that never do a full navigation. Around it sit the console people use, the suite
that keeps the status page honest, and the infrastructure that keeps more than one gateway answering.

How completely a given site works varies by site, and some of it is still partial. That is the
honest state of rewriting live applications, and the status page is where it is written down.

### Why only the extension is open

What a rewriting proxy is worth to the people who block it is its rewriting rules and the list of
addresses it answers on. Publishing those buys a reader nothing they cannot get by using the product,
and spends the only asymmetry we have. The extension is the opposite case: it already ships to every
user as readable source, so keeping it closed would protect nothing while hiding the one thing worth
checking, which is what it asks your browser for.

### Contact

[Support](https://trickybird.com/support) ·
[Privacy](https://trickybird.com/privacy) ·
[Terms](https://trickybird.com/terms) ·
Security reports to security@trickybird.com
