# Post-quantum cryptography (PQC) notes

Documentation-only note from the fleet PQC readiness audit for `lukxban/umami`. **No algorithm or crypto implementation changes in this PR.**

## Allowlist

Allowed public-key algorithms for new work in this fleet:

- NIST **P-384**
- **RSA-3072**
- **ML-KEM\***
- **ML-DSA\***

Do **not** hand-roll cryptography. Prefer library and platform config upgrades.

## Audit findings (this repository)

| Severity | Category | Algorithm | Location | Notes |
|----------|----------|-----------|----------|-------|
| — | — | — | — | **No non-allowlisted public-key algorithms flagged** in the PQC inventory pass (tree path scan + spot content checks). |

Session auth uses `jsonwebtoken` with a string secret (HMAC default) plus AES-256-GCM wrapping in `src/lib/jwt.ts` / `src/lib/crypto.ts` — symmetric, not public-key. Deploy surfaces (`Dockerfile`, `docker-compose.yml`, `netlify.toml`) do not pin TLS hybrid KEX or ML-DSA; production HTTPS remains classical platform default until hosts enable hybrid groups.

**Allowed algorithms present in-repo:** none observed (P-384 / RSA-3072 / ML-KEM / ML-DSA).

Evidence: project store `internal/pqc/repos/lukxban__umami.md`; fleet report `docs/pqc-readiness-audit.md`.

## Next steps

1. **Hybrid TLS (KEX first)** — Prefer TLS 1.3 hybrid key exchange (**X25519MLKEM768**) on the reverse proxy / host / Netlify edge that terminates HTTPS for this app, when the platform supports it.
2. **Hybrid SSH** — If/when SSH deploy is used, prefer OpenSSH **mlkem768x25519-sha256**; interim allowlisted stopgaps only: P-384 or RSA-3072.
3. **ML-DSA** — After hybrid KEX, plan **ML-DSA** (or hybrid) for certificates, artifact signing, and any future asymmetric app signatures when CAs/vendors support it.

This file is intentionally short. Migration code changes wait on explicit go-ahead and must not invent crypto.
