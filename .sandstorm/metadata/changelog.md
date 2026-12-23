# v2.39.0-sandstorm-25

Upgrade to [ntfy v2.39.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.39.0) (with Sandstorm changes on top). See [upstream releases](https://github.com/binwiederhier/ntfy/blob/main/docs/releases.md) for details since the last release. Includes security updates.

# v2.38.4-sandstorm-24

Upgrade to [ntfy v2.38.4](https://github.com/binwiederhier/ntfy/releases/tag/v2.38.4) (with Sandstorm changes on top). See [upstream releases](https://github.com/binwiederhier/ntfy/blob/main/docs/releases.md) for details since the last release. Only relevant change is updating dependencies. The rest don't apply to sntfy.

# v2.38.1-sandstorm-23

Upgrade to [ntfy v2.38.1](https://github.com/binwiederhier/ntfy/releases/tag/v2.38.1) (with Sandstorm changes on top). See [upstream releases](https://github.com/binwiederhier/ntfy/blob/main/docs/releases.md) for details since the last release. Includes security fixes.

# v2.37.0-sandstorm-21

Upgrade to [ntfy v2.37.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.37.0) (with Sandstorm changes on top). See [upstream releases](https://github.com/binwiederhier/ntfy/blob/main/docs/releases.md) for details since the last release. Includes rejecting compromised eMudhra CAs.

# v2.28.0-sandstorm-18

Upgrade to [ntfy v2.28.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.28.0) (with Sandstorm changes on top). See link for upstream fixes. This is described as a "hardening" release.

# v2.27.0-sandstorm-17

Upgrade to [ntfy v2.27.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.27.0) (with Sandstorm changes on top). See link for upstream fixes, including a couple security fixes.

# v2.26.0-sandstorm-16

Upgrade to [ntfy v2.26.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.26.0) (with Sandstorm changes on top). Most importantly it fixes a DOS attack for templates. (Though this is largeyly mitigated on Sandstorm, since your server is only accessible to servers you shared it with).

# v2.25.0-sandstorm-15

Rebrand to "sntfy" to avoid expectations that this is actually "ntfy". Change SLA to no longer track non-working features or check them very carefully. It's too difficult to keep up with ntfy and account for Sandstorm's framework.

Upgrade to [ntfy v2.25.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.25.0) (with Sandstorm changes on top). See other releases in between v2.15.0 and v2.25.0 for details, though a lot of it will not apply to sntfy.

# v2.15.0-sandstorm-14

Upgrade to [ntfy v2.15.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.15.0) (with Sandstorm changes on top). For ntfy-Sandstorm, this adds:

* Mitigation around "database locked" errors (probably not an issue for Sandstorm because it's low traffic anyway)
* Build with `nopayments`, `nofirebase`, and `nowebpush` in hopes of making a slightly smaller download (and hypothetically smaller attack surface)

# v2.14.0-sandstorm-12

Upgrade to [ntfy v2.14.0](https://github.com/binwiederhier/ntfy/releases/tag/v2.14.0) (with Sandstorm changes on top). For ntfy-Sandstorm, this adds:

* pre-defined templates (github, grafana, etc)
* sprig template functions

# v2.13.0-sandstorm-11

Initial release of the Sandstorm fork.

* Adds onboarding
* Adds a whole bunch of caveats and warnings about the limitations of the Sandstorm fork
* Removes a handful of features from the UI that won't work well with the Sandstorm fork
* Adds "admin" permission for grain UI and "fullapi" permission for ntfy topic communication.

For now the permissions only show an error screen if you try to share the grain with an anon user. In the future it'll be used to guard admin features in the UI. I may also add read-only API URLs but that will require new permissions.
