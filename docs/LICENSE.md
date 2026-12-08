# License

## Status: no repository-wide license has been selected yet

This file documents the **actual** licensing state of the project, verified against the
repository contents. It does not grant rights beyond what the manifests below declare.

---

## What exists today

| Location | License field | Value |
|---|---|---|
| Repository root (`README.md`, root `package.json`) | *none* | No `LICENSE` file exists at the repository root; the root manifest has no `license` field |
| `apps/server/package.json` | `license` | `"ISC"` |
| `apps/web/package.json` | *none* | No `license` field (private package) |
| `docs/` | *none* | Covered only by whatever applies to the repository as a whole |

Notes:

- `"ISC"` in `apps/server/package.json` is the default value written by `npm init` —
  it may not reflect a deliberate choice by the copyright holder. It has **not** been
  confirmed as the intended license for the project as a whole.
- Both app packages are marked `"private": true`, so they are not published to npm;
  the license field there is informational.
- No third-party license obligations were identified beyond normal dependency
  compliance (see below).

---

## Why no full license text is included here

Deliberately **not** shipping an invented or assumed open-source license:

> Never claim an existing open-source license without confirmation from the
> copyright holder.

Adding a root `LICENSE` file with full legal text is a one-line decision for the
project owner, but it determines the rights of every commercial buyer, marketplace
submitter, and downstream user — so it must be an explicit choice, not a documentation
guess.

---

## What the owner should decide before distribution

Before commercial distribution or marketplace submission, choose **one** of:

1. **Proprietary / source-available** — all rights reserved; buyers receive a
   license grant under a separate agreement. Suitable for selling the platform as a
   commercial product. *(Recommended if the goal is marketplace sale — pair this file
   with your EULA.)*
2. **Permissive open source** — MIT or ISC (consistent with the existing `ISC`
   field in `apps/server/package.json`): grants broad reuse rights.
3. **Copyleft** — GPL-3.0: derivative works must be distributed under the same terms.

### To adopt ISC (aligning with `apps/server/package.json`)

Create a root `LICENSE` file containing the standard ISC text with your copyright line:

```
Copyright (c) <year> <copyright holder>

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

Then also add `"license": "ISC"` to `apps/web/package.json` and the root
`package.json` so all manifests agree, and link `LICENSE` from the root `README.md`.

---

## Third-party dependencies

Dependencies are installed from npm under their own licenses (MIT, Apache-2.0, ISC,
BSD, etc.). To review them after `npm install`:

```bash
npm query license   # summary of licenses in the workspace tree
npx license-checker --summary   # alternative, if installed
```

Notable runtime dependencies and their licenses (verify current values with the command
above, as versions change):

| Package | Typical license |
|---|---|
| `next`, `react`, `react-dom` | MIT |
| `express`, `helmet`, `cors`, `morgan` | MIT |
| `mongodb` | Apache-2.0 |
| `better-auth` | MIT |
| `stripe` | MIT |
| `jose` | MIT |

Redistributing the source (rather than using it internally) requires complying with
these dependency licenses as well — including their notice requirements.

---

## Summary

- **Current effective state:** no explicit license → default copyright (all rights
  reserved by the author) for the unlicensed parts, with `ISC` declared only in the
  server manifest.
- **Action required:** the copyright holder must confirm a license and add a root
  `LICENSE` file before public marketplace distribution.
- This documentation package does not and cannot change that status.
