A web proxy. It opens a site in an ordinary browser tab, and it says where it does not work.

Routing your browsing through someone else's machine is something you should be able to check
instead of being asked to trust. So:

- The [status page](https://trickybird.com/status?utm_source=github&utm_medium=referral&utm_campaign=org-profile) is written by a suite that opens those sites.
  Where video plays but signing in does not, it says so.
- The [leak test](https://trickybird.com/proof?utm_source=github&utm_medium=referral&utm_campaign=org-profile) runs in your own browser.
- The [extension](https://github.com/Trickybird/chrome-extension) is here in full, and the archive it
  ships rebuilds from that source byte for byte. It asks for access to no site at all.

Behind those is a rewriting proxy: it serves a site through our own domain and carries applications
rather than pages (video, WebSocket traffic, apps that never do a full navigation). That part is
closed, and deliberately. Its rewriting rules and the addresses it answers on are the first thing
worth reading for anyone who wants to block it, and publishing them spends the only asymmetry we
have. The extension is the opposite case: it already ships to every user as readable source, so
closing it would hide the one thing worth checking, which is what it asks your browser for.

[trickybird.com](https://trickybird.com/?utm_source=github&utm_medium=referral&utm_campaign=org-profile) ·
[Support](https://trickybird.com/support?utm_source=github&utm_medium=referral&utm_campaign=org-profile) ·
[Privacy](https://trickybird.com/privacy?utm_source=github&utm_medium=referral&utm_campaign=org-profile) ·
[Terms](https://trickybird.com/terms?utm_source=github&utm_medium=referral&utm_campaign=org-profile) ·
Security reports to security@trickybird.com
