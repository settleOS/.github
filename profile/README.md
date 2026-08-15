# SettleOS

**The operating system for institutional asset settlement.**

SettleOS builds financial market infrastructure technology — the software behind
securities registries, depositories and settlement systems.

---

## What we build

**SettleOS Depository** — a securities depository and settlement platform for central
banks, national CSDs and exchange-affiliated depositories. Registry, participant and
account master, instruction matching, settlement, primary market operations, collateral
and corporate actions for debt instruments.

**SettleOS Registrar** — an institutional register for issuers, tokenisation platforms,
fund administrators and SME boards: holder register, direct transfers, certificates and
statements, with the same audit and control model as the depository platform. *In
development.* It is deliberately being built against a named first customer's
requirements rather than ahead of them.

Both are built on one core: an authoritative register of securities ownership.

---

## How it is built

**The registry is authoritative.** Positions derive from an append-only, double-entry
movement journal. No balance is ever destructively updated, so the position as at any
past date — a corporate action record date, a regulatory report, a disputed trade — is
reconstructible from the record itself rather than from a history table.

**Invariants live in the database.** Postings balance, quantities never go negative,
journals cannot be rewritten, business days advance forwards only, and an approval is
spent exactly once. These are enforced by constraints and triggers rather than by
application code or review convention, so a second service, a migration script or a
direct connection cannot get past them.

**A closed day is evidential.** Each business day's audit trail is sealed with a
SHA-256 hash chained to the day before, so the record of what happened can be verified
rather than asserted.

**More than one register, one installation.** Two or more legally distinct depositories
— each with its own licence, supervisor, rulebook and participant set — operate on a
single platform instance with segregated data, access, audit and reporting. Segregation
is a schema per legal entity with forced row-level security behind it. No movement
crosses a register boundary: a cross-register transfer is two coordinated postings
bridged through a designated account, reconciled daily by a check neither register can
perform alone.

**Scale-appropriate.** Designed for markets of 20–100 participants, not configured down
from a system built for 500.

---

## On the roadmap

Stated separately from the above, because the distinction matters to anyone evaluating
this platform.

**Settlement in central bank money for tokenised securities.** The design is for the
cash leg to settle in the national RTGS under that system's own finality rules, with the
securities leg conditional on RTGS finality — the platform creating no money and
asserting no finality of its own. The settlement engine, the cash-coordination protocol
and its unconfirmed-payment handling are built and tested against a simulated RTGS. The
adapter to a live RTGS is market-specific and is built per deployment.

**One holding, two representations.** The intent is that a security may exist as a
book-entry holding and as a token on a distributed ledger, sharing one ISIN, one issued
amount and one corporate actions engine, with conversion between them a registry
operation rather than a migration. The register's data model carries the distinction
today; the distributed-ledger adapters do not yet exist.

**Messaging adapters.** ISO 20022 and ISO 15022 are treated as peer formats over one
canonical instruction model — neither is primary, because some markets are ISO-only and
some will be MT-only for years. The canonical model and per-participant format binding
are built. Field-level coverage follows the first customer's market usage guidelines.

---

## Standards and compliance

Designed in accordance with the CPMI-IOSCO Principles for Financial Market
Infrastructures.

Identification: ISO 6166 (ISIN), ISO 10962 (CFI), ISO 17442 (LEI), ISO 9362 (BIC),
ISO 4217, ISO 3166.

Controls in the platform today: an immutable audit trail on every state change, recording
actor, action, before and after state, source address and correlation id; four-eyes
approval on privileged operations, where the initiator cannot approve their own request
and an approval cannot be spent twice or on a different operation; role-based access
control with segregation of duties enforced at role definition.

ISO 27001 alignment and WORM-capable audit export are commitments for first release.

---

## Deployment

Single tenant — one installation per market. On-premise or sovereign cloud, capable of
running fully air-gapped. No managed-service dependency, no telemetry, nothing that
phones home.

Source is delivered to the customer with a perpetual right to run and modify it. This
answers the vendor-continuity question that national infrastructure procurement is
right to ask, and meets development finance criteria on sustainability and lock-in.

---

## Contact

| | |
|---|---|
| Web | [www.settle-os.io](https://www.settle-os.io) |
| Enquiries | enquiries@settle-os.io |

For central banks, depositories and market infrastructures evaluating a registry or
settlement platform, we are glad to arrange a technical briefing.