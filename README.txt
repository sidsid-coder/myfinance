MyFinance v3.0 — Cloud preview (stage 2)

Before deployment: export a full backup on your iPhone. Keep it private.
Upload only index.html, app.js, sw.js, manifest.json and icon.png to the existing repository root. Commit and refresh after GitHub Pages deploys. Do not upload private backups or screenshots.
The supplied project URL and publishable key are configured in app.js. Never add a secret or service-role key to public frontend code.

First sign-in: Settings > Cloud account & synchronization > Sign in / create account. Register with your email and a password of at least 8 characters. Confirm the email and then sign in. Supabase's default email service may restrict recipients; use the project owner/team email for the first test. If no email arrives, check Supabase Authentication logs; do not disable verification for public signup.
New cloud account: when the status reads Cloud ready — no records, choose Copy existing local records. The original guest/local workspace is retained. Verify transaction totals and accounts. Wait for Up to date. On another device, sign in with the same account; do not copy guest data there.
Sign out returns to the independent guest workspace. Cached signed-in records remain on the device; use separate browser profiles/devices for shared computers. No Face ID or encryption of the browser cache is implemented.

Sync: one current JSON snapshot per user in finance_backups, not an append-only backup history. Saves are queued when online and cloud checks occur on focus, reconnect and every 30 seconds while visible. Conditional updates use updated_at; if both sides changed, export backups and select a version. No automatic record-level merge. Avoid editing simultaneously in multiple tabs. Use manual JSON backups as well.

This is an intermediate release: transaction inbox is read-only and no SMS ingestion, approval, Shortcuts, password recovery UI or custom SMTP is implemented yet. Existing v2 features are retained. Live Supabase auth and cross-user access policies, real network behavior, iPhone Safari and installed PWA behavior require testing. Browser logic was exercised with a simulated backend, not live credentials.
