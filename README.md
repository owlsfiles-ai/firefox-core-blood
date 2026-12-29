# firefox-core-blood

Clean-room **browser-core seed** written from scratch in Blood (pre-alpha 0.0.26, anomalyco/blood), inspired by
Firefox architecture. This is **not** Firefox, is not affiliated with
Mozilla, and is **not a full browser**: no JavaScript engine, no TLS, no
networking, no CSS layout or paint. It is the testable core a browser is
built around, started honestly at version 0.1.0.

Developed by an AI agent (حُميد, assistant to Hamza) with human review.

## Download

- Release: https://github.com/owlsfiles-ai/firefox-core-blood/releases/tag/v0.1.0
- Direct: https://github.com/owlsfiles-ai/firefox-core-blood/releases/download/v0.1.0/firefox-core-blood-linux-x86_64.tar.gz

## What works today

- **URL policy**: http/https allowlist only; `javascript:`, `data:`, `file:`
  rejected; credentials in URLs rejected; control/bidi/zero-width/backslash
  rejected; private/loopback hosts rejected including numeric IP spellings
  (`127.1`, `2130706433`, `0x7f.0.0.1`); default ports and dot-segments
  normalized; non-ASCII hosts must use visible punycode.
- **HTML extraction**: reader-mode text and title; `script`, `style`, `svg`,
  `math`, `iframe`, `form` and friends never become text; entities decoded
  before link scheme checks, so `javas&#x09;cript:` is blocked.
- **Links**: relative and protocol-relative resolution against a base URL,
  first `href` wins, blocked links reported instead of dropped silently.
- **Session history**: back/forward with forward-truncation on new navigation.
- **Tracking protection**: known tracking parameters (`utm_*`, `fbclid`,
  `gclid`, …) stripped and reported, never silently.

## Usage

```
firefox-core-blood url https://example.com/a?utm_source=x&id=7
firefox-core-blood render samples/page.html
firefox-core-blood links samples/page.html https://example.com/start
```

## Build and test

```
blood test   # 8 tests, Blood 0.0.26 pinned
blood run -- url https://example.com/
```

Blood is early pre-alpha with no backward compatibility before 1.0;
its ownership checker has known gaps. Do not use in production.

## Roadmap (in order, no skipped stages)

1. WHATWG URL/HTML conformance test vectors, differential testing against
   the other three sibling cores so parsers cannot disagree on a host.
2. HTTP fetch with redirect re-validation per hop and DNS pinning (SSRF),
   then TLS via a vetted library — never hand-rolled crypto.
3. DOM tree, CSS cascade subset, text layout, then a real window.
4. JavaScript only via an existing engine with process isolation.

## License

MPL-2.0 — chosen to match the Firefox lineage: file-level copyleft keeps improvements to these files open while allowing combination with other code, exactly as Firefox itself is licensed.

## v0.2.0 — working text browser (tested live 2026-12-29)

Standing on the shoulders of giants: curl (TLS/OpenSSL) fetch, node (V8) JS — declared dependency. Our code owns URL policy,
extraction, links, history and the shell.

    firefox-core-blood browse https://example.com   # real fetch, title, text, numbered links, inline scripts
    firefox-core-blood js 'console.log(6*7)'

Verified live: `browse https://example.com` and an Arabic Wikipedia page
(Rust), unit tests green. Honest limits: no CSS layout, images, window,
cookies, or DOM API for page scripts yet — not a full Firefox/Chromium.

Download: https://github.com/owlsfiles-ai/firefox-core-blood/releases/download/v0.2.0/firefox-core-blood-linux-x86_64.tar.gz
Licence: MPL-2.0. Not affiliated with Mozilla or Google.
