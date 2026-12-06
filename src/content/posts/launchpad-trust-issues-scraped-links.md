---
title: "Trust issues: how scraped links exposed my AI job bot to phishing, XSS and SSRF"
description: "Three security holes I found in LaunchPAD, my job-search agent: a look-alike link that could have taken my Seek password, an XSS link waiting in my dashboard, and SSRF. All three came from one bad assumption."
pubDate: 2026-12-06
tags: ["ai-security", "web-security", "vibe-coding"]
draft: true
---

[LaunchPAD](https://github.com/su-satoshi/LaunchPAD) is my job-search automation project. It scrapes job boards, careers pages and forum threads, saves what it finds to a dashboard, and can auto-apply through a browser agent that is signed in to my job portal accounts. Claude and ChatGPT wrote most of the code. I designed it, directed the work, and reviewed what came back for security problems.

During one of those reviews I found three holes. At first they looked like three separate bugs. They turned out to have the same root cause: **the app trusted the links it scraped.**

## The setup: every scraped link is someone else's input

A scraper's whole job is to bring home URLs that other people wrote. Anyone can post a job ad, a Reddit comment or a careers page, and some of those people would love a bot to visit their page instead of the real one.

That makes every scraped link untrusted user input, exactly like text typed into a form. LaunchPAD didn't treat it that way, and that showed up in three places.

## Hole #1: "Looks like Seek to me"

Auto-apply needs to know which job portal it's on, so it can pick the right saved login. The check boiled down to this:

```python
# Vulnerable: is the text "seek.com.au" anywhere in the URL?
if "seek.com.au" in url:
    portal = "seek"
```

That matches the real Seek. It also matches these:

```text
https://evil.example/seek.com.au/login
https://evil.example/login?next=seek.com.au
```

Both of those pages live on `evil.example`. The words "seek.com.au" only appear in the path or the query string. But the substring check is happy, so the agent decides it's on Seek and fills in my real Seek password on the attacker's login page.

It's ordinary credential phishing. The difference is that the victim is a bot, and a bot never gets the "hmm, this URL looks off" feeling.

**The fix:** stop searching the URL as text. Parse it, take the real hostname, and compare that against the portal's domains.

```python
def host_matches(url: str, domains: Iterable[str]) -> bool:
    """True if the URL's host is one of `domains` or a subdomain of one (no substring tricks)."""
    host = hostname(url)
    return bool(host) and any(host == d or host.endswith("." + d) for d in domains)
```

The `"." + d` part matters. Without the dot, `notseek.com.au` would pass as a subdomain of `seek.com.au`. With it, only the real domain (`seek.com.au`) and its actual subdomains (`www.seek.com.au`, `login.seek.com.au`) count.

## Hole #2: the link that bites when you click it

Not every URL points to a web page. A `javascript:` URL runs script when you click it, and a `data:` URL can carry an entire HTML page inside itself.

So picture a scraped job whose "apply" link is:

```text
javascript:alert(document.domain)
```

LaunchPAD would save it to the database and show it in my dashboard as a normal link. When I clicked it, the script would run inside the dashboard page, with access to everything the dashboard can see and do. That's **stored XSS**: the payload is stored first and fires later, when a real user opens the page. The signed-in browser agent could also have been sent to one of these links.

**The fix:** an allowlist, not a blocklist. Trying to list every dangerous scheme is a losing game, so the app now accepts only plain `http` and `https` URLs that have a host, and rejects anything with line breaks, tabs, null bytes or a silly length.

```python
def safe_http_url(url: Any) -> str | None:
    """Return the URL if it's a plain http(s) URL with a host, else None."""
    if not isinstance(url, str):
        return None
    url = url.strip()
    if not url or len(url) > 2048 or any(c in url for c in "\r\n\t\x00"):
        return None
    try:
        parts = urlsplit(url)
    except ValueError:
        return None
    if parts.scheme.lower() not in ("http", "https") or not parts.hostname:
        return None
    return url
```

Scraped jobs go through this filter before they're saved, so a bad link never reaches the dashboard in the first place.

### Why I didn't call it RCE

When I first thought about this bug, I called it remote code execution. "Attacker's code runs" sounds like RCE, right?

It isn't. RCE means the attacker gets code running on the system you're attacking, which here would be my server. In this bug the code runs in my browser, inside the dashboard page. That's XSS. It's still serious, but the impact is different and so is the fix.

The name matters. Someone with a security background who reads "RCE" expects a shell on the server. If the details don't back that up, they stop trusting the rest of the write-up.

## Hole #3: my server, the helpful doorman

Some LaunchPAD features fetch a URL from the backend, for example to check that a job page is still live. Now imagine the scraped link is one of these:

```text
http://localhost:8000/
http://192.168.1.1/
http://169.254.169.254/latest/meta-data/
```

The first is a service on the same machine, the second is a router on a home network, and the third is the address where cloud servers publish their own metadata, sometimes including credentials. An attacker on the internet can't reach any of them. My backend can, and it would happily request them on the attacker's behalf. That's **SSRF** (server-side request forgery).

**The fix:** before fetching anything, resolve the hostname and only continue if *every* IP address it points to is public.

```python
def _ip_is_public(ip: str) -> bool:
    try:
        addr = ipaddress.ip_address(ip)
    except ValueError:
        return False
    if isinstance(addr, ipaddress.IPv6Address) and addr.ipv4_mapped:
        addr = addr.ipv4_mapped
    return not (addr.is_private or addr.is_loopback or addr.is_link_local or addr.is_multicast
                or addr.is_reserved or addr.is_unspecified)
```

A few details that are easy to miss:

- **Names like `localhost`, `*.local` and `*.internal` are refused** before any DNS lookup.
- **IPv4-mapped IPv6 addresses are unwrapped.** `::ffff:127.0.0.1` is just localhost wearing a disguise.
- **The final URL is checked too.** A public URL can redirect to an internal one, so if the request ends up somewhere private, the app throws the response away.

Two gaps I know about, both on my list:

- **Redirects are checked late.** The HTTP client follows redirects by itself, so by the time the final URL is checked, the request to it has already gone out. The app never uses what comes back, but the internal address still got a visit. The proper fix is to follow redirects one hop at a time and check each one before going there.
- **DNS can change its answer.** The app checks the DNS answer, then the HTTP client looks the name up again when it connects. A hostile DNS server could give a public IP the first time and a private one the second (this is called DNS rebinding). Closing that means connecting to the exact IP that was checked.

## The test that keeps it fixed

A fix without a test tends to quietly come undone the next time an AI model "tidies up" the code. So there's a test that feeds the look-alike links straight in:

```python
def test_portal_detection_uses_real_hostname():
    assert _detect_portal("https://www.seek.com.au/job/123") == "seek"
    assert _detect_portal("https://au.indeed.com/viewjob?jk=1") == "indeed"
    assert _detect_portal("https://evil.example/seek.com.au/login") == "generic"
    assert not _on_portal("https://evil.example/login?next=seek.com.au", "seek")
    assert _on_portal("https://login.seek.com.au/", "seek")
```

I also wrote the three risks into a comment at the top of `agent/utils.py`, so whoever edits that file next, human or AI, knows why those checks are there before deleting them.

## What I'm taking away

- **Scraped data is user input.** If a stranger can write it, treat it like a form field.
- **Parse, don't search.** Compare real hostnames. Never check whether a URL *contains* a domain.
- **Allowlist what's allowed** (`http`, `https`) instead of trying to block every bad scheme.
- **Check where the server is about to connect,** including after redirects.
- **Use the right name for the bug.** XSS, SSRF and RCE are different problems with different fixes.

None of these bugs is new. They're the same mistakes I wrote about in [vibe-coded and vulnerable](/forklore/posts/vibe-coded-vulnerabilities/), and this time they were in my own project. The AI wrote code that worked. It never asked who else gets to write the links it was trusting. That question was my job.
