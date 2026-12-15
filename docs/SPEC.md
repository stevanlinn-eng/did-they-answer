# Did They Answer?: product and data spec

## What it is
A way to contact your elected officials, plus a public, open-source record of how elected officials handle constituents. Residents log a contact (email, call, web form, visit), whether and when the office replied, and how helpful it was. Each official gets a response grade. Every report shows how strong its evidence is, and every report can be challenged.

## First release
Everyone taking office in January 2027: the Michigan House (110) and Senate (38), Michigan's U.S. House (13) and U.S. Senate (2) members, and all 50 governors. Outgoing officials are not included.

## Nationwide-ready data model
- Places use Open Civic Data division IDs (e.g. `ocd-division/country:us/state:mi/sldl:63`), so adding a state means loading data, not redesigning.
- `jurisdictions`: country and states
- `offices`: governor, state upper and lower chamber seats, U.S. House and Senate seats, each tied to a division ID
- `officials`: one row per person, with outside IDs (Open States, Bioguide)
- `terms`: official + office + start/end dates. Reports attach to a term, so a record follows a person across offices
- `office_contacts`: official email addresses and domains, phones, web forms
- `users`: email-confirmed accounts; verified district IDs only, never home addresses
- `reports`: contact date, method, topic, reply status, reply date, resolved, stars, short text, evidence level, status
- `evidence`: forwarded-email metadata or screenshot review record (screenshots deleted after review)
- `challenges`: challenger, reason, status, outcome, dates
- `office_accounts`: verified office staff accounts
- `moderation_log`: public record of every decision, with no personal data

Sources: Open States (state legislators), unitedstates/congress-legislators (Congress), official state sources and certified results (governors, members-elect).

## Contact tool and automatic counting
- Every profile has tap-to-call, email, web form links and office addresses.
- **Write from the site:** sent from "Name via Did They Answer" to the office, with Reply-To set to the sender's personal tracking address. The reply is forwarded to the sender and logged automatically (Confirmed, reply time measured). No reply after 14 days counts as left on read.
- **Send from your own email:** pre-filled with the tracking address in BCC; counted the same way.
- **Guardrails:** real name and verified district required, 1 message per official per user per week, mass blasts throttled, message bodies not stored after delivery.

## Verification
1. **CC-us email verification.** Each user gets a unique address (`r-xxxx@verify.<domain>`). CC it or forward your sent email; the system confirms it went to the office's official address and records the date. Forwarding the office's reply measures response time automatically. Only addresses and dates are kept; message bodies are discarded.
2. **Screenshot proof** for calls, web forms and visits, reviewed privately by a moderator, then deleted.
3. **Constituent check.** Address matched to districts with the free U.S. Census geocoder; only district IDs saved.
4. **One person, one account.** Email confirmation, rate limits (3 reports per official per month), automatic flags for bursts from new accounts or one network.
5. **Challenges** (below).

Evidence levels: Confirmed and Proof reviewed count fully toward grades; Self-reported counts half.

## Challenge system
- Offices claim an account by confirming an email at an official government domain.
- Offices can reply publicly to any report and challenge one with a stated reason.
- Reports with Confirmed or Proof evidence stay up while a moderator reviews the challenge.
- Self-reported reports are hidden during review; the reporter has 7 days to add proof, or the report is removed.
- Any user can flag a report for breaking the rules. Reporters can appeal a removal once.
- Every outcome is published in the moderation log. Patterns of bad-faith challenges are noted publicly.

## Grading
Headline: **Left on Read score**, the share of counted contacts with no reply, only a form letter, or still waiting after 14 days.
50% reply rate, 30% speed (full marks within 3 days, zero at 30 days), 20% helpfulness stars, weighted by evidence level. No grade until 3 or more weighted reports.

## Stack
Static frontend, Postgres with row-level security, email login, file storage for temporary evidence, server functions for inbound email verification and grade computation. Nightly public data export under CC BY 4.0.
