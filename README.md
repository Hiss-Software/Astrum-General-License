# Astrum General License v1.0 (AGL-1.0)

A free, permissive software license built for the real world: use, modify,
fork, sell — no source-disclosure requirements, no revenue sharing, no
copyleft. In exchange, it asks for three simple things: attribution,
visible credit, and honest naming.

**Copyright (c) 2026 [Hiss-Software](https://github.com/Hiss-Software)**
**Latest version:** [AGL-1.0](https://github.com/Hiss-Software/Astrum-General-License/releases/tag/agl-1.0)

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
- **Proportional requirements.** Attribution (Section 3) and visible credit (Section 4) apply only when a product contains a *Substantial Portion* — the whole Software, more than 5% of its source code, or any source file or functional module with executable code. Small snippets are free to use.
- **Library-friendly.** If the Software is a Library used inside a host product, a credit in the documentation, NOTICE file, or "About" screen is enough (Section 4).
- **SaaS-safe.** Serving the Software over a network without distributing copies requires no visible credit (Section 4).
- **No patent trap.** The license grants no patent license and no trademark rights of any kind (Section 1).

## Succession

If the original project goes silent — no public commits or releases for **24 consecutive months** — the maintainer of the most active fork (most commits in the last 90 days, at least one commit) may declare their fork the official successor by a notice in its README (Section 6).

The Successor may use the original project's name as the official continuation, but does **not** receive copyright, trademarks, or rights of the original author. The original author can retake successorship at any time by resuming maintenance (Section 6).

## How to apply this license to your project

1. Copy the full text of [`LICENSE`](LICENSE) into your project root.
2. Replace the copyright line with your own name/organization and year:
   `Copyright (c) 2026 <Your Name>`
3. In your `README.md`, add:

   ```
   License: Astrum General License v1.0 (AGL-1.0)
   SPDX-License-Identifier: LicenseRef-AGL-1.0
   ```

4. In package metadata (`package.json`, `pyproject.toml`, `Cargo.toml`, etc.), set the license identifier to `LicenseRef-AGL-1.0`.

> AGL is a custom license and is not part of the official SPDX list, so `LicenseRef-AGL-1.0` is the correct form for machine-readable metadata.

## Contributing

By submitting a contribution to a project under AGL, you license it to the copyright holder and all recipients under the same terms. You retain copyright to your contribution unless agreed otherwise in writing (Section 7).

## Versioning

Software distributed under a given version of AGL stays under that version. Recipients are never forced to adopt newer versions, and future versions cannot apply retroactively (Section 8).

## Warranty

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND. The author or copyright holder is not liable for any claims or damages arising from the use of the Software (Section 9).

## Governing law

AGL-1.0 is governed by the laws of the Russian Federation; disputes are resolved in the court at the location of the original copyright holder (Section 10).

---

*Read the full legal text in [LICENSE](LICENSE) before distributing software under this license. This README is a friendly summary, not legal advice.*
