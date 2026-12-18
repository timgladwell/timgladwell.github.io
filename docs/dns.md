# DNS for timgladwell.com

The site is served by GitHub Pages from this repo (`CNAME` holds
`timgladwell.com`). DNS lives outside the repo, so this doc is the record of
what is set and why.

| Layer      | Where                                                        |
|------------|--------------------------------------------------------------|
| Registrar  | Spaceship                                                    |
| DNS host   | Cloudflare (free plan), nameservers `chris` / `ligia.ns.cloudflare.com` |
| Web host   | GitHub Pages, HTTPS enforced, Let's Encrypt cert issued by GitHub |

## Records

All records are **DNS-only (grey cloud)**, not proxied through Cloudflare.

| Name | Type | Value | Why |
|------|------|-------|-----|
| `@` | A | `185.199.108.153`, `.109.153`, `.110.153`, `.111.153` | GitHub Pages apex |
| `@` | AAAA | `2606:50c0:8000::153` … `8003::153` | GitHub Pages apex, IPv6 |
| `www` | CNAME | `timgladwell.github.io.` | GitHub redirects `www` to the apex |
| `@` | HTTPS | `1 . alpn="h2"` | Lets browsers go straight to HTTPS on first visit; GitHub sends no HSTS header. No `h3`: GitHub Pages doesn't serve HTTP/3 |
| `@` | MX | `0 .` | Null MX (RFC 7505): the domain receives no mail |
| `@` | TXT | `v=spf1 -all` | No server may send mail as the domain |
| `_dmarc` | TXT | `v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s` | Receivers reject mail that claims to be from the domain or its subdomains |
| `*._domainkey` | TXT | `v=DKIM1; p=` | Empty key: any DKIM signature claiming this domain fails |
| `@` | CAA | `issue "letsencrypt.org"` | GitHub's CA. Cloudflare also adds its own CAs (comodoca, digicert, pki.goog, ssl.com) automatically because Universal SSL is on |
| `@` | CAA | `issuewild ";"` | Meant to forbid wildcard certs; has no effect now that Cloudflare's added CAA entries allow them |
| `@` | TXT | `google-site-verification=…` | Google Search Console, Domain property. The token is per user; Search Console shows it under Settings → Users and permissions |
| `_github-pages-challenge-timgladwell` | TXT | (token from GitHub) | GitHub Pages verified domain, set at the account level (github.com/settings/pages), not in repo settings |

The two verification tokens are not secret, but are omitted here because
Cloudflare and the issuing service are the source of truth for them.

## Why not proxied

Proxying would put Cloudflare's IPs in front of GitHub. GitHub's domain check
then fails and its Let's Encrypt renewal can break, and `Full (strict)` TLS mode
would take the site down when GitHub's cert expires. `Flexible` mode loops
against GitHub's HTTPS redirect. GitHub Pages is already behind Fastly's CDN, so
the proxy adds little. The cost of staying DNS-only is that no custom response
headers (HSTS, CSP) can be set; the HTTPS record covers most of what HSTS would.

Cloudflare's Universal SSL certificate exists but is never served while records
are DNS-only.

## DNSSEC

Signed by Cloudflare (algorithm 13, ECDSA P-256). The DS record at Spaceship
must match the key Cloudflare shows under DNS → Settings → DNSSEC.

When moving DNS hosts: remove the DS at the registrar first, wait for the `.com`
DS TTL (up to 24h) to pass, then move. A DS that names a key the new host
doesn't serve makes validating resolvers (Google, Quad9, Unbound) return
SERVFAIL for the whole domain. Re-enable on the new host once it is active:
enable signing there first, then add its DS at the registrar.

Check it:

```sh
dig +short DS timgladwell.com @a.gtld-servers.net    # what the registry publishes
dig +adflag +noall +comments A timgladwell.com @8.8.8.8 | grep flags   # "ad" = validated
```

## Changes

| Date | Change |
|------|--------|
| 2026-12-18 | Moved DNS from Spaceship to Cloudflare; added all records above. The old Spaceship DS was left in place at first and broke resolution until removed. DNSSEC re-enabled on Cloudflare. |
