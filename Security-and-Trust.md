# Security and trust

SimSoar v0.6.0 uses layered controls around identity, uploads, private content, integrations, simulator data, and real-flight planning. These controls reduce risk; they do not make simulator results infallible or turn SimSoar into an approved aviation-data source.

## Account and access

- Authentication and MFA are provided by the configured identity provider.
- Website permissions and external OAuth permissions are separate.
- External clients receive only explicitly consented, revocable scopes and never receive your SimSoar password.

## Flights and private content

- Uploaded IGC files are validated, bounded, hashed, checked for duplicates, and assigned to the authenticated pilot profile.
- Private and moderated flights and images are not exposed through public caching.
- Visibility defaults and moderation still matter: review a flight before publishing it.

## Authenticity evidence

Approved companion clients may submit signed, revisioned evidence. SimSoar displays missing, incomplete, invalid, unsupported, or verified states and preserves moderator decisions and appeals. Evidence increases confidence but cannot prove that no human manipulated a simulator or its environment. SimSoar does not automatically disqualify a pilot from an automated finding.

## Companion and task packages

The companion is optional; the web application remains usable without it. It operates only on exact directories approved by the user, validates task-package paths, sizes, compatibility, and hashes, and requires a separate confirmation for each upload. It does not execute downloaded scripts or arbitrary commands and does not store account passwords or OAuth tokens. Updates must match an Ed25519-signed manifest, and replaced files receive rollback backups.

## Sim2Real limitation

Sim2Real review and exports are planning aids. Missing or stale data never produce a passed check. Airspace, terrain, aerodromes, weather, NOTAMs, aircraft limits, pilot qualifications, and local rules must be reviewed from current official sources before a real flight.

## Reporting a vulnerability

Please use the private [GitHub security advisory form](https://github.com/Alvestrasza/SimSoar/security/advisories/new). Do not post passwords, tokens, private flight data, or operational logs in public issues.

The sanitized engineering evidence is available in the repository's [v0.6.0 security review](https://github.com/Alvestrasza/SimSoar/blob/main/docs/security-review-v0.6.0.md).
