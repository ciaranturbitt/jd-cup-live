GW13 RELEASE - 30 November 2026

This package is based on the latest uploaded repository ZIP. It consolidates the NEWER root website (Google sign-in, chat, round archives) into the nested jd-cup-live directory that your current Netlify base setting uses.

In GitHub open jd-cup-live/ (the nested folder) and replace/upload its public/, netlify/, netlify.toml and package.json with the contents of the jd-cup-live/ folder in this ZIP. Keep the same folder structure. In particular upload the public/rounds/ folder and all netlify/functions/ files. Do not upload the ZIP itself.

Netlify: Base directory jd-cup-live; publish public (from netlify.toml); functions netlify/functions. The root-level duplicate website can be cleaned later, but do not delete it during this deployment.

GW13: Quarter Finals, 4 fixtures, 1 Dec 2026 20:00 UTC kickoff; 4 Dec 2026 13:00 UTC Full Time. No GW12 archive is created. Earlier rounds are retained.

IMPORTANT: This ZIP does not delete database comments or alter Supabase. Preserve existing Netlify environment variables, including Google auth configuration. Check deployment and test Google login/chat, historical rounds, scores and mobile layout before sharing.

No live deployment or Supabase integration test has been performed.
