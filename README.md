# 🔑 Keybox Validator

A **100% client-side** web tool to vet an Android `keybox.xml` (TrickyStore-style)
against the checks that began failing in late 2026, before you waste time flashing it.

**Live tool:** https://iamjosephmj.github.io/keybox-validator/

## Why

Since Google's late-2026 Play Integrity enforcement change, many rented/shared
"strong" keyboxes return only `MEETS_BASIC_INTEGRITY` even when the chain is valid
and not revoked. Research into the certificate chains revealed the cause:
**RKP provisioning metadata** (CBOR, extension `1.3.6.1.4.1.11129.2.1.30`) embedded
in the leaf certificate records which OEM device the chain was harvested from, and
whether that provisioning session is `APPROVED`. Google's server-side check now
validates this — chains harvested from non-Pixel devices with `NOT_APPROVED`
sessions fail regardless of local configuration.

## What it checks

| # | Check | Failure mode |
|---|-------|--------------|
| 1 | Certificate chain validity window | rented keyboxes expire in ~2 weeks |
| 2 | Serials vs Google's [attestation revocation list](https://android.googleapis.com/attestation/status) | `KEY_COMPROMISE` mass revocations |
| 3 | KeyDescription attestation extension (2.1.17) | malformed chains |
| 4 | RKP provisioning metadata (2.1.30) | harvested-from-wrong-OEM + `NOT_APPROVED` → **BASIC only** |

## Privacy

**Everything runs in your browser.** The keybox contains private keys — this tool
never uploads them anywhere. The only network request is the same-origin fetch of
the revocation-list mirror (`status.json`), refreshed daily by a GitHub Action.

## Usage

1. Open the live page
2. Paste or drop your `keybox.xml`
3. Read the four checks + verdict

Drop `NOT_APPROVED` + OEM-mismatched keyboxes — they will not pass
DEVICE/STRONG integrity no matter what module configuration you use.

## Technical notes

- Parsing is a minimal hand-written DER walker (~100 lines) + a CBOR text-string
  scan — no dependencies, no build step. Milliseconds for a typical keybox.
- DER INTEGER serials are compared to Google's revocation entries after stripping
  the sign-padding `00` byte.
- The metadata check decodes CBOR text strings; a production-grade decoder would
  parse the full map structure — the string scan is sufficient to identify
  harvest-OEM and approval status.

## Related research

- AOSP: [Key and ID attestation](https://source.android.com/docs/security/features/keystore/attestation)
- Google: [Play Integrity API](https://developer.android.com/google/play/integrity/overview)
- Quarkslab: [Bypassing Android Hardware Attestation](https://blog.quarkslab.com/bypassing-android-hardware-attestation.html)

## License

MIT
