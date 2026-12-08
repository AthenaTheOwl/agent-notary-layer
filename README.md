# agent-notary-layer

Flip one hex digit of the action hash and the ed25519 signature stops verifying.
An agent signs a record naming a purchase order's hash and the intended recipient.
An auditor with the sender's public key can check who signed that record and where
it sits in a chain. Delivery and execution take separate evidence from the receiver.

## What it does

When two organizations let their agents transact — a PO commit, a payment
authorization, a contract redline accepted — something has to survive the dispute
that comes later. The sender signs the receiver's identity and the identifier of
the previous receipt. The chain verifier follows those identifiers back to a single
root and rejects forks. The signature breaks the
moment a field is altered. A2A and Stripe's agent payment work defined the messages
agents exchange and defined no schema for the receipt of having exchanged them. This
is that receipt.

It's a schema-first repo. Three artifacts carry it: `spec/agent-receipt.schema.json`
is the receipt format; `src/notary/` is a reference verifier that checks a receipt
against the schema and replays its signature; `conformance/` holds the positive and
negative fixtures any third-party verifier has to reproduce to claim it conforms.
The eight required fields include the action's canonical hash, both parties'
identities and the predecessor's ULID. The business payload stays with the parties.
Delegated hops can also carry a signed authorization reference.

## Try it

```bash
uv run notary show
```

```
notary demo -- verifying bundled conformance receipts
  keys: keys
  conformance: conformance

positive (expected: ACCEPT)
  [PASS] chained-second.json    -> accept (signature + schema valid)
  [PASS] chained-third.json     -> accept (signature + schema valid)
  [PASS] minimal.json           -> accept (signature + schema valid)

negative (expected: REJECT -- tamper/format detection)
  [PASS] bad-hash-format.json   -> reject (bad_canonical_hash_format: action_canonical_hash: 'md5:e3b0c44298fc1c149afbf4c8996fb924' does not match '^sha256:[0-9a-f]{64}$')
  [PASS] bad-timestamp.json     -> reject (schema_invalid: timestamp: '2026-07-04 14:22:31+00:00' does not match '^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?Z$')
  [PASS] bad-ulid.json          -> reject (schema_invalid: receipt_id: 'not-a-ulid' does not match '^[0-9A-HJKMNP-TV-Z]{26}$')
  [PASS] extra-field.json       -> reject (schema_invalid: <root>: Additional properties are not allowed ('payload' was unexpected))
  [PASS] missing-signature.json -> reject (schema_invalid: <root>: 'signature' is a required property)
  [PASS] wrong-algorithm.json   -> reject (schema_invalid: signature_algorithm: 'rsa-pss' is not one of ['ed25519'])

tamper check (flip one hex digit of a passing receipt)
  [PASS] chained-second.json: tamper rejected -> signature_invalid

RESULT: all receipts behaved as expected (tamper detection working).
```

The positives must accept, the negatives must reject, and the last line flips one
hex digit of a receipt that just passed to watch the signature fail. That row is the
whole argument.

More ways in:

```bash
uv sync
# verify a single receipt against the committed demo keys
uv run notary verify conformance/positive/minimal.json --keys-dir keys
# verify a directory of receipts forming one linear chain
uv run notary verify-chain conformance/positive --keys-dir keys
# no-arg demo: verify every bundled conformance receipt and report
uv run notary show
```

`python -m notary <subcommand>` works the same way (the package ships a `__main__`).
Run `uv run notary --help` for the full list: `verify`, `verify-chain`,
`verify-usage`, `show` (alias `demo`).

`notary verify` resolves the signer's public key from `--keys-dir` (default
`./keys`): one file per identity, named with the percent-encoded identity plus
`.pub`, holding base64 of the 32-byte ed25519 public key. The committed `keys/`
directory holds the synthetic demo keys for the conformance fixtures — not secret.

There is no `conformance` subcommand. The suite is just the fixtures under
`conformance/`, which `notary show` walks and `tests/test_conformance.py` runs
through the verifier.

## Delegated hops

An agent that acts on someone else's authority should be able to prove whose. A receipt can carry an `authorization` object naming the earlier receipt that granted the authority and who issued it; the object is signed with everything else. `verify-chain` then checks that the grant is in the bundle, came first, was issued by the named delegator, and was issued to the agent now using it:

```bash
uv run notary verify-chain conformance/delegation/accept-two-hop        # accept (2 receipts)
uv run notary verify-chain conformance/delegation/reject-wrong-grantee  # reject: delegation_mismatch (exit 12)
uv run notary verify-chain conformance/delegation/reject-missing-grant  # reject: delegation_missing (exit 11)
```

In the second bundle, agent-2 cites a grant addressed to agent-1. Every signature verifies, and the bundle still fails. A matching sender and grantee establish the relationship. An application enforcing a purchase limit must also obtain the grant payload, check it against the signed hash, and compare its terms with the proposed purchase. The chain verifier has neither the payload nor that policy.

## Usage receipts

A usage receipt ties each billed use to the hash of the passage it used, so the content owner can check every line of an invoice against its own text and reject uses that cite nothing it holds. The receipt format does not change. Its `action_canonical_hash` covers a usage action, `{kind: "usage", passage_sha256, answer_id, source_id}`, which the payer sends alongside the receipts. `verify-usage` checks the chain as `verify-chain` does and recomputes each action's hash. It then splits the payee's `.txt` files into passages (runs of non-blank lines, sha256 each) and judges every billed use:

```bash
uv run notary verify-usage conformance/usage/billing-period-01 \
  --actions conformance/usage/billing-period-01/actions.jsonl \
  --content conformance/usage/content --keys-dir keys
```

```
  [verified] 01JA9000000000000000PAY001  answer ans-0412
  [verified] 01JA9000000000000000PAY002  answer ans-0413
  [rejected] 01JA9000000000000000PAY003  passage not in payee content (usage_passage_unknown)
billed 3, verified 2, rejected 1 (passage not in payee content)
```

The third receipt has a valid signature, and its action matches the signed hash. The passage it cites appears nowhere in the publisher's text. A use can be rejected for a bad signature, a hash mismatch, or a passage not in payee content. The command exits 1 when any use is rejected. Payer and payee have to split text the same way, or honest uses get rejected; RFC-001 §4b fixes one rule. Payment flows such as [x402](https://developers.cloudflare.com/agents/agentic-payments/x402/) are out of scope: this checks the receipts and nothing more. `scripts/make_usage_fixtures.py` rebuilds the bundle from the same synthetic seed derivation as the delegation bundles.

## Tests

```bash
uv run pytest -q
```

## Live demo

`streamlit_app.py` wraps the reference verifier as a page: pick a committed
conformance receipt or paste your own, verify it (schema, signer resolution,
ed25519 signature), see the linear chain, and trip the live tamper check by flipping
one hex digit of the action hash. It runs entirely off the committed fixtures and
demo keys — no network, no secrets.

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Deploy on Streamlit Community Cloud: New app -> this repo, branch `main`, main file
`streamlit_app.py`. `requirements.txt` pulls `streamlit` plus the verifier's runtime
deps (`jsonschema`, `PyNaCl`).

<!-- live-url: (add the streamlit cloud url here once deployed) -->

## How it connects

[Signed review handoffs](docs/review-handoff-receipts.md) explains how patch and
test evidence can be bound to an ordinary receipt, which conclusions the current
verifier establishes, and why a valid signature leaves factual support and
current test applicability as separate review questions.

- [procurement-negotiation-lab](https://github.com/AthenaTheOwl/procurement-negotiation-lab)
  — the simulator where the PO commits and payment authorizations get made. This
  layer is the receipt those commitments would leave behind.

## Layout

```
agent-notary-layer/
  spec/
    agent-receipt.schema.json   # the receipt JSON Schema (v0.1)
    RFC-001-receipt-format.md   # the human-readable RFC
  src/notary/
    canonical.py                # RFC 8785 JCS canonicalizer
    verifier.py                 # schema + key + signature + chain checks
    usage.py                    # usage actions + passage hashing (RFC-001 §4b)
    cli.py                      # verify / verify-chain / verify-usage / show
    __main__.py                 # enables `python -m notary`
  conformance/
    positive/                   # fixtures that must accept
    negative/                   # fixtures that must reject
    delegation/                 # delegated-hop bundles (RFC-001 §4a)
    usage/                      # a billing period + the payee's content (§4b)
  scripts/                      # rebuild the delegation and usage fixtures
  keys/                         # synthetic demo public keys for the fixtures
  tests/                        # unit + end-to-end conformance tests
  streamlit_app.py              # live demo (Streamlit Community Cloud)
  requirements.txt              # demo deps
  examples/
    pactum_replay/              # worked example (pending)
  specs/                        # design specs
  docs/first-pr.md
  docs/review-handoff-receipts.md
  AGENTS.md
  LICENSE
  README.md
```

## License

MIT for the verifier code (see `LICENSE`). The schema and the RFC are intended as
CC-BY-4.0; a dedicated `spec/LICENSE.md` recording that split is still pending.
