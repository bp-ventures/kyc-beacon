# KYC Beacon

An open-source, self-hostable identity verification (KYC) platform — a vibe-coded
alternative to Persona, SumSub, Onfido, and friends.

> ⚠️ **Early stage.** This is a scaffold. APIs, schemas, and structure will change.

## Why

Commercial KYC vendors are expensive, opaque, and hold your users' most sensitive
data. KYC Beacon aims to give teams a transparent, self-hosted option they can read,
audit, and run on their own infrastructure.

## Planned scope

- **Document verification** — ID/passport capture, OCR, authenticity checks
- **Face match & liveness** — selfie-to-document match, active/passive liveness
- **Hosted flow** — drop-in verification UI you can link or embed
- **Webhooks & API** — verdicts pushed to your backend
- **Case review** — dashboard for manual review and audit trail
- **Self-hosted** — your data stays on your infrastructure

## Stack

- Backend: Python
- Frontend: TypeScript / Next.js
- Deploy: systemd · nginx · uv (no Docker required)

## Status

| Area | State |
|------|-------|
| Project scaffold | ✅ |
| Hosted verification flow | 🚧 |
| Document OCR | 🚧 |
| Liveness / face match | 🚧 |
| Review dashboard | 🚧 |

## Contributing

Issues and PRs welcome. This is built in the open — expect rough edges.

## License

[MIT](LICENSE)
