---
title: "An exit code isn't an answer"
image: /assets/img/social/post-exit-code.png
description: My email alignment checker was built to never publish a failed DNS lookup as a missing record. An AI peer review showed me it still would, because dig exits 0 when the resolver fails.
date: 2026-12-09
principles: [Automation must reduce risk, Testing comes before trust]
---

The most important rule in my [email alignment checker](/projects/email-alignment-checker/) is that a resolver error is not a missing record. If a DNS lookup fails, the checker is supposed to say "I couldn't check" and publish nothing, instead of telling everyone my domain has no DMARC policy. I wrote that rule up as the main lesson of the case study, and since spring it had a hole in it that I didn't know about.

## The rule as I built it

The checker is a scheduled GitHub Actions workflow that looks up the MX, SPF, DMARC, and DKIM records for `jacksonasmith.com` every six hours and publishes a status badge when they change. Until last week, each lookup was a line of bash like this:

```bash
if MX_RAW=$(dig +short +time=5 +tries=3 MX "$DOMAIN"); then
  # use the answer
else
  QUERY_ERROR=true
fi
```

If `dig` failed, the run was marked as a query error and the badge was left alone. I tested it with timeouts, and it did what I expected.

## What the review found

On December 3, I asked Claude to act as an engineering peer and tell me whether this was a useful tool for anyone besides me. Along with reading the script, it ran `dig` against `dnssec-failed.org`, a domain whose DNSSEC signatures are broken on purpose so that validating resolvers return `SERVFAIL`. The response status was `SERVFAIL`, the output was empty, and the exit code was 0.

`dig` exits 0 whenever it gets a reply from the resolver, and a `SERVFAIL` is a reply. The exit code tells you that `dig` talked to something, but it doesn't tell you whether you got an answer, and `+short` throws away the status line that would have. So the only failures my safeguard caught were timeouts. A broken resolver or a DNSSEC failure would have come back as empty output, which the workflow read as "no record", and it would have published a missing DMARC policy for a domain that has one. That's the exact failure the rule existed to prevent.

The same review found a second problem in the SPF check. Any SPF record ending in an `all` mechanism passed, including `+all`, which authorizes every server on the internet to send mail as your domain, and `?all`, which says nothing either way. A domain with one of those would have gotten a green check for a record that protects nothing. The pattern also matched `all` inside a hostname, so an include for a domain with "all" in its name could look like a policy.

## The fix

The checks now live in a Python script that uses only the standard library and `dig`. It drops `+short`, reads the status from the response header, and treats only `NOERROR` and `NXDOMAIN` as answers. Anything else, including `SERVFAIL` and `REFUSED`, is a query error, and that now covers DKIM lookups too. I re-ran it against `dnssec-failed.org`, and every lookup came back as a query error with nothing published. `+all` and `?all` fail, and so do duplicate SPF or DMARC records.

While I was in there, I added the checks I'd been putting off. The SPF check follows every `include:` and `redirect=` and fails past the 10-lookup limit receivers enforce, and the DMARC check warns when the subdomain policies (`sp=` and `np=`) are weaker than the main one. There are 32 unit tests, which run in CI whenever the script changes, and the run now fails after publishing when the score drops, so I get an email instead of a regression sitting on a badge. The domain comes from a repository variable, so anyone can fork it for their own.

## Why it never fired

Neither bug ever published a wrong status. The badge hasn't changed since June, because my resolver never returned a `SERVFAIL` during a run and my SPF record ends in `~all`. That was luck, not design, and the case study I'd published said this couldn't happen. I've [updated it](/projects/email-alignment-checker/) to say when it became true.

## What made this review useful

A few weeks ago I wrote about an [AI architecture review of gh-baseline](/writing/2026/checks-that-parsed-their-own-evidence/) that couldn't read the source, so my job was sorting the right ten percent from the rest. This review was different because it came with a reproduction. A finding you can rerun yourself in one command doesn't need much judgment to accept, and I could see the bug before deciding what to do about it.

The decisions were still mine. The review's plan for making it more useful included packaging it as an action for the GitHub Marketplace, and I decided a tool for me and anyone who wants to fork it was enough. I also left out SPF's void lookup limit for now, because it wouldn't change anything for my domain.

The lesson I'm taking from it is about any automation that shells out to another tool. When a command succeeds, check what it's reporting success at. `dig` was right about the thing it measures, and I'd assumed it was measuring something else.

The checker is at [github.com/jackson-asmith/email-alignment-checker](https://github.com/jackson-asmith/email-alignment-checker), with instructions for forking it to monitor your own domain.
