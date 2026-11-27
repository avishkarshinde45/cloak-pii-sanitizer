# cloak-pii-sanitizer
# Cloak – Local‑first PII Detection & Sanitization

## Overview
Cloak is a self‑contained, browser‑only utility that detects personal‑identifiable information (PII) in plain‑text content and sanitizes it according to three deterministic redaction modes. It runs entirely client‑side – open `index.html` in any modern browser, paste or upload text, and download the sanitized result. No server, no build step, no network traffic, and no external dependencies.

## How to Run
1. Download the repository (or copy the two files `index.html` and `README.md`).
2. Open `index.html` with a web browser (double‑click or *File → Open*).
3. Use the **Input** area to paste text, drag‑and‑drop a `.txt`/`.csv` file, or click **Load Sample Data**.
4. Choose a **Redaction Mode** – the preview updates instantly.
5. Optionally click **Record sanitization run** to store a metadata‑only audit entry.
6. Click **Download Sanitized File** to save the redacted output.

## Technology Stack
- **HTML5**, **CSS3**, **Vanilla JavaScript** (ES2021).
- No bundlers, transpilers, or third‑party libraries.
- All processing performed in the browser’s JavaScript engine.

## Architecture
The code is organised into nine logical sections (see comments in `index.html`):
1. **Application State & Configuration** – global `state` object.
2. **Input & File Handling** – textarea, File API, drag‑and‑drop, sample loader.
3. **Detection & Validation** – regex‑based candidate collection + validation functions (Luhn for cards, Verhoeff for Aadhaar, IPv4/IPv6 checks).
4. **Entity Normalization & Deduplication** – case‑folding, digit‑only keys, uppercase PAN.
5. **Redaction Engines** – Full mask, partial mask, stable pseudonymisation.
6. **Highlight & Comparison Rendering** – safe DOM construction (`<span>` with CSS classes).
7. **Audit History** – in‑memory list of metadata‑only entries.
8. **Export Functionality** – Blob + object URL, preserving original extension.
9. **Event Handling & Initialization** – UI wiring, debounced detection, reset logic.

## Supported Entity Types
| Entity | Description |
|---|---|
| **Email** | `local-part@domain.tld` – alphanumeric, `._%+-` allowed in local part. |
| **Phone** | International or Indian numbers, optional `+`/`00` prefix, spaces, hyphens, parentheses. |
| **IPv4** | Four decimal octets, each 0‑255. |
| **IPv6** | Full or compressed notation, validated by `isValidIPv6`. |
| **PAN** | Indian Permanent Account Number – `AAAAA9999A` (case‑insensitive). |
| **Aadhaar** | 12‑digit Indian UID – spaces/hyphens allowed, verified with Verhoeff checksum. |
| **Credit Card** | 13‑19 digit numbers, optional separators, validated with Luhn checksum. |

## Detection & Validation Rules
- **Email** – simple RFC‑ish regex with word boundaries.
- **Phone** – length filter (10‑13 digits after stripping non‑digits) and pattern heuristics; candidates that also satisfy Aadhaar or card validation are rejected.
- **IPv4** – octet range check (`0‑255`).
- **IPv6** – split on `::`, ensure each part matches up to four hex digits, total groups ≤ 8.
- **PAN** – exact 10‑character format, case‑folded for comparison.
- **Aadhaar** – strip spaces/hyphens → 12 digits, run Verhoeff; both valid and invalid examples are shown in the sample.
- **Credit Card** – strip separators → digits, length 13‑19, run Luhn. Invalid Luhn numbers are ignored.
- **Overlap Resolution** – after gathering all candidates, a sweep‑line algorithm keeps the longest *validated* match when spans intersect, giving precedence to more specific entities (e.g., a verified Aadhaar over a generic phone number).

## Luhn (Mod‑10) Implementation
```js
function luhnValidate(num) {
  let sum = 0, alt = false;
  for (let i = num.length - 1; i >= 0; i--) {
    let n = parseInt(num[i], 10);
    if (alt) { n *= 2; if (n > 9) n -= 9; }
    sum += n; alt = !alt;
  }
  return sum % 10 === 0;
}
```
The algorithm validates checksum plausibility, not card authenticity.

## Verhoeff Implementation
The implementation follows the standard multiplication (`mul`), permutation (`perm`) and inverse (`inv`) tables. It operates on the digit string after removing spaces/hyphens.

```js
function verhoeffValidate(num) { /* … see source … */ }