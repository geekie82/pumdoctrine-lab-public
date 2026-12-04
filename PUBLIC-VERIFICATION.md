# Public verification

You do not have to believe any claim in this repository. This page lets you check one.

## What is published, and what it proves

| File | What it is |
|---|---|
| `sample-receipt.json` | a receipt produced by the system's signing key — **demonstration material from the pre-fork record** |
| `tampered-receipt.json` | the same receipt with one character changed, so a failure can be watched |
| `public-key.pem` | the public half of the signing key |
| `verify_receipt.py` | standalone receipt verifier (`pip install cryptography`) |
| `verify.sh` | verifier using only OpenSSL — no Python, no libraries |
| `prove_it.py` | a second, independent implementation that must agree with `verify.sh` |
| `PUBLIC-MANIFEST.json` / `.sig` | the signed list of every published evidence file |
| `verify-online.sh` | fetches the packet from https://pumdoctrine.com and runs it |

**The sample receipt demonstrates the mechanism; it is not evidence about pumdoctrine-lab's live
record.** It comes from the pre-fork doctrine record (`scope: public-sample`). It is kept because it
is what makes the verifier checkable in 30 seconds.

**Live status files are not signed.** `status.html`, `ci-receipt.json` and `witness-cosig.json`
change on every verification or witness update. They are deliberately **excluded** from the signed
manifest so a routine update can never invalidate the evidence. Their values are reported by
`status.html`; the evidence files they describe are signed.

## Verify without trusting any code in this repository

Step 1 — OpenSSL alone (nothing from this repo):

```sh
base64 -d PUBLIC-MANIFEST.sig > /tmp/m.sig
openssl pkeyutl -verify -pubin -inkey public-key.pem -rawin \
  -in PUBLIC-MANIFEST.json -sigfile /tmp/m.sig
```

You should see: `Signature Verified Successfully`.

Step 2 — the manifest vouches for the verifiers. Compare `sha256sum verify.sh prove_it.py` with the
hashes inside `PUBLIC-MANIFEST.json`.

Step 3 — run both verifiers; they must agree:

```sh
sh verify.sh            # OpenSSL only
python3 prove_it.py     # independent implementation
python3 verify_receipt.py sample-receipt.json public-key.pem
```

Expected: **EVIDENCE VERIFIED**, and the sample receipt reports
`OK: hash matches and the signature verifies against the public key`.

Step 4 — watch it fail. Edit one character of `sample-receipt.json` (or run
`verify_receipt.py tampered-receipt.json public-key.pem`) and verify again. It must fail.

## From anywhere

```sh
curl -sL https://pumdoctrine.com/verify-online.sh | sh
```

`verify-online.sh` downloads the manifest, the signature and the public key, checks that the
downloaded `verify.sh` matches the signed manifest **before running it**, then fetches every listed
file and verifies it.

## What this does and does not prove

- It proves the published files are exactly the files the signing key signed, and that the sample
  receipt verifies against the public key.
- It does **not** prove that any sentence in the page is true, and it does not expose the private
  source, the infrastructure, the signing key or the live record. Receipts prove provenance and
  integrity, not truth.
