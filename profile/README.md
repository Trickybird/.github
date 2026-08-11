## TrickyBird

A web proxy that opens a site in an ordinary browser tab. Nothing to install, no account, and no
list of countries to choose from.

The product runs at [trickybird.com](https://trickybird.com). What lands in this organisation is the
part of it that is worth reading on its own.

### What is here

**[chrome-extension](https://github.com/Trickybird/chrome-extension)** routes one tab through the
proxy and leaves every other tab alone. It asks for access to no site at all, and that is a property
of how its rules are built rather than a promise: Chrome requires host access for two actions, and
the extension uses neither. Manifest V3, no runtime dependencies, and the archive it ships can be
rebuilt from the source byte for byte.

### How we work

A claim here is tied to something that ran. The [status page](https://trickybird.com/status) reports
per site from an automated suite, so a site that works for video but not for signing in says exactly
that instead of leaving you to find out. Coverage varies by site and some of it is still ◐, which is
the honest state of a proxy that rewrites real applications.

You can also run the [leak test](https://trickybird.com/proof) yourself rather than take our word
for what leaves the tab. The address of the site you open never appears in your URL bar or on the
page you see.

We keep a short access log to run the service and stop abuse: a shortened form of your IP address,
the hostname you connected to, and basic response details, kept for at most 48 hours.

### Contact

[Support](https://trickybird.com/support) ·
[Privacy](https://trickybird.com/privacy) ·
[Terms](https://trickybird.com/terms) ·
Security reports to security@trickybird.com
