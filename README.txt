NETLIFY FUNCTIONS RUNTIME UPDATE

This fixes the failed deployment caused by the combined 4 KB environment-variable limit.
Prepared from the latest public main branch of hfjballard-source/hfjballard.github.io on December 3, 2026.

UPLOAD INSTRUCTIONS
1. Unzip netlify-runtime-update.zip on your computer.
2. Open your website repository on GitHub at its main folder (where package.json already lives).
3. Choose Add file > Upload files.
4. Drag in package.json, package-lock.json, and the netlify folder from this update.
   Keep the folder structure. Do not upload the ZIP or the enclosing netlify-runtime-update folder.
   If your browser does not accept folders, upload the two package files at the root, then open
   netlify/functions in GitHub and upload all 12 .mjs files there.
5. Commit all of these changes together, using a message such as Update Netlify Functions runtime.
6. Wait for Netlify's new production deployment to say Published.
   If automatic deployment does not start, use Deploys > Trigger deploy > Deploy site.

WHAT TO KEEP
Keep your existing netlify.toml, server files, book settings, signed pages, and all Netlify environment variables.
No plan upgrade, new API keys, database changes, or local installation commands are needed.
Netlify installs the added official dependency automatically during the build.

AFTER PUBLISHING
- Check the store loads and the newly enabled book is available.
- Request a fresh library code, sign in, and try a download.
- Check the pixel shop still opens and the signing menu still loads.
- Confirm sync-sheet and sync-newsletter retain their five-minute schedules in Netlify's Functions area.
- A new purchase or a resent existing Stripe notification should return HTTP 200; confirm the book appears
  in the library and its Google Sheet row syncs. Avoid paying for a purchase just to perform this check.

CONTENTS (14 replacement files)
package.json
package-lock.json
netlify/functions/access.mjs
netlify/functions/catalog.mjs
netlify/functions/checkout.mjs
netlify/functions/community-config.mjs
netlify/functions/download.mjs
netlify/functions/giveaway.mjs
netlify/functions/library.mjs
netlify/functions/newsletter.mjs
netlify/functions/sign-book.mjs
netlify/functions/sync-newsletter.mjs
netlify/functions/sync-sheet.mjs
netlify/functions/webhook.mjs

TECHNICAL NOTE
Uses Netlify's official @netlify/aws-lambda-compat 2.0.4 adapter as the default export.
Existing handlers become internal functions. Their business logic and endpoint names are unchanged.
The default export runs on the modern runtime despite the adapter's compatibility name.
The existing schedules remain in netlify.toml.
Docs: https://docs.netlify.com/build/functions/api/#withlambda

LOCAL VALIDATION
All 12 entry points loaded and bundled for Node 22; no legacy handler exports remain.
HTTP method checks, library authentication guard, origin rejection, malformed JSON, simulated OTP sending,
visitor config, signed JSON and binary Stripe payloads, signature tampering rejection, and both scheduled
jobs with simulated empty queues passed. No real service writes or production deployments were performed.
Production deployment and live-service checks still need to be completed after uploading.
