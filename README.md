# Astrum General License v1.2 (AGL-1.2)

A free, permissive software license built for the real world: use, modify,
fork, sell — no source-disclosure requirements, no revenue sharing, no
copyleft. In exchange, it asks for three simple things: attribution,
visible credit, and honest naming.

**Copyright (c) 2026 [Hiss-Software](https://github.com/Hiss-Software)**
**Latest version:** [AGL-1.2](https://github.com/Hiss-Software/Astrum-General-License/releases/tag/agl-1.2)

---

## TL;DR — What you can and cannot do

| ✅ Allowed | ❌ Required | 🚫 Forbidden |
|---|---|---|
| Commercial use | Copyright notice in source code | Claiming your product is the original |
| Private modifications | NOTICE file for binaries | Implying the author endorses your product |
| Distribution & selling | Visible credit in end-user products | |
| Sublicensing | Link to the original repository | |
| Closed-source derivatives | Honest, distinguishable naming | |

Full legal text: see [LICENSE](LICENSE).

## What makes AGL different

- **True freedom of derivatives.** Your forks and products built on the Software are yours. No obligation to open-source anything, no revenue sharing (Section 2).
- **Proportional requirements.** Attribution (Section 3) and visible credit (Section 4) apply only when a product contains a *Substantial Portion* — the whole Software, or any part of it that is more than trivial (a source file, a functional module, or a set of files/modules with executable code). Small snippets are free to use. Portion size is assessed by function and significance, not by a fixed percentage of lines of code.
- **Library-friendly.** If the Software is a Library used inside a host product, a credit in the documentation, NOTICE file, list of used components, or "About" screen is enough (Section 4).
- **SaaS-safe.** Serving the Software over a network without distributing copies requires no visible credit (Section 4).
- **Dead-repo-safe.** If the original repository becomes unavailable, the link in your attribution may point to the current official address maintained by the copyright holder or the Successor (Section 3).
- **No patent trap.** The license grants no patent license and no trademark rights of any kind, except as expressly provided for the Successor (Section 1).

## Succession

If the original project goes silent — no public commits or releases for **24 consecutive months** — any maintainer of a publicly available fork may declare their fork the official successor by a notice in its README (Section 6).

If several forks declare successorship, **the fork whose declaration appeared first prevails**; if that fork later withdraws or disappears, the next earlier valid declaration takes over.

The Successor may use the original project's name as the official continuation, but does **not** receive copyright, trademarks, or rights of the original author. The original author can retake successorship at any time by resuming maintenance or publishing a public notice; upon retaking, forks that had declared successorship must remove the original project's name from their product name within **90 days**, unless the author agrees otherwise (Section 6).

## How to apply this license to your project

1. Copy the full text of [`LICENSE`](LICENSE) into your project root.
2. Replace the copyright line with your own name/organization and year:
   `Copyright (c) 2026 <Your Name>`
3. In your `README.md`, add:

   ```
   License: Astrum General License v1.2 (AGL-1.2)
   SPDX-License-Identifier: LicenseRef-AGL-1.2
   ```

4. In package metadata (`package.json`, `pyproject.toml`, `Cargo.toml`, etc.), set the license identifier to `LicenseRef-AGL-1.2`.

> AGL is a custom license and is not part of the official SPDX list, so `LicenseRef-AGL-1.2` is the correct form for machine-readable metadata.

## Contributing

By submitting a contribution to a project under AGL, you license it to the copyright holder and all recipients under the same terms. You retain copyright to your contribution unless agreed otherwise in writing.

You also grant the copyright holder a perpetual, worldwide, irrevocable right to distribute and sublicense your contribution — including as part of releases under any future version of AGL or under any other license the copyright holder chooses. This lets a project relicense (for example, to AGL-2.0) without collecting fresh agreements from every past contributor, while your copyright itself stays yours (Section 7).

## Versioning

Software distributed under a given version of AGL stays under that version. Recipients are never forced to adopt newer versions, and future versions cannot apply retroactively (Section 8).

## Warranty

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND. The author or copyright holder is not liable for any claims or damages arising from the use of the Software (Section 9).

## Governing law

AGL-1.2 is governed by the laws of the Russian Federation; disputes are resolved in the court at the location of the original copyright holder (Section 10).

---

*Read the full legal text in [LICENSE](LICENSE) before distributing software under this license. This README is a friendly summary, not legal advice.*
