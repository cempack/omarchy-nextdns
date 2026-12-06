<h1 align="center">NextDNS for Omarchy</h1>

<p align="center">
  See whether your DNS really goes through NextDNS, and what it blocked today.
</p>

<p align="center">
  <img alt="Omarchy plugin" src="https://img.shields.io/badge/Omarchy-plugin-8D8D8D">
  <img alt="Version 1.2.3" src="https://img.shields.io/badge/version-1.2.3-8D8D8D">
  <img alt="Verified by test.nextdns.io" src="https://img.shields.io/badge/verified%20by-test.nextdns.io-8D8D8D">
  <img alt="English and French" src="https://img.shields.io/badge/i18n-en%20%7C%20fr-8D8D8D">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-8D8D8D">
</p>

<p align="center">
  <img alt="Protected, with the last 24 hours" src="screenshots/panel.png" width="340">
  <img alt="DNS bypassing NextDNS" src="screenshots/bypassing.png" width="340">
</p>

## Install

You need the [NextDNS CLI](https://github.com/nextdns/nextdns/wiki) set up with a profile.

```sh
omarchy plugin add https://github.com/cempack/omarchy-nextdns.git --enable
```

For the last 24 hours, paste an API key from [my.nextdns.io/account](https://my.nextdns.io/account) into the panel and press Enter. It is saved to `~/.config/nextdns/api-key`, readable only by you.

## The bar icon

| | |
| --- | --- |
| logo | protected, confirmed by test.nextdns.io |
| logo with `!` | lookups go out unencrypted |
| red `!` | DNS bypasses NextDNS, or cannot reach it |
| crossed outline | the service is stopped |

Left-click opens the panel, right-click refreshes, middle-click opens the dashboard.

## Keys

`s` start or stop · `r` refresh · `a` analytics · `l` logs · `d` dashboard · `k` account page

Starting or stopping asks for your password (`pkexec nextdns start|stop`). Nothing else needs root.

## What it talks to

- `nextdns status` and `nextdns config`, which need no root.
- `https://test.nextdns.io`, when the panel opens and about every 5 minutes.
- `https://api.nextdns.io`, only with a saved key and only while the panel shows stats.

## Settings

`cliPath` · `refreshIntervalSec` · `checkConnection` · `showStats` · `apiKeyFile`, set with `omarchy bar set io.github.cempack.nextdns <key> <value> --json`.

## Remove

```sh
omarchy plugin remove io.github.cempack.nextdns
rm -f ~/.config/nextdns/api-key
```

Not affiliated with NextDNS. Logo from [Simple Icons](https://simpleicons.org) (CC0). [MIT](LICENSE).
