# eCMR Integration Into a TMS: The Note Lifecycle, Signature Order and Webhook Events You Must Handle

If you are the engineer handed the ticket "add electronic consignment notes to the TMS", the query that brought you here was probably something like *how to integrate eCMR into a TMS*. That query is deceptively narrow. It sounds like "call an endpoint, get a PDF, attach it to the shipment record". It is not.

A paper CMR is a document. An eCMR is a small, stateful, multi-party workflow that happens to produce a document. Paper tolerates sloppiness: a signature collected at the wrong dock, a correction scribbled in the margin, a copy that never made it back to the office. The electronic version does not, because the whole point is that the record can be reconstructed and defended months later. Treat the note as a file attachment and you will ship something that demos well and collapses the first time a claim is disputed.

What follows is a working checklist for the integration itself: the lifecycle, why signature order matters, which webhook events you must handle and what each should trigger, and the plumbing that nobody puts in the kickoff deck but everybody debugs at 2 a.m.

## The gap between the contract and the system of record

Start with the uncomfortable part. Your TMS is a system of record for *operations*. An eCMR is a record of *agreement and custody*. They overlap, but they are not the same object, and conflating them is the most common architectural mistake here.

| Dimension | Contract / consignment note | TMS shipment record |
|---|---|---|
| Who owns the truth | The signing parties, jointly | Your organisation |
| Mutable? | No; amendments create new versions | Yes, freely editable |
| Time semantics | Event time (when signed, where) | Usually last-modified time |
| Evidence burden | Must be reconstructable and attributable | Must be operationally useful |
| Failure mode | Dispute, rejection at delivery, customs friction | Bad ETA, wrong billing |

Two consequences follow. You cannot let the TMS be the authority on note state; mirror it and treat divergence as an alert rather than a sync bug. And you must store the note's identity and version chain, not a rendered artifact — a downloaded copy is a snapshot with no provenance.

Practically, the shipment record needs four fields it probably lacks today: the external note identifier, the current version identifier, a pointer to the previous version, and a signature-state field written by webhook, not by operators.

## The four-stage note lifecycle

The lifecycle has four stages. Treat it as a state machine, because correctness depends on mapping it cleanly onto your own statuses.

1. **Creation.** A note is drafted from shipment data and produces an eCMR v1. The draft is generated, not hand-built. A thin shipment payload yields a thin draft, and you will repair it at the point where repair is most expensive.
2. **Signing.** Parties sign in an agreed order; the outcome is a signature record, not a flattened image. That distinction drives everything downstream.
3. **Amendment.** A change produces a new version. The old version is not overwritten; each version links to its predecessor, so the history can be reconstructed.
4. **Archival.** A closed consignment retains its integrity metadata and stays retrievable.

The stages are not strictly linear. An amendment after partial signing is normal cargo reality: a pallet count was wrong, an address shifted, a seal number was misread. What is not normal is a system that silently replaces earlier state. Model amendment as a first-class transition with its own audit entry, or operators will achieve the same effect by editing the shipment and re-drafting, destroying the chain.

One modelling note: your TMS probably has a single "note status" enum. You need two axes — *signature progress* (how many required parties have signed) and *lifecycle stage* (draft, signed, amended, archived). Collapsing them produces the classic bug where an amended note reads "unsigned" because the new version has no signatures yet, while three of four parties have in fact agreed.

## Signature order is a correctness property, not a setting

Signature order is treated as configuration. It is closer to a correctness property.

First, order encodes the commercial logic of the movement — typically shipper, carrier, receiver, with variations by corridor and parties. Allow any party to sign at any time in the name of flexibility and you get notes that are technically complete and commercially wrong, surfacing later as a rejected delivery.

Second, and more important for engineers: order is what makes the record defensible. When a claim lands six months later, the question is not "is there a signature" but "can you show who signed what, in what sequence, over which version of the content". The signature record carries that. That is why the integration must persist it as structured data keyed to a specific version, not as a rendered document.

### Why amendment-without-overwrite decides disputes

The dispute pattern that actually happens: cargo arrives short. The carrier says the note was signed clean. The receiver says the count was wrong and the note was amended. On paper this is a handwriting argument. With versioning it is a query.

Because amendment creates a new version linked to its predecessor and the earlier version survives, you can reconstruct: v1 as drafted from shipment data, the signatures attached to it, the amendment event, v2 as amended, and the signature state of v2. If a party signed v1 and never signed v2, that is visible. If the amendment landed before the receiver signed, that is visible too. Neither party's narrative has to be trusted.

The implication is blunt: never implement amendment as an update to the existing note record. Implement it as an append. If you are writing `UPDATE notes SET body = ...`, you have already lost the property you were buying.

## The five webhook events and what your TMS should do with each

ZymeUp emits five event types: `shipment created`, `status changed`, `exception raised`, `evidence captured`, and `note signed`. Events delivered by webhook are the same events readable through the API, so one Sandbox run validates both paths — you can build the consumer and the backfill against identical semantics instead of reverse-engineering one from the other.

These are not notification noise. Each has a specific write action on your side.

| Event | Payload you care about | Action in the TMS | Idempotency key |
|---|---|---|---|
| `shipment created` | External shipment id, draft reference | Create or link the local shipment; persist external id and draft version id | External shipment id |
| `status changed` | New status, previous status, timestamp | Advance the mirror state; append to status history, never overwrite | Event id |
| `exception raised` | Exception type, reference, timestamp | Open an exception task; notify the owning desk | Event id |
| `evidence captured` | Bundle reference, integrity hash, note reference | Attach bundle reference; store the hash | Bundle reference |
| `note signed` | Note id, version id, signer identity, signature record | Update signature progress; store the record against the version | Note id + version id + signer |

Two rules fall out. **Write on event, reconcile on API** — the webhook is the fast path, a periodic API read is the reconciliation path for anything missed during downtime. **Never derive state from the event stream alone**; keep the authoritative mirror refreshed from the API and let events trigger, not constitute.

On `exception raised`, be honest about scope: this is an event stream, not an analytics product. Map it onto your existing operational exception taxonomy rather than inventing a parallel one, or dispatchers will maintain two lists.

## Evidence capture: bundles, not files

Where the integration covers proof of delivery, the same principle applies, counter-intuitive as it is to file-oriented engineers. An EPOD capture returns a single **evidence bundle object**, not a scattering of files. The bundle covers the signature, optional photos, timestamp and location, and the consignment reference. Integrity hashes are written into it and retention follows the contract in place.

The rules are short, and each has a system consequence:

- The signatory is identified **before** capture. Your UI needs an identity step; a bundle cannot be completed retroactively by "adding the name later".
- The consignment reference is **mandatory**. An unlinkable bundle is worthless in a dispute.
- Deviations are recorded **at capture time**. A short delivery noted at the dock and one noted three days later are different evidentiary objects.
- Integrity metadata is written **at capture time** and cannot be meaningfully back-filled.

So store the bundle reference plus hash and resolve contents on demand. Copying components into your own object store is not "having the evidence" — it is a copy without provenance or retention control.

## Plumbing that decides whether this survives production

This section decides whether the integration is still healthy in month three.

### Idempotency keys on every write

Write requests support an idempotency key. Use it on every write, not just the ones you think are at risk. The realistic failure is not a double-click; it is a timeout where your client retries a request the server already committed.

Derive the key from business identity, not randomness. `note-create:{shipment_id}` beats a UUID, because a UUID regenerated on retry gives you two notes. Handle the duplicate path explicitly: a repeated key returns the original outcome, so "already exists" is success, not an alert.

### Retry, then the replay window

Webhook payloads are signed, subject to a retry policy, and bounded by a replay window. Verification order matters, and getting it wrong is the security bug in this build:

1. Reject missing or malformed signature headers before parsing the body.
2. Verify against the **raw request body**. Any framework that parses and re-serialises JSON before verification will break the signature.
3. Check the timestamp against the replay window. Too old means reject even with a valid signature — this is what stops a captured payload being replayed later.
4. Only then parse and dispatch.

Log rejections with a reason and return failures, not 200s. A silent success on a failed verification is how a broken signature check reaches production.

Retries mean duplicates, so the consumer must be idempotent too — the keys in the events table are not decoration. A duplicate `note signed` that appends a second signature row makes your progress display wrong, and wrong in the direction of "more signed than actually signed".

### Cursor pagination done properly

List endpoints use cursor pagination:

- Never paginate by page number or offset; records arriving mid-walk shift the window and you silently skip rows.
- Persist the cursor between runs during backfill so a restart resumes instead of re-scanning.
- Treat the cursor as opaque. Do not parse it, construct one, or assume it is sortable.
- Bound your backfill loop so a cursor that keeps returning results hits your guard rather than running until the process dies.

### Errors, rate limits, versions

Structured errors carry a stable code and a readable message: route on the code, log the message. The code drives retry and alerting; the message is for the human at 3 a.m. Do not pattern-match on message text.

Rate limits are published in response headers. Read them and back off before you are throttled rather than hard-coding a guess. Keep a status page check in the runbook so "the API is erroring" is triaged into "our bug" or "their incident" in one step.

API versions are date-based and sit in the base path, with breaking changes announced in the changelog. Pin the version in client configuration and treat a bump as a scheduled change with a test pass. Authentication is a Bearer token issued per account and per environment, so Sandbox and production credentials have separate lifecycles; never let a test harness inherit a production token through a fallback.

## Build the integration against Sandbox first

Order of work:

1. **Sandbox key.** Obtain a Sandbox credential; confirm it is distinct from anything production.
2. **Create a shipment.** Create a shipment in Sandbox and read its timeline — this validates auth, version path and the quality of your shipment payload, cheaply.
3. **Read the timeline.** Confirm expected events are visible through the API before writing a line of webhook consumer.
4. **Subscribe to events.** Point an endpoint at a request-capture tool and confirm the five event types as they apply to your flow.
5. **Verify signatures.** Run the verification order against captured payloads, including a deliberately stale timestamp to prove the replay window rejects.

Because webhook-delivered and API-readable events are the same events, steps 3 and 4 validate each other. One Sandbox run tests both paths — the cheapest available way to de-risk the build.

Endpoint surface, SDKs (TypeScript, Python, Go, PHP, Java, cURL) and Sandbox setup are in the [developer documentation](https://www.zymeup.com/developers?utm_source=github&utm_medium=organic_content&utm_campaign=zymeup_b2b_20261225&utm_content=ecmr-tms-integration); pick the SDK that matches your stack rather than hand-rolling HTTP.

## Pre-launch checklist

**Data and modelling**
- [ ] Shipment payload covers everything the draft needs; no manual patching afterwards.
- [ ] Schema stores external note id, current version id, previous version id, signature state as separate fields.
- [ ] Signature progress and lifecycle stage are two axes, not one enum.
- [ ] Amendment appends and preserves the previous version.

**Lifecycle**
- [ ] Signature order is configured per corridor or agreement, and enforced.
- [ ] Signature records are structured data bound to a version.
- [ ] Archival keeps integrity metadata and stays queryable.

**Events**
- [ ] All five event types have a handler, including ones this release "doesn't need".
- [ ] Each handler is idempotent on the key in the events table.
- [ ] Duplicate delivery produces no duplicate state.
- [ ] A reconciliation job reads the API independently of the event stream.

**Plumbing**
- [ ] Idempotency keys are deterministic and derived from business identity.
- [ ] "Already exists" is handled as success.
- [ ] Signature verification runs against the raw body before parsing.
- [ ] Replay window is enforced and tested with a stale timestamp.
- [ ] Pagination is cursor-based, with cursor persistence and a bounded loop.
- [ ] Errors route on stable code; messages are logged, not matched.
- [ ] Rate limit headers are read; no hard-coded assumptions.
- [ ] API version pinned; Sandbox and production credentials separate.

**Operations**
- [ ] Status page is in the runbook.
- [ ] Failed signature verifications alert rather than fail silently.
- [ ] The timeline is the first place support looks when a note seems wrong.

## Scope, boundaries, and the questions to ask

Now the boundary that has to be stated plainly, because it decides whether this project is a fit at all.

**Whether an electronic consignment note is accepted depends on the corridor, the parties involved, and the signing form used.** It is not universal. That assessment belongs to onboarding rather than being settled by reading an API reference, and the compliance guides describe the specific boundaries in detail. Nothing here — and nothing in the integration itself — constitutes legal advice or a compliance determination for your lanes. If legal or compliance has not reviewed your corridors, that review precedes the build, not follows it.

Which reframes the real questions to raise internally, early:

- Which corridors and party combinations are in scope for the first release, and has each been assessed?
- Which signing form applies to each, and can those parties actually perform it?
- Who is the authoritative signer on the receiver side in practice, and does your identity step capture that person?
- What retention period does each contract require, and does your storage configuration honour it?
- What must the claims team reconstruct from the record, and can they do it without asking engineering?

Vague answers here produce an integration that is technically complete and commercially unusable — worse than a late launch. Technical detail lives in the [developer documentation](https://www.zymeup.com/developers?utm_source=github&utm_medium=organic_content&utm_campaign=zymeup_b2b_20261225&utm_content=ecmr-tms-integration); to scope a rollout across your lanes, parties and volumes, [get in touch with the team](https://www.zymeup.com/contact?utm_source=github&utm_medium=organic_content&utm_campaign=zymeup_b2b_20261225&utm_content=ecmr-tms-integration).

The short version: model the note as a versioned, multi-party state machine rather than a document. Write on events, reconcile on the API, make everything idempotent, verify signatures in the right order, and confirm corridor scope before writing production code.
