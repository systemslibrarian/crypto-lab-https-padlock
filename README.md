# HTTPS Padlock

**X.509 · TLS 1.3 · what the padlock means**

Parses the real certificate a site presents, walks the chain to a root that was trusted before
you arrived, and separates four offline certificate checks from the properties a certificate alone cannot establish.

**[Open the live demo](https://systemslibrarian.github.io/crypto-lab-https-padlock/)**

---

## What It Is

Almost everyone has been told the padlock means a site is safe. It does not say that, and it
never did. This lab is the one place in the Crypto Lab suite that answers the newcomer's
question — *what does the padlock mean?* — and then sends them on.

It parses real X.509 certificates in the browser with
[`@peculiar/x509`](https://github.com/PeculiarVentures/x509), verifies every signature in the
chain with **WebCrypto**, and encodes a real TLS 1.3 `ClientHello` byte for byte so you can
find the hostname in it yourself.

- **Primitives and specs.** RFC 5280 (X.509 path validation, a stated teaching subset),
  RFC 9846 (TLS 1.3 `ClientHello`; it obsoletes RFC 8446), RFC 6066 (server_name / SNI),
  RFC 9525 (name matching; it obsoletes RFC 6125).
  Signatures are real ECDSA over P-256 and P-384, verified in `SubtleCrypto`.
- **The security model.** The lab reads certificates that were already captured. It makes no
  network connection and runs no handshake, so it never claims to have *observed* encryption.
  What it does claim about the certificate's key is narrow and correct: in TLS 1.3 that key
  checks the server's handshake signature, and it is **not** the key your traffic is encrypted
  to — that was RSA key transport, which TLS 1.3 removed. Trust terminates in a list of roots
  that is **this lab's own copy**, not your device's; the lab cannot read or change what your
  machine trusts, and says so on the page.
- **Not production crypto.** This is a teaching demo. Its path validation deliberately omits
  revocation, name constraints, policy constraints and path length, so a chain this page
  accepts is **not** thereby a chain a browser would accept.
- **Standards reviewed 15 November 2026.** RFC 8446 was obsoleted by
  [RFC 9846](https://www.rfc-editor.org/info/rfc9846) in July 2026, and RFC 6125 by
  [RFC 9525](https://www.rfc-editor.org/info/rfc9525). Section numbers in this README and in
  the source follow RFC 9846, which renumbered the handshake sections: `ClientHello` §4.2.2,
  signature_algorithms §4.3.3, key_share §4.3.8, CertificateVerify §4.5.2; the
  mandatory-to-implement extensions stay in §9.2.

### What is real, and what is not

| Real | Not real, or not here |
|---|---|
| The `github.com` chain, captured from the public internet on 2026-10-04 | Any live network connection or TLS handshake |
| Two roots lifted from a real macOS system trust store | Your device's actual trust list — this is the lab's committed copy of one, plus an extra toy root |
| Every signature check, in WebCrypto, over real DER | Revocation (OCSP/CRL), name constraints, policy constraints, path length |
| The toy hierarchy: real P-256 keys, real signatures over real TBS bytes | The toy root's *trustworthiness* — no real device carries it; the lab adds it on purpose |
| The `ClientHello`: correct lengths, a freshly generated X25519 public key when supported (otherwise labelled placeholder bytes), `server_name` (RFC 6066) plus the four extensions RFC 9846 §9.2 requires of a client doing ECDHE with certificate authentication — `supported_versions`, `supported_groups`, `signature_algorithms`, `key_share` | Sending that message, or using the key — the private half is discarded unused |

The certificates and their provenance are documented in [`certs/PROVENANCE.md`](certs/PROVENANCE.md),
including the command each was captured with.

The address input accepts ASCII DNS hosts and `scheme://authority` URLs, with
userinfo interpreted only inside the authority. An `@` in a path, query or
fragment does not change the hostname. This is a bounded teaching parser, not
the complete WHATWG URL implementation. A mismatched-address badge preserves
the pasted string and wraps long fragments or query values without widening
the page, including at the 320px reflow floor.

## Exhibits

The **guided lesson is the default**: five steps, one question and one action each, with an
optional prediction before the action and a known baseline reset at every step. Everything it
does, it does by driving the same four controls **Explore freely** exposes — so nothing in the
lesson is a simulation of the lab.

1. **The five steps.** What the padlock checks · the name has to match · dates matter and
   nothing else moves · somebody has to vouch · a perfect certificate for the wrong site. Each
   ends in one sentence worth remembering.
2. **The padlock.** One verdict, computed from the four checks below. It reads `CERTIFICATE CHECKS PASS`,
   `CERTIFICATE CHECK FAILED`, or `CERTIFICATE CHECKS PASS — CHECK THE SITE NAME`. The lab makes no connection and cannot observe private-key possession.
3. **The chain walk.** Leaf, intermediate, root, drawn as boxes with the verdict on each
   signature between them. The last box is marked as the one the **server never sent** — it
   came from the trusted list, and nothing in the chain vouches for it. On a real device that
   list ships with the operating system or browser; this lab carries its own copy.
4. **The four promises**, each leading with a plain state — `Key loads`, `Matches`,
   `Signature verifies`, `In date` — and the explanation one click behind it. A usable key,
   imported by WebCrypto with what it is actually for spelled out; the name matching under
   RFC 9525 after the host is extracted from whatever you typed; somebody vouching; and not
   expired. When one fails, the cause is shown **without** being asked for.
5. **Break it yourself.** Type an address the certificate is not for. Move the date past the
   expiry. Flip one bit of the signature. Each failure is produced by the real validator, and
   the page names the actual cause.
6. **The four non-promises.** Not that the site is honest; not that the company is who it says;
   not that the hostname was private; not that the strongest cryptography was used. Each is
   *demonstrated* rather than asserted.
7. **A minimal TLS 1.3 ClientHello.** The lab constructs a sample message in hex, with the
   hostname highlighted where it sits in the clear.
8. **Look closer.** The chain walk, the `ClientHello` bytes and the RFC scope, one disclosure
   each. An open one survives a recomputation, so reading the chain while editing the address
   does not keep closing it.
9. **What stuck.** Three questions about what you just did, after the last step. Each wrong
   answer is explained at once and offers the experiment that settles it. Nothing is scored and
   nothing is unlocked — a test asserts the page awards nothing for clicking through. Then the
   practical takeaways, a note that browsers no longer all draw a padlock, and **one**
   recommended next lab.

## When to Use It

- **Use it** to answer "what does the padlock mean?" for someone who has never seen a
  certificate, and to show why a valid padlock on a lookalike domain is not a contradiction.
- **Use it** to show the difference between a name being verified and an organization being
  verified.
- **Do NOT use it** as a certificate validator. It implements a teaching subset of RFC 5280 and
  will accept chains a browser rejects. Use a real TLS stack.
- **Do NOT use it** to learn path building — cross-signing, name constraints, path length. That
  is [Chain of Trust](https://systemslibrarian.github.io/crypto-lab-chain-of-trust/), which is
  a deliberately narrower and deeper question.

## Live Demo

**<https://systemslibrarian.github.io/crypto-lab-https-padlock/>**

Choose a site, then try to break each promise in turn: retype the address, drag the date past
29 November 2026, flip a bit of the signature. Then select
`login.yourbank-security.example` and watch every check pass.

## What Can Go Wrong

- **Reading the padlock as a safety badge.** It is a statement about a connection and a name.
  The attacker exhibit exists because this is the single most common and most costly
  misreading, and it is a misreading of a *correct* result.
- **Expecting a domain-validated certificate to identify a company.** It attests control of a
  name. `CN=github.com` carries no organization field at all, and its issuing CA has `DV` in
  its own name.
- **Assuming the hostname is private.** It is in the clear in the first packet, in this
  example — Encrypted ClientHello is the extension that hides it, and this message does not
  use one. [Blind Hello](https://systemslibrarian.github.io/crypto-lab-blind-hello/) is the lab
  for that fix.
- **Assuming the best cryptography was negotiated.** Negotiation happens before anyone has
  authenticated — though TLS 1.3 *does* check afterwards that the conversation was not
  altered, so this is not a free downgrade. What a padlock still does not tell you is which
  option was chosen.
  [Downgrade Wire](https://systemslibrarian.github.io/crypto-lab-downgrade-wire/) goes into it.
- **Trusting a chain because it validates.** Validation is a statement about signatures, names
  and dates. The lab's own store contains a toy root precisely so you can watch a perfect
  validation of a certificate you should not trust.
- **Confusing the lab's clock with yours.** The lab pins its own instant, stated on the page,
  so the expiry lesson cannot rot into an accident.

## Real-World Usage

Every browser, every HTTPS client and every TLS library performs the four checks this lab
shows, on every connection. The shape of the `github.com` chain here — a leaf, a
domain-validated issuing CA, and a cross-signed root whose own issuer arrives from the device
rather than the wire — is the ordinary modern case, not an edge case. Certificate
transparency, HSTS, CAA records and DANE all exist because of the gaps this lab's second half
is about.

## How to Run Locally

```sh
npm install
npm run dev          # http://localhost:5173/crypto-lab-https-padlock/
```

Other scripts:

```sh
npm test             # unit and known-answer tests
npm run build        # typecheck both projects, then build
npm run test:a11y    # the axe WCAG gate at 1280 / 390 / 320
npm run test:verdicts   # the claims suite and the verdict-coverage rule
npm run test:mutation   # prove the tests bite (see below)
npm run mint:toy     # re-mint the toy hierarchy (rotates its keys)
```

## Further reading

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Certificate chain and padlock checks.** D. Cooper, S. Santesson, S. Farrell, S. Boeyen, R. Housley and W. Polk. Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile. RFC 5280, RFC Editor, 2008. [doi:10.17487/RFC5280](https://doi.org/10.17487/RFC5280). Section 6 describes certification-path validation; this lab implements a teaching subset.
- **Website-name check.** P. Saint-Andre and R. Salz. Service Identity in TLS. RFC 9525, RFC Editor, 2023. [doi:10.17487/RFC9525](https://doi.org/10.17487/RFC9525). Sections 6.2 and 6.3 distinguish the name to check from the certificate's name and explain DNS-name matching.
- **ClientHello bytes.** E. Rescorla. The Transport Layer Security (TLS) Protocol Version 1.3. RFC 9846, RFC Editor, 2026. [doi:10.17487/RFC9846](https://doi.org/10.17487/RFC9846). Section 4.2.2 defines the ClientHello message encoded in the byte view.
- **Server-name field.** D. Eastlake 3rd. Transport Layer Security (TLS) Extensions: Extension Definitions. RFC 6066, RFC Editor, 2011. [doi:10.17487/RFC6066](https://doi.org/10.17487/RFC6066). Section 3 defines the server_name extension shown inside ClientHello.
- **Certificate validation broken outside the browser.** M. Georgiev, S. Iyengar, S. Jana, R. Anubhai, D. Boneh and V. Shmatikov. The Most Dangerous Code in the World: Validating SSL Certificates in Non-Browser Software. Proceedings of the 2012 ACM Conference on Computer and Communications Security (CCS), pp. 38-49, 2012. [doi:10.1145/2382196.2382204](https://doi.org/10.1145/2382196.2382204). Shows that certificate validation was completely broken in many security-critical applications and libraries outside the browser, leaving every connection they made open to a man-in-the-middle, and traces the cause to confusing TLS library APIs: what happens when a client gets the checks this lab runs wrong.
- **Chain-validation flaws in TLS libraries.** C. Brubaker, S. Jana, B. Ray, S. Khurshid and V. Shmatikov. Using Frankencerts for Automated Adversarial Testing of Certificate Validation in SSL/TLS Implementations. 2014 IEEE Symposium on Security and Privacy, pp. 114-129, 2014. [doi:10.1109/sp.2014.15](https://doi.org/10.1109/sp.2014.15). Tests TLS libraries with certificates mutated from parts of real ones and finds serious validation flaws, among them libraries in which any server with a valid version 1 certificate could act as a rogue certificate authority, and browsers and libraries that reported an expired, self-signed certificate only as expired, not as open to a man-in-the-middle: the vouching check of Step 4, done wrong or hidden behind a milder warning in real code.
- **Hostname-matching flaws in TLS libraries.** S. Sivakorn, G. Argyros, K. Pei, A. D. Keromytis and S. Jana. HVLearn: Automated Black-Box Analysis of Hostname Verification in SSL/TLS Implementations. 2017 IEEE Symposium on Security and Privacy, pp. 521-538, 2017. [doi:10.1109/sp.2017.46](https://doi.org/10.1109/sp.2017.46). Learns, for certificate name patterns such as wildcards, the set of hostnames each TLS library accepts, and finds eight violations of the matching rules, several of them open to a man-in-the-middle: the name check of Step 2, done wrong in real libraries and applications.
- **Valid certificates on phishing sites.** D. Kim, H. Cho, Y. Kwon, A. Doupé, S. Son, G.-J. Ahn and T. Dumitraş. Security Analysis on Practices of Certificate Authorities in the HTTPS Phishing Ecosystem. Proceedings of the 2021 ACM Asia Conference on Computer and Communications Security (ASIA CCS), pp. 407-420, 2021. [doi:10.1145/3433210.3453100](https://doi.org/10.1145/3433210.3453100). Studies phishing sites served over HTTPS with certificates from certificate authorities, finds that the authorities' issuance and revocation practices fall short of what is expected of them, and confirms this with abusive certificates used in real phishing attacks: the flawless certificate for the wrong site of Step 5, seen outside this lab.
- **Curve status · December 2026.** Crypto Lab. Curve status · December 2026. [Dated notice and sources](https://github.com/systemslibrarian/crypto-lab/blob/main/docs/curve-status-2026-12.md). Shared dated notice and source links.

<!-- END GENERATED FURTHER READING -->

The page and this list share `src/reading.json`. Run `npm run reading:write` after editing it; the build runs `npm run reading:check`. [The verification record](docs/doi-verification.json) preserves the DOI evidence and the two unresolved Master Catalog identities.

## Related Demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [Chain of Trust](https://systemslibrarian.github.io/crypto-lab-chain-of-trust/)
- [TLS Handshake](https://systemslibrarian.github.io/crypto-lab-tls-handshake/)
- [Blind Hello](https://systemslibrarian.github.io/crypto-lab-blind-hello/)
- [Downgrade Wire](https://systemslibrarian.github.io/crypto-lab-downgrade-wire/)
- [DNSSEC Chain](https://systemslibrarian.github.io/crypto-lab-dnssec-chain/)

<!-- END GENERATED RELATED DEMOS -->

## Build & Verify

**76 unit tests** (Vitest) across eight files:

| File | What it proves |
|---|---|
| `src/pki/kat.test.ts` | **13 known-answer tests.** Every vendored chain parses to the subject, issuer, serial, validity window, SANs and SHA-256 fingerprint that `openssl x509` reports. The expected values are literals read out of the certificates *before* this lab could parse them. |
| `src/pki/bootstrap.test.ts` | The parser and standalone fixture tool initialize the X.509 library in fresh processes. |
| `src/pki/anchor-identity.test.ts` | The path builder checks the identity of the proposed trust anchor. |
| `src/pki/hostname.test.ts` | RFC 9525 matching: exact names, wildcards standing for exactly one label, the ignored Common Name, host extraction from a pasted URL the way a browser does it, and fail-closed behaviour on anything that is not a plain DNS name. |
| `src/pki/path.test.ts` | The correct path accepts the good chain and **rejects every bad one** — missing intermediate, one-byte signature alteration, expired, self-signed leaf, a root the device does not hold, and a parent not permitted to sign. |
| `src/pki/assess.test.ts` | Every verdict the page renders, computed: which checks fail for which breakage, that promise 1 reports a key WebCrypto actually **imported** rather than a parsed field, and that the attacker fixture renders **ALARM** rather than a green success. |
| `src/tls/clienthello.test.ts` | The `ClientHello` encoder, checked by an **independent structural walk** of the TLS message that shares no arithmetic with the encoder's own offsets, plus a check that all five extensions the encoder writes are present (`server_name` from RFC 6066, plus the four RFC 9846 §9.2 requires of this client) and that the browser path really produces an X25519 key. |
| `src/tls/span.test.ts` | The declared position of the hostname against a byte search, at every length from 1 to 200 — including the n=97 case where the name's own length prefix encodes as the letter `a` and a naive search lands one byte early. |

**The accessibility gate** (`npm run test:a11y`) scans the *production build* in Chromium for
zero WCAG 2.1 A/AA violations, at **1280, 390 and 320 px**, across every state the lab teaches
— all five lesson steps, each failure, the alarm, the closing check answered both ways, every
disclosure open, and four focus rings. It also asserts the interaction properties axe has no
rule for: **focus stays on the control that was activated** through nine separate actions, an
open disclosure **survives a recomputation**, and a definition **opens from the keyboard**.
It is not an axe wrapper: it also asserts axe's `incomplete` bucket, computes contrast
arithmetically over every text node (including `aria-hidden` content axe skips), measures
non-text contrast against a ratchet baseline, and checks reflow, which axe has no rule for.
The deploy is blocked if it fails.

**The claims suite** (`npm run test:verdicts`) checks the page tells the truth: **61 claims
tests plus 4 coverage rules**. The three biggest claims are **re-derived independently** in the
test rather than recomputed the way the source computes them — RFC 9525 matching is implemented
a second time in the spec, expiry is recomputed from the dates printed on screen, and the
hostname's position in the `ClientHello` is found by searching the page's own printed bytes
(anchored on the name's length prefix, because at length 97 that prefix encodes as the letter
`a` and a naive search lands one byte early).

It also sweeps for **self-contradiction**. The page shipped a real one: with the date past
expiry the headline read `NO PADLOCK` while the honesty card still said "Every check above
passed", because the every-check-passed value ignored expiry. Nothing caught it, since that row
was only ever asserted in the state where every check really does pass. The suite now drives
all six breakages and asserts no passing-everything sentence survives any of them — and the
other side of the ratchet, that the sentence *is* shown when nothing is broken.

**Mutation discipline.** `npm run test:mutation` applies **20 recorded mutations** covering
**25 marker assertions** — one per verdict the lab renders, including the lesson's prediction
scoring, the closing check's scoring, the step counter and the causal summary, plus one that
re-introduces the self-contradiction above so the fix is itself pinned — in an isolated
`git archive`
tree, and judges each against four rules: the owning test passed unmutated in the same run,
the patch actually changed the file, the run served the mutated code (the bundle hash must
move *and* the failure must not match a build error or a dead server), and a patch that does
not compile is `DOES NOT BUILD` rather than a kill. The results in
[`e2e/mutation-evidence.json`](e2e/mutation-evidence.json) are written by the runner, not by
hand. Separately, `e2e/global-teardown.ts` fails the suite if any recorded kill never actually
executed, so an unperformed record cannot sit in the registry looking performed — and when a
copy edit legitimately moves a recorded claim, `npm run sync:kills` copies the new string out
of a passing run's own sink instead of having someone retype what they believe the run did. It
refuses to guess where the choice is a judgement.

**The negative claim.** *A valid certificate does not establish who operates the name it was
issued for.* Its evidence fixture is the attacker chain: a reachable state where every check
reports success and the named property is violated anyway. The claims suite asserts the
fixture is reachable, that every rendered verdict in it reports success, and that the
limitation is on screen in that state as the lab's own check returning `not established`.

---

*One of the browser demos in the [Crypto Lab](https://crypto-lab.systemslibrarian.dev/) suite.*

*"So whether you eat or drink or whatever you do, do it all for the glory of God." — 1 Corinthians 10:31*
