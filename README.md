# Migrant Health Intelligence System (MHIS)

**SIH25083 — Portable Migrant Health Record Linkage and Continuity-Risk Assistant**

MHIS is a research prototype for continuity of healthcare across state boundaries. It combines patient identity resolution, consent governance, longitudinal records, clinical retrieval-augmented generation (RAG), and signed QR health passes.

[Live demonstration](https://mhis-omega.vercel.app/)

> Research/demo only. Use synthetic records. Not clinically validated or approved for patient care.

## Architecture

React + TypeScript + Vite frontend → Express API (Vercel serverless) → Firebase Authentication and Firestore. The API performs authorization, consent filtering, clinical retrieval, Gemini integration and QR signing.

## Local development

Prerequisites: Node.js 22 and npm.

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Configure Firebase and server-side Gemini credentials as described in the deployment report. Never commit service account credentials, signing keys or Gemini secrets. Use an isolated synthetic-data environment.

## Verification

```sh
npm run lint
npm run build
NODE_ENV=test npx tsx --test src/lib/*.test.ts
```

See [RAG validation](PHASE_5_4_LIVE_RAG_VALIDATION.md) and [Vercel deployment](PHASE_5_6_VERCEL_DEPLOYMENT_REPORT.md) for historical results and configuration. Historical local results do not establish current production readiness.

## Release gates

- Test Firestore rules against the emulator, including cross-patient consent, risk field writes and audit forgery.
- Verify patient registration and all role workflows with the tightened rules.
- Verify live authenticated RAG, evidence grounding, consent revocation and QR replay protection in staging.
- Validate entity matching and risk prediction on independent data.
- Complete accessibility, privacy and clinical safety review before any real-world use.

## Security

Report suspected vulnerabilities privately to the repository maintainer. Do not include patient data or credentials in public issues.
