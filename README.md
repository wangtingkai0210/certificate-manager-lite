# certificate-manager-lite

A lightweight, documentation-first demo for certificate lifecycle management workflows.

> **Scope note:** This public repository contains documentation and sanitized demo notes only. It does not contain production source code, private keys, passwords, real certificates, or customer data. All names, dates, and records below are placeholders.

## Why this project

Certificates fail quietly: they expire, get renewed in one place but not another, or lose their owner when a team changes. `certificate-manager-lite` documents a small, auditable workflow that helps a maintainer answer three questions at any time:

1. What certificates do we have, and where are they used?
2. Which ones expire soon, and who owns the renewal?
3. What changed, when, and who approved it?

## Concepts covered

- **Inventory** — one record per certificate, with owner, issuer, and usage notes
- **Expiry tracking** — status derived from the expiry date (see below)
- **Renewal reminders** — advance notice at configurable thresholds, e.g. 30 / 14 / 7 days
- **Audit trail** — every create, renew, revoke, or owner change is recorded
- **Safe handling** — secrets never enter version control (see Security)

## Status model

| Status | Meaning |
| --- | --- |
| `active` | Valid and not near expiry |
| `expiring-soon` | Within the reminder window |
| `expired` | Past the expiry date |
| `revoked` | Withdrawn before expiry; kept for audit history |
| `replaced` | Superseded by a renewed certificate |

## Sample record (placeholder data only)

| Field | Example |
| --- | --- |
| Name | `example-cert` |
| Issuer | Example CA |
| Subject | `example.invalid` |
| Issued | 2026-01-01 |
| Expires | 2027-01-01 |
| Owner | example-team |
| Status | `active` |
| Notes | Demo record; not a real certificate |

## Suggested workflow

1. **Register** — add a record when a certificate is issued; never attach the private key.
2. **Review weekly** — list `expiring-soon` records and confirm a renewal owner.
3. **Renew** — create the replacement record, link it to the old one, mark the old one `replaced`.
4. **Revoke** — mark `revoked` with a reason instead of deleting, so history stays auditable.
5. **Audit** — periodically check for records without an owner or with stale notes.

## Security

- Never commit private keys (`.key`, `.pem` private material), passwords, tokens, or real certificate files.
- Use placeholder domains such as `example.invalid` in examples and screenshots.
- Store real secrets in a dedicated secret manager with access control, not in this repository.
- If a secret is ever committed by mistake, rotate it immediately; deleting the commit is not enough.

## Roadmap

- [ ] Example inventory file using placeholder data (CSV / JSON)
- [ ] Reminder-threshold examples and message templates
- [ ] Checklist for renewal and revocation reviews
- [ ] FAQ for small teams adopting an inventory process

## Contributing

Issues and pull requests that improve the documentation are welcome. Please:

- Use only placeholder / sanitized data in examples.
- Keep changes focused and explain the workflow problem they solve.
- Do not include real certificates, keys, hostnames, or customer information.

## Maintenance

Maintained by [@wangtingkai0210](https://github.com/wangtingkai0210). Documentation updates, issue triage, and review of contributions happen on a best-effort basis.

## License

Released under the [MIT License](LICENSE).
