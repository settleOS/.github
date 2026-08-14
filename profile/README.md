# SettleOS

**The operating system for institutional asset settlement.**

SettleOS builds financial market infrastructure technology — the software behind
securities registries, depositories and settlement systems.

---

## What we build

**SettleOS Depository** — a securities depository and settlement platform for central
banks, national CSDs and exchange-affiliated depositories. Registry, participant and
account master, settlement against RTGS, primary market operations, collateral and
corporate actions for debt instruments.

**SettleOS Registrar** — an institutional register for issuers, tokenisation platforms,
fund administrators and SME boards. Holder register, direct transfers, certificates and
statements, with the same audit and control model as the depository platform.

Both are built on one core: an authoritative register of securities ownership.

---

## How it is built

**The registry is authoritative.** Positions derive from an append-only, double-entry
movement journal. No balance is ever destructively updated, so the position as at any
past date — a corporate action record date, a regulatory report, a disputed trade — is
reconstructible from the record itself rather than from a history table.

**One holding, two representations.** A security can exist as a book-entry holding and
as a token on a distributed ledger, sharing one ISIN, one issued amount and one
corporate actions engine. The register determines which, and conversion between them is
a registry operation rather than a migration.

**Settlement in central bank money.** Tokenised securities settle against the cash leg
in the national RTGS, with the securities leg conditional on RTGS finality. Cash
settles in central bank money under the RTGS system's own finality rules; the platform
creates no money and asserts no finality of its own.

**More than one register, one installation.** Two or more legally distinct depositories
— each with its own licence, supervisor, rulebook and participant set — can operate on
a single platform instance with segregated data, access, audit and reporting. No
movement crosses a register boundary.

**Scale-appropriate.** Designed for markets of 20–100 participants, not configured down
from a system built for 500.

---

## Standards and compliance

Built in accordance with the CPMI-IOSCO Principles for Financial Market Infrastructures.

Messaging and identification: ISO 20022 and ISO 15022 as peer formats, ISO 6166 (ISIN),
ISO 10962 (CFI), ISO 17442 (LEI), ISO 9362 (BIC), ISO 4217, ISO 3166.

Controls: immutable audit trail on every state change, four-eyes approval on privileged
operations, full role-based access control with segregation of duties, WORM-capable
audit export. ISO 27001-aligned from first release.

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
