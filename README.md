<h1 align="center">byx</h1>
<p align="center">swe & legal enthusiast. i build small, dependency free osint and security tools<br/>in python, go, rust and typescript.</p>

<p align="center">
  <img src="https://img.shields.io/badge/tools-20-222?style=flat-square&labelColor=000" />
  <img src="https://img.shields.io/badge/on%20pypi-7-222?style=flat-square&labelColor=000" />
  <img src="https://img.shields.io/badge/dependencies-0-222?style=flat-square&labelColor=000" />
</p>

<br/>

### worked with

<a href="https://indicia.app"><img src="https://indicia.app/icon.png" width="18" align="top" /></a> **[indicia](https://indicia.app)** · osint research. worked on the osint methodology behind indicia's investigations.

### tools

<sub>RECON & INFRASTRUCTURE</sub>

| tool | what it does | lang | get |
|---|---|---|---|
| [**domain-recon**](https://github.com/byx051/domain-recon) | passive recon for a domain: dns, whois, subdomains, tls, header grade | <code>python</code> | <a href="https://pypi.org/project/domain-recon/"><img src="https://img.shields.io/pypi/v/domain-recon?style=flat-square&labelColor=000&color=222&label=pip" alt="pypi"></a> |
| [**ct-scout**](https://github.com/byx051/ct-scout) | maps subdomains from certificate transparency logs | <code>python</code> | <a href="https://pypi.org/project/ct-scout-cli/"><img src="https://img.shields.io/pypi/v/ct-scout-cli?style=flat-square&labelColor=000&color=222&label=pip" alt="pypi"></a> |
| [**subprobe**](https://github.com/byx051/subprobe) | probes a list of subdomains at once, flags subdomain takeovers | <code>go</code> | <a href="https://github.com/byx051/subprobe/releases"><img src="https://img.shields.io/github/v/release/byx051/subprobe?style=flat-square&labelColor=000&color=222&label=release" alt="release"></a> |
| [**asn-lens**](https://github.com/byx051/asn-lens) | who owns an ip or domain: asn, prefix, abuse contact, reverse dns | <code>python</code> | <a href="https://pypi.org/project/asn-lens-cli/"><img src="https://img.shields.io/pypi/v/asn-lens-cli?style=flat-square&labelColor=000&color=222&label=pip" alt="pypi"></a> |
| [**wellknown**](https://github.com/byx051/wellknown) | maps a site from robots.txt, sitemaps, security.txt and app links | <code>go</code> | <a href="https://github.com/byx051/wellknown/releases"><img src="https://img.shields.io/github/v/release/byx051/wellknown?style=flat-square&labelColor=000&color=222&label=release" alt="release"></a> |
| [**tls-lens**](https://github.com/byx051/tls-lens) | grades a site's tls setup: cert, chain, versions, hsts | <code>go</code> | <a href="https://github.com/byx051/tls-lens/releases"><img src="https://img.shields.io/github/v/release/byx051/tls-lens?style=flat-square&labelColor=000&color=222&label=release" alt="release"></a> |
| [**favhash**](https://github.com/byx051/favhash) | hashes a favicon the way shodan and censys do, to find related hosts | <code>python</code> | <sub>pypi soon</sub> |

<sub>DOMAINS & EMAIL</sub>

| tool | what it does | lang | get |
|---|---|---|---|
| [**squatwatch**](https://github.com/byx051/squatwatch) | finds lookalike domains someone already registered | <code>python</code> | <a href="https://pypi.org/project/squatwatch-cli/"><img src="https://img.shields.io/pypi/v/squatwatch-cli?style=flat-square&labelColor=000&color=222&label=pip" alt="pypi"></a> |
| [**domain-watch**](https://github.com/byx051/domain-watch) | watches domains for expiry, registrar and nameserver changes | <code>typescript</code> | <img src="https://img.shields.io/badge/npx-github-222?style=flat-square&labelColor=000" alt="npx"> |
| [**mail-guard**](https://github.com/byx051/mail-guard) | audits spf, dmarc, dkim, mta-sts and bimi, traces mail headers | <code>python</code> | <a href="https://pypi.org/project/mail-guard-cli/"><img src="https://img.shields.io/pypi/v/mail-guard-cli?style=flat-square&labelColor=000&color=222&label=pip" alt="pypi"></a> |
| [**dmarc-digest**](https://github.com/byx051/dmarc-digest) | turns dmarc xml reports into a readable summary | <code>typescript</code> | <img src="https://img.shields.io/badge/npx-github-222?style=flat-square&labelColor=000" alt="npx"> |
| [**link-trace**](https://github.com/byx051/link-trace) | follows a link through every redirect and flags phishing tricks | <code>python</code> | <a href="https://pypi.org/project/link-trace-cli/"><img src="https://img.shields.io/pypi/v/link-trace-cli?style=flat-square&labelColor=000&color=222&label=pip" alt="pypi"></a> |

<sub>SECRETS & INTEL</sub>

| tool | what it does | lang | get |
|---|---|---|---|
| [**secret-sweep**](https://github.com/byx051/secret-sweep) | scans a folder or repo for leaked api keys and tokens | <code>rust</code> | <a href="https://github.com/byx051/secret-sweep/releases"><img src="https://img.shields.io/github/v/release/byx051/secret-sweep?style=flat-square&labelColor=000&color=222&label=release" alt="release"></a> |
| [**jwt-peek**](https://github.com/byx051/jwt-peek) | decodes a jwt and flags weak settings, read only | <code>rust</code> | <a href="https://github.com/byx051/jwt-peek/releases"><img src="https://img.shields.io/github/v/release/byx051/jwt-peek?style=flat-square&labelColor=000&color=222&label=release" alt="release"></a> |
| [**ioc-extract**](https://github.com/byx051/ioc-extract) | pulls iocs out of any text, refangs and defangs | <code>python</code> | <sub>pypi soon</sub> |
| [**exif-scrub**](https://github.com/byx051/exif-scrub) | finds and strips gps, camera and time metadata from photos | <code>python</code> | <a href="https://pypi.org/project/exif-scrub/"><img src="https://img.shields.io/pypi/v/exif-scrub?style=flat-square&labelColor=000&color=222&label=pip" alt="pypi"></a> |

<sub>OTHER</sub>

| tool | what it does | lang | get |
|---|---|---|---|
| [**discord-bot-starter**](https://github.com/byx051/discord-bot-starter) | discord.js v14 slash command bot with a file based loader | <code>javascript</code> |  |
| [**worker-shortener**](https://github.com/byx051/worker-shortener) | url shortener and click counter on cloudflare workers and kv | <code>javascript</code> |  |
| [**luau-utils**](https://github.com/byx051/luau-utils) | typed luau helpers for roblox: signal, trove, spring, tween | <code>luau</code> |  |
| [**css-playground**](https://github.com/byx051/css-playground) | plain css and js effects, <a href="https://byx051.github.io/css-playground/">live demo</a> | <code>html / css</code> |  |

### stack

<p>
  <img src="https://skillicons.dev/icons?i=js,ts,nodejs,html,css,py,go,rust,discordjs,cloudflare,workers,sqlite,githubactions,git,lua&perline=15&theme=dark" />
</p>

<sub>plus luau and roblox studio, 10+ games and systems.</sub>

### activity

<p align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=byx051&theme=transparent" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=byx051&theme=transparent" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/byx051/byx051/output/snake-dark.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/byx051/byx051/output/snake.svg" />
  </picture>
</p>
