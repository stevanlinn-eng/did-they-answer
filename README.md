# Did They Answer?

**Who's leaving you on read?**

Did They Answer? is an open-source, nonpartisan tool to contact your elected officials, and a public record of whether they answer. Residents log a contact with an official's office (email, call, web form, visit), whether and when the office replied, and how helpful the reply was. Every official gets a grade and a shareable card, and the headline number is their **Left on Read score**: the share of contacts that never got a real reply.

Write to an official right from the site and the conversation is tracked automatically: when they answer, or don't, it counts.

Every report shows its receipts: how strongly it's verified. Every report can be challenged, including by the office itself.

## Status

Pre-launch. The first release covers officials taking office in January 2027:

- Michigan House (110) and Michigan Senate (38)
- Michigan's U.S. House (13) and U.S. Senate (2) members
- All 50 governors

The data model is nationwide from day one, so adding states means loading data, not redesigning.

## How verification works

| Level | How | Counts toward grade |
|---|---|---|
| Confirmed | You CC or forward your email to a personal verification address; the system checks it went to the official's real office address. Forwarding the reply measures response time automatically. | Full |
| Proof reviewed | A screenshot (call log, web form confirmation) checked privately by a moderator, then deleted | Full |
| Self-reported | No proof attached | Half |

Plus: a verified-constituent badge (address matched to districts and never stored), one person per account, rate limits, and a public challenge system for offices and users. See [docs/SPEC.md](docs/SPEC.md).

## Grades

50% reply rate, 30% speed (full marks within 3 days, zero at 30), 20% helpfulness. No grade until there are at least 3 weighted reports.

## Licenses

- Code: [GNU AGPL-3.0](LICENSE). Anyone can use or fork it, and hosted copies must stay open source.
- Data: [CC BY 4.0](DATA_LICENSE.md). Free to reuse with credit.

## Contributing

Contributions are welcome, especially roster data for other states. A contribution guide is coming before launch.
