---
description: "xrdp v0.10.6.1 full 12-phase audit: 4 confirmed findings (2 corresponding to already-fixed upstream CVEs, 1 as CVE-2026-69170) with validated fixes."
layout: project
permalink: /projects/xrdp/
title: xrdp v0.10.6.1
eyebrow: Project 04
short_name: xrdp
lede: Full 12-phase defensive source audit of the xrdp RDP server, producing four validation-backed findings.
---

**Full 12-phase defensive source audit of the xrdp RDP server, producing
four confirmed, validation-backed findings and validated fixes.**

| Field | Value |
| --- | --- |
| Version audited | v0.10.6.1 @ `80c52879fead585d6347df5b3c587718adf8f5a5` |
| Status | Full 12-phase audit complete; CLIPRDR advisory drafted (**CVE-2026-69170**) |
| Confirmed findings | 4 (2 already fixed upstream, 1 as CVE-2026-69170, 1 new) |
| Vendor report | [GHSA-jvvw-v2q8-8x72](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-jvvw-v2q8-8x72) drafted (CVE assigned); remaining reports prepared |

## Scope

The complete network data path: transport → channel protocol → chansrv
protocol modules (sound/rdpsnd_rec, clipboard, audio-input, dynamic virtual
channels), across the listener, per-connection child, and per-session
helper.

## Findings

| ID | Component | Finding | Reachability | Upstream status |
| --- | --- | --- | --- | --- |
| XRDP-001 | chansrv/rdpsnd_rec | Unbounded capture-formats parse (OOB read) | session-user | **Fixed** (`de20a7e4`; CVE-2026-79928 family) |
| XRDP-002 | chansrv/rdpsnd_rec | Unchecked memcpy from client packet + unbounded FIFO | session-user | **Fixed** (CVE-2026-79936/-81169 family) |
| XRDP-007 | chansrv/cliprdr | File-contents request size drives direct allocation | session-user | Not fixed |
| GHSA-jvvw-v2q8-8x72 | chansrv/cliprdr | Out-of-Bounds Read in xrdp-chansrv Clipboard Format List and Capabilities Processing — client-supplied length fields trusted instead of received data | session-user | **Fixed** (0.10.7; **CVE-2026-69170**, Moderate 5.4) |

## Verification highlights

- Confirmed findings are backed by mechanical reproducers (ASan primary).
- Baseline unit suite green (213/213) before any audit work and after every
  patch; 0 compiler warnings.
- Research hardening patch (4 files) validated with functional sanity
  tests proving no legitimate behavior regressed; tree restored to pristine
  and re-verified (Phase 10).
- Impact honestly bounded: per-connection or per-session scope; no
  cross-session or pre-auth RCE identified.

## Upstream status

The rdpsnd_rec family corresponds to already-fixed upstream CVEs (the
removal fix was re-applied and validated during this research). The other
five findings are new and still present upstream at audit time; the
hardening patch is planned as an upstream PR if maintainers respond.

## Details in the repository

[projects/04-xrdp](https://github.com/{{ site.github_username }}/Security-Researches/tree/main/projects/04-xrdp)
·
[Finding reports](https://github.com/{{ site.github_username }}/Security-Researches/tree/main/findings/reports)
