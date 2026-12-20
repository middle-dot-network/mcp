# middle.network MCP Server

[![middle.network MCP connector - tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.github.middle-dot-network/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.middle-dot-network/mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.middle--dot--network%2Fmcp-222934)](https://registry.modelcontextprotocol.io/v0.1/servers?search=middle-dot-network)
[![Validate](https://github.com/middle-dot-network/mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/middle-dot-network/mcp/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE.md)

Hosted, remote-only **Model Context Protocol (MCP)** server for **[middle.network](https://middle.network/)** - giving AI agents and coding assistants **86 tools (85 read-only diagnostics plus on-request `create_shared_report`) for Domain Name System (DNS/DNSSEC), email deliverability (SPF/DKIM/DMARC/BIMI/MTA-STS/TLS-RPT/DANE/SMTP/DNSBL blacklists/disposable burner detection), SSL/TLS & Post-Quantum Cryptography (PQC / quantum-safe ML-KEM / CycloneDX 1.6 CBOM), website uptime, geo-blocking, TTFB speed, security headers (HSTS/CSP), bot verification, ping/traceroute/MTR/Path MTU, WHOIS/RDAP, BGP/ASN/RPKI, GeoIP, Certificate Transparency, and CIDR/Punycode/JWT network decoders** over Streamable HTTP.

- **Remote MCP Endpoint (API Key + Open Discovery):** `https://mcp.middle.network/` (Streamable HTTP, MCP `2025-11-25`, `2025-06-18`, `2025-03-26`, and `2024-11-05`)
- **Remote MCP Endpoint (OAuth 2.1 + PKCE):** `https://mcp.middle.network/oauth/mcp` (one-click browser sign-in for Claude.ai Connectors, ChatGPT Apps/Connectors, and OAuth-enabled MCP clients)
- **OAuth Discovery:** `https://mcp.middle.network/.well-known/oauth-authorization-server` and `/.well-known/oauth-protected-resource/oauth/mcp`
- **Documentation:** [middle.network/developers/mcp/](https://middle.network/developers/mcp/)
- **Free API Key:** [middle.network/account/api-keys/](https://middle.network/account/api-keys/) (`mn_live_...`)
- **Agent Skills & Multi-Platform Plugin:** [middle-dot-network/agent-plugin](https://github.com/middle-dot-network/agent-plugin)
- **n8n Community Node:** [`n8n-nodes-middle-network`](https://www.npmjs.com/package/n8n-nodes-middle-network)

No local Node.js, Python, or Docker runtime is required. Authenticate either with **OAuth 2.1 + PKCE** (`https://mcp.middle.network/oauth/mcp`, with RFC 9728 / RFC 8414 discovery, Dynamic Client Registration, and Client ID Metadata Documents) or with a Bearer API key (`Authorization: Bearer mn_live_...` on `https://mcp.middle.network/`, where discovery methods work unauthenticated).

## Safety & Design

- **Read-only diagnostics:** All 85 diagnostic and lookup tools carry `readOnlyHint: true`, `destructiveHint: false`, and `idempotentHint: true`. They never modify DNS zones, send emails, or save reports (no share links, drift history, or public feed entries). The only write tool is `create_shared_report` (`readOnlyHint: false`, `destructiveHint: false`), which saves a shareable report link only when the user asks for one.
- **Plain-English + structured output:** Every tool returns both a concise plain-English summary and structured technical findings with copy-paste remediation steps.
- **Global probes:** Multi-region tools (`health_check`, `domain_report`, `dns_propagation`, `dns_auth_vs_cache`, `dns_speed`, `http`, `web_speed`, `is_it_down`, `geoblock`, `pqc_readiness`, `ping`, `tcp_ping`, `traceroute`, `tcp_traceroute`, `mtr`, `port_check`, `mtu`) run across worldwide probes selected by canonical `<iso2>-<city>` IDs (for example `au-sydney`, `gb-london`, `de-frankfurt`, `us-virginia`), country codes (`AU`, `GB`, `US`), continents (`@EU`, `@NA`, `@OC`, `@AS`, `@APAC`), or `all` (up to 256 selectors). `geoblock`, `http`, `web_speed`, `ping`, `tcp_ping`, and `port_check` also support `ipVersion` (`auto`, `ipv4`, `ipv6`) for IPv4/IPv6-specific testing. Call `list_probes` (0 units) to discover active locations and capabilities.

## Quick Setup

### Option A: One-Click OAuth 2.1 Sign-In (Claude.ai Connectors, ChatGPT Apps/Connectors, OAuth Clients)

Use the strict OAuth endpoint **`https://mcp.middle.network/oauth/mcp`**:

- **Claude.ai (Web / Desktop / Mobile):** Settings > Connectors > Add custom connector -> URL `https://mcp.middle.network/oauth/mcp`, Authentication **Sign in now**, OAuth client **Use Claude's published identity (CIMD)** or **Register automatically (DCR)**, Transport **Streamable HTTP**.
- **ChatGPT Apps / Connectors:** Add connector URL `https://mcp.middle.network/oauth/mcp` -> ChatGPT auto-discovers OAuth 2.1 metadata, registers dynamically via `/oauth/register`, and opens your middle.network sign-in consent screen.

### Option B: Bearer API Key (Claude Code, Cursor, VS Code, Windsurf, Gemini CLI, Antigravity)

1. Create a free API key at [middle.network/account/api-keys/](https://middle.network/account/api-keys/) (starts with `mn_live_`).
2. Add `https://mcp.middle.network/` to your MCP client using one of the configs below.

### Claude Code

Install the official plugin (includes this MCP server + 11 diagnostic skills) from your terminal (bash, zsh, or PowerShell):

```bash
claude plugin install middle-network --marketplace middle-dot-network/agent-plugin
```

(Set your key via `--config api_key=YOUR_MN_LIVE_KEY` or `claude plugin configure middle-network`; inside an interactive Claude Code session you can instead run `/plugin marketplace add middle-dot-network/agent-plugin` then `/plugin install middle-network@middle-network`.)

Or add the Streamable HTTP MCP server directly from your terminal:

```bash
claude mcp add --transport http middle-network https://mcp.middle.network/ \
  --header "Authorization: Bearer YOUR_MN_LIVE_KEY"
```

Or add to `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "middle-network": {
      "type": "http",
      "url": "https://mcp.middle.network/",
      "headers": {
        "Authorization": "Bearer ${MIDDLE_NETWORK_API_KEY}"
      }
    }
  }
}
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your workspace):

```json
{
  "mcpServers": {
    "middle-network": {
      "url": "https://mcp.middle.network/",
      "headers": {
        "Authorization": "Bearer YOUR_MN_LIVE_KEY"
      }
    }
  }
}
```

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json`:

```json
{
  "inputs": [
    {
      "id": "middle-network-api-key",
      "type": "promptString",
      "description": "middle.network API key (mn_live_...)",
      "password": true
    }
  ],
  "servers": {
    "middle-network": {
      "type": "http",
      "url": "https://mcp.middle.network/",
      "headers": {
        "Authorization": "Bearer ${input:middle-network-api-key}"
      }
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "middle-network": {
      "serverUrl": "https://mcp.middle.network/",
      "headers": {
        "Authorization": "Bearer YOUR_MN_LIVE_KEY"
      }
    }
  }
}
```

### Gemini CLI

Install the full [middle-dot-network/agent-plugin](https://github.com/middle-dot-network/agent-plugin) extension (includes this MCP server + 11 network, email, and DevSecOps runbook skills):

```bash
gemini extensions install https://github.com/middle-dot-network/agent-plugin
```

Or configure `~/.gemini/settings.json` directly:

```json
{
  "mcpServers": {
    "middle-network": {
      "httpUrl": "https://mcp.middle.network/",
      "headers": {
        "Authorization": "Bearer $MIDDLE_NETWORK_API_KEY"
      }
    }
  }
}
```

### Google Antigravity

Install the full [middle-dot-network/agent-plugin](https://github.com/middle-dot-network/agent-plugin) bundle (MCP server + 11 skills) from your terminal, then enable **middle-network** in **Customizations > Installed** (or `/plugin`) to enter your API key:

```bash
agy plugin install https://github.com/middle-dot-network/agent-plugin
```

Or add the Streamable HTTP server directly via the CLI (or `~/.gemini/config/mcp_config.json`):

```bash
agy mcp add --header "Authorization: Bearer YOUR_MN_LIVE_KEY" middle-network https://mcp.middle.network/
```

```json
{
  "mcpServers": {
    "middle-network": {
      "url": "https://mcp.middle.network/",
      "headers": {
        "Authorization": "Bearer YOUR_MN_LIVE_KEY"
      }
    }
  }
}
```

## Available Tools (86)

### All-In-One Domain Audits

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `health_check` | All-in-one Domain Health Check across DNS, email auth, website HTTP/security headers, TLS, PQC posture, routing, and WHOIS with versioned v2.0.0 0-to-100 score, nearest-3 default probes (save a shareable report on request with `create_shared_report`) | 15 units |
| `domain_report` | Consolidated snapshot combining DNS, email authentication, HTTP/TLS, WHOIS/RDAP, and ASN ownership | 3 units |

### DNS Records, Health & Global Propagation

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `dns_lookup` | Look up all common DNS records (`A`, `AAAA`, `CNAME`, `MX`, `NS`, `TXT`, `SOA`, `CAA`) with RFC 8914 Extended DNS Errors and plain-English explanations | 2 units |
| `dns_record` | Query a single DNS record type (`A`, `AAAA`, `CNAME`, `MX`, `NS`, `TXT`, `SOA`, `CAA`, `PTR`, `SRV`, `DS`, `DNSKEY`, `HTTPS`) with RCODE, EDE, and timing | 2 units |
| `dns_propagation` | Check global DNS propagation across worldwide probes and public resolvers | 3 units |
| `reverse_dns` | Reverse DNS (`rDNS` / `PTR`) hostname lookup for an IPv4 or IPv6 address | 2 units |
| `dnssec` | Validate the DNSSEC chain of trust (`DS`, `DNSKEY`, `RRSIG`, `NSEC`/`NSEC3`) | 2 units |
| `dns_health` | Audit every authoritative nameserver: glue records, SOA serial sync, delegation consistency, RFC 8914 EDE, and timing | 2 units |
| `dns_blocklists` | Check a domain and its CNAME targets against 100+ daily-refreshed DNS filter and threat blocklists (AdGuard, Pi-hole, HaGeZi, OISD, URLHaus, Phishing Army, Steven Black, EasyPrivacy, CERT Polska) | 2 units |
| `dns_auth_vs_cache` | Compare authoritative nameserver answers against cached resolvers (Google, Cloudflare, Quad9) to spot stale TTLs | 3 units |
| `dns_speed` | Benchmark public DNS resolver latency (cached and uncached) across global probes | 3 units |
| `subdomains` | Discover live subdomains from Certificate Transparency logs and an 85-word prefix list, flagging dangling CNAME takeover risks | 4 units |
| `zone_precheck` | Pre-check DNS records and DNSSEC `DS`/`DNSKEY` readiness against proposed or current nameservers before cutover, with optional BIND/Azure zone file upload (`expected`, `current`, or `target` state) | 2 units |
| `zone_format` | Lint, validate, and format a BIND or Azure DNS zone file (raw text or base64 `.zone`/`.txt`/`.db`/`.gz`/`.zip`) | 1 unit |

### Email Authentication, Deliverability & Mail Servers

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `mx` | Look up Mail Exchange (`MX`) servers, verify `A`/`AAAA` resolution, and identify the email provider | 2 units |
| `spf` | Validate SPF (`TXT v=spf1`), expand nested `include`/`redirect` chains, and count toward the RFC 7208 10-DNS-lookup limit | 2 units |
| `dkim` | Look up DKIM selector `TXT`/`CNAME` keys, check RSA/Ed25519 key length and syntax | 2 units |
| `dmarc` | Inspect `_dmarc` TXT policy (`p=none`/`quarantine`/`reject`, `sp`, `pct`, `adkim`, `aspf`, `rua`, `ruf`) | 2 units |
| `bimi` | Validate `default._bimi` record, SVG Tiny PS logo URL, and VMC/CMC mark certificate | 2 units |
| `mta_sts` | Validate MTA-STS (`_mta-sts` TXT record and HTTPS policy file) for enforced SMTP TLS encryption | 2 units |
| `tls_rpt` | Validate SMTP TLS Reporting (`_smtp._tls` TLS-RPT) record for TLS delivery failure reports | 2 units |
| `dane` | Validate DANE `TLSA` records and compare against live mail server TLS certificates | 2 units |
| `smtp` | Connect to a domain's MX servers to test SMTP banner, `EHLO` capabilities, `STARTTLS` negotiation, and TLS certificate | 2 units |
| `blacklist` | Check an IP or domain against major spam blacklists and blocklists (`DNSBL`, `RBL`, Spamhaus, Barracuda, SURBL) | 4 units |
| `disposable_email` | Screen an email address (local part stripped) or domain against 112k+ daily-refreshed disposable email feeds, live burner MX rules, and trusted privacy-relay allowlists | 2 units |
| `email_headers` | Parse raw email headers (`Received` hops, `Authentication-Results`, SPF, DKIM, DMARC, ARC) | 1 unit |
| `bulk_sender` | Audit compliance with Gmail, Yahoo, and Microsoft Outlook bulk sender rules | 4 units |
| `email_score` | Overall 0 to 100 email authentication and deliverability score across SPF, DKIM, DMARC, MX, BIMI, MTA-STS, TLS-RPT, and blacklists | 4 units |
| `email_generators` | Generate copy-paste SPF, DMARC, DKIM, BIMI, and MTA-STS DNS records | 1 unit |
| `dmarc_reports` | Analyse DMARC aggregate (`RUA`) reports from pasted XML or base64 `.xml`, `.gz`, or `.zip` files | 1 unit |
| `tls_rpt_reports` | Analyse SMTP TLS-RPT (`RFC 8460`) aggregate reports from pasted JSON or base64 `.json`, `.json.gz`, `.gz`, or `.zip` files | 1 unit |

### Website, HTTP, Security Headers & Bot Verification

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `http` | Load a URL across global probes and inspect status codes, headers, TLS handshake, IPv4/IPv6 (`ipVersion`), and timing breakdown | 3 units |
| `redirects` | Trace full HTTP/HTTPS redirect chains, status codes, HSTS upgrades, and redirect loops | 2 units |
| `bulk_redirects` | Check redirect destinations and status codes for up to 25 URLs in one request | 8 units |
| `security_headers` | Grade HTTP security headers (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) | 2 units |
| `hostile_check` | Scan a URL for suspicious redirects, hidden iframes, injection payloads, or forced downloads | 2 units |
| `is_it_down` | Check whether a website is reachable or down across global probe locations | 3 units |
| `geoblock` | Detect regional blocking, WAF geo-rules, or country-specific HTTP responses across worldwide probes (with method, redirect, `Accept-Language`, IPv4/IPv6, and 6 User-Agent presets) | 3 units |
| `web_speed` | Measure global or specific-location HTTP/HTTPS phase timings (DNS, TCP, TLS, TTFB, transfer, redirects, CDN cache headers, `ipVersion` IPv4/IPv6) plus HTML compression and heaviest sampled assets | 3 units |
| `protocols` | Check HTTP/2, HTTP/3 (`QUIC`) verification, TLS 1.3, and live IPv6 reachability for a domain | 2 units |
| `tech_detect` | Identify CMS, frameworks, CDN/WAF, analytics, and server stack running on a website | 2 units |
| `web_bot_auth` | Validate a bot's RFC 9421 Web Bot Auth key directory (`/.well-known/http-message-signatures-directory`), Ed25519 JWKS keys, directory signatures, and cache headers | 2 units |
| `bot_operator` | Audit a verified bot operator domain against our vetted verified-bot directory and check the health of any RFC 9421 Web Bot Auth key directories its bots publish | 2 units |
| `user_agent` | Parse a User-Agent string or look up a known bot / AI crawler operator by name | 1 unit |
| `crawler_files` | Fetch and audit live `robots.txt`, XML sitemap references, and `llms.txt` on a site | 2 units |
| `robots_tester` | Validate, audit, and test `robots.txt` policies offline with RFC 9309 longest-match rules against search and AI crawlers | 1 unit |
| `security_txt` | Decode, validate, or generate an RFC 9116 `security.txt` file (including OpenPGP cleartext-signed files and IANA CSAF) offline | 1 unit |
| `sitemap` | Fetch and validate XML sitemaps and sitemap indexes, checking status codes and URL hygiene | 4 units |
| `meta_links` | Inspect HTML meta tags, Open Graph/Twitter cards, canonical tags, and broken links on a page | 2 units |
| `favicon` | Inspect website favicons (`<link rel="icon">`, `apple-touch-icon`, Web App Manifest icons, `/favicon.ico`) for Google Search eligibility, `robots.txt` crawlability, and pixel sizes | 2 units |

### SSL/TLS Certificates, Post-Quantum Cryptography & Fingerprints

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `tls` | Inspect live SSL/TLS certificate chain, protocol versions, post-quantum ML-KEM key exchange, cipher suites, OCSP/CRL, and expiry (with automatic regional failover) | 2 units |
| `pqc_readiness` | Audit Post-Quantum Cryptography (PQC) readiness: TLS 1.3 ML-KEM groups (`X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024`), ~1.5 KB ClientHello compatibility, IPv6/HTTP3 parity, MX STARTTLS + MTA-STS/DANE, and CycloneDX 1.6 CBOM | 2 units |
| `ct_logs` | Search Certificate Transparency (`CT`) logs for SSL/TLS certificates issued for a domain via our continuously updated CT index with automatic public mirror fallback | 2 units |
| `cert_decoder` | Decode a PEM X.509 SSL/TLS certificate, chain, or CSR (SANs, issuer, expiry, key size) | 1 unit |
| `ja4` | Decode `JA4` and `JA4+` fingerprints (`JA4` TLS, `JA4S`, `JA4H` HTTP, `JA4X` X.509, `JA4T` TCP, `JA4SSH`) | 1 unit |

### Global Network Probes, Latency & Connectivity

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `ping` | Measure ICMP echo latency, jitter, and packet loss from global probes (with IPv4/IPv6 `ipVersion` support) | 6 units |
| `tcp_ping` | Measure TCP SYN/ACK handshake latency to a host and port across global probes (with IPv4/IPv6 `ipVersion` support) | 3 units |
| `traceroute` | Trace network routing hops and per-hop latency from global probes | 6 units |
| `tcp_traceroute` | Trace TCP routing hops to a target port when ICMP is filtered | 6 units |
| `mtr` | Run combined ping and traceroute (`MTR`) loss and latency diagnostics across hops | 6 units |
| `port_check` | Test whether up to 10 TCP ports are open, closed, or filtered from global probes (with IPv4/IPv6 `ipVersion` support) | 3 units |
| `port_scan` | Check common service ports on an authorised host to verify firewall exposure | 10 units |
| `mtu` | Discover path MTU (`PMTU`) and detect fragmentation or MSS clamping issues | 6 units |

### BGP/ASN Routing, WHOIS/RDAP, GeoIP & Ownership

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `asn` | Look up BGP prefixes, RPKI ROA validity, upstreams, peers, and PeeringDB IXPs for an ASN, IP, or domain | 4 units |
| `whois` | Domain WHOIS and RDAP registration lookup (registrar, creation/expiry dates, EPP status, nameservers) | 2 units |
| `whois_ip` | IP address WHOIS and RDAP ownership (RIR allocation, CIDR netblock, organisation, abuse contact) | 2 units |
| `domain_age` | Check domain registration age, creation date, last update, and days until expiry | 2 units |
| `domain_available` | Check whether a domain name is available to register | 2 units |
| `geoip` | IPv4/IPv6 geolocation (country, region, city, coordinates, timezone, ASN/ISP) | 2 units |
| `reverse_ip` | Find reverse DNS (`PTR`) hostnames published for an IP address | 2 units |
| `bulk_ip` | Batch enrich up to 50 IPv4/IPv6 addresses at once with ASN, owner, CIDR, GeoIP country, and PTR | 8 units |
| `my_ip` | Return the caller's public IPv4/IPv6 address, ISP, ASN, and approximate location | 1 unit |

### Network Calculators & Decoders

| Tool | Description & Protocols | Cost |
| :--- | :--- | :--- |
| `subnet` | IPv4 and IPv6 CIDR subnet calculator (network, broadcast, usable host range, netmask, host count) | 1 unit |
| `ip_convert` | Convert IPv4/IPv6 between decimal, integer, hex, binary, compressed, expanded, and IPv4-mapped forms | 1 unit |
| `punycode` | Convert internationalised domain names (`IDN` / Unicode to `xn--` Punycode) and detect homograph look-alikes | 1 unit |
| `mac_vendor` | Look up MAC address hardware manufacturer (`IEEE OUI` / `MA-L` / `MA-M` / `MA-S`) and unicast/LAA flags | 1 unit |
| `mac_ipv6` | Convert a MAC address to its IPv6 `EUI-64` link-local (`fe80::`) address and back | 1 unit |
| `encoders` | Encode and decode Base64, Base64URL (`encode-base64url`), URL percent-encoding, and hex, or decode JWT headers/claims | 1 unit |
| `time_convert` | Convert Unix epoch timestamps (seconds/ms), ISO-8601/RFC 2822 dates, and DNS TTL durations | 1 unit |

### Meta, Reports & Discovery Tools

| Tool | Description | Cost |
| :--- | :--- | :--- |
| `list_probes` | Return available global probe locations (`id`, `city`, `country`, `continent`, `features`) using canonical `<iso2>-<city>` IDs for the `regions` parameter | 0 units |
| `verify_api_key` | Verify your Bearer API key and inspect daily/per-minute quota limits without spending units | 0 units |
| `get_shared_report` | Fetch a previously saved middle.network share link (`r=...` or full share URL) for replay or follow-up triage | 0 units |
| `create_shared_report` | Save a diagnostic as a shareable report link (`share.middle.network/<id>`) plus drift history, only when the user asks. Takes `tool` (for example `health_check`) and that tool's `input`. The only tool with `readOnlyHint: false` | Same as the underlying tool |
| `get_domain_drift` | Inspect historical domain health snapshots and configuration drift diffs | 0 units |
| `get_asn_parts` | Poll cached background RIPEstat enrichment parts (`history`, `visibility`) after an `asn` lookup | 0 units |
| `get_service_status` | Check live middle.network global probe fleet and upstream dependency health | 0 units |

## Built-In MCP Prompts (8)

| Prompt | Arguments | Workflow |
| :--- | :--- | :--- |
| `domain_health_check` | `domain`, `sections?` | Runs `health_check` across DNS, email auth, website HTTP/security headers, TLS, routing, and WHOIS with prioritized copy-paste fixes |
| `diagnose_email_deliverability` | `domain`, `selector?` | Runs `email_score`, `spf`, `dmarc`, `dkim`, `mx`, and `blacklist`, then outputs prioritized copy-paste DNS fixes |
| `audit_dns_migration` | `domain`, `nameservers?` | Runs `dns_lookup`, `dns_health`, `dnssec`, and `zone_precheck` before a nameserver cutover |
| `investigate_domain_ownership` | `domain` | Runs `whois`, `domain_age`, `ct_logs`, `subdomains`, `dns_lookup`, and `asn` for vendor due diligence or triage |
| `inspect_ip_network` | `ip` | Runs `asn`, `whois_ip`, `geoip`, `reverse_dns`, and `blacklist` to profile an IP address |
| `audit_subdomains` | `domain` | Runs `subdomains`, `ct_logs`, `dns_blocklists`, and `dns_lookup` to flag dangling CNAME takeovers and shadow IT |
| `pqc_launch_readiness` | `domain`, `port?` | Runs `pqc_readiness`, `tls`, `protocols`, and `dnssec` to verify ML-KEM hybrid TLS, ClientHello tolerance, MX STARTTLS, and CycloneDX 1.6 CBOM |
| `new_domain_launch_check` | `domain` | Runs `health_check`, `pqc_readiness`, `dns_blocklists`, `crawler_files`, `favicon`, and `web_speed` for a Go/No-Go launch audit |

## Built-In MCP Resources (4)

- `middle-network://catalog` - Full MCP tool catalog grouped by category with cost units and execution scope
- `middle-network://probes` - Live global probe locations (`<iso2>-<city>` IDs, country/continent selectors, and capabilities) for the `regions` parameter
- `middle-network://probe-features` - Dynamic probe capability availability matrix by location
- `middle-network://openapi` - Complete OpenAPI 3.2 specification for the middle.network API

## Registry Metadata

This repository hosts the canonical registry manifests for `https://mcp.middle.network/`:

- [`server.json`](./server.json) - [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=middle-dot-network) manifest (`io.github.middle-dot-network/mcp`)
- [`glama.json`](./glama.json) - [Glama MCP Connector](https://glama.ai/mcp/connectors/io.github.middle-dot-network/mcp) maintainer verification and live TDQS tracking

### Publishing to the Official MCP Registry

Organization owners can publish via the included GitHub Actions OIDC workflow (**Actions > Publish to Official MCP Registry > Run workflow** or by tagging `v1.4.1`), or locally with `mcp-publisher`:

```bash
mcp-publisher login github
mcp-publisher publish
```

## License

MIT - Copyright (c) 2026 Middle Enterprises Pty Ltd (ABN 88 633 909 412, Australia). See [LICENSE.md](./LICENSE.md).
