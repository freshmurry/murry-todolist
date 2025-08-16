//README.md

# Murry TODO LIST — Cloudflare Pages + D1 deployment

Files:
- index.html
- manifest.json
- service-worker.js
- d1_schema.sql
- wrangler.toml
- functions/api/register.js
- functions/api/login.js
- functions/api/tasks.js
- functions/api/share.js (optional, SendGrid example)

Deployment steps:
1. Create a Cloudflare Pages project and connect to your repository.
2. Create a D1 database in Cloudflare Dashboard. Name it "TODO-LIST" (or update wrangler.toml accordingly).
3. Add the D1 binding to wrangler.toml (already provided).
4. Add repository files with structure:
   - root: index.html, manifest.json, service-worker.js, d1_schema.sql, wrangler.toml
   - functions/api/: register.js, login.js, tasks.js, share.js
5. If you plan to use server-side email (share.js), set SENDGRID_API_KEY in Pages -> Settings -> Environment variables.
6. Deploy the Pages site.
7. Visit site, click Login / Register to create user. When you register, the client will register the device with the server and start syncing encrypted tasks to D1.

Security & notes:
- The password never leaves the client. Encryption/decryption happens client-side.
- Device token acts as API key stored locally on the client. If compromised you can rotate/revoke on server (implement revoke endpoints).
- Push notifications are local / service-worker based. For cross-device push, implement Web Push + VAPID.