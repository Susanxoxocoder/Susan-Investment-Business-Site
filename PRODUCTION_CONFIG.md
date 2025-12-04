# Production Configuration Checklist

- Set ENV variables and secrets (do not commit keys).
- Ensure HTTPS is enforced (Netlify provides Let's Encrypt).
- Enable CDN and HTTP/2/3 (Netlify handles this).
- Backups: store important data off-site (S3, Google Drive).
- Logging & Monitoring: enable Netlify alerts and uptime monitors.
- KYC/AML flows must be handled by secure backend services (do not store PII in static files).
- Regular vulnerability scanning and dependency updates.
