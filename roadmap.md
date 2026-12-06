# Vercel authentication and tool updates
- [ ] Day 4: Refresh homepage headline, Cloud AI brand wording, and golden search border.
- [ ] Day 4: Add readable sign-in/admin notices, pricing checkout buttons, and signed-in credit badge.
- [ ] Day 4: Verify the Day 3 image-removal changes remain intact and validate the homepage, pricing, tests, and build.
- [ ] Day 2: Create the About page with route metadata, footer link, and sitemap entry.
- [ ] Day 2: Add three-step usage guides and tool-specific input/output examples above related tools.
- [ ] Day 2: Add per-tool SoftwareApplication and FAQPage structured data with canonical URLs.
- [ ] Day 2: Verify the About route, sitemap, tests, build, and tool-page preview.

- [x] Day 1 homepage content: center the requested headline, add instant search and category filters, and add the overview plus four FAQs.
- [x] Verify the homepage interactions, run the production build, and package `alltoolkitfree-v9-day1.zip` without `.git` or `node_modules`.

- [x] Use direct Google OAuth and production environment settings on Vercel; production provider settings remain unverified outside this workspace.
- [x] Add the upscaler badges and place free image tools before premium tools.
- [x] Require Google login for Regex Generator and SQL Query Builder; verified signed-out inputs are inaccessible.
- [x] Run all 50 tests, verify desktop/mobile layouts, and prepare the inspected source ZIP.
- [ ] Verify real Google login on Vercel — blocked by unavailable production deployment/session access.

## Requested ZIP corrections
- [x] Return Google login to the requested tool and retain a user-scoped per-tool unlock.
- [x] Move Supercomputer early in the homepage title and description, including social tags.
- [x] Run regression tests and inspect the revised distribution ZIP.

## Deployment crash repair
- [ ] Reproduce the new global authentication startup failure and add regression coverage.
- [ ] Keep public pages available and contain configuration/network failures in tool sign-in.
- [ ] Verify homepage and every tool in a production build, then inspect and deliver a new ZIP.
- [ ] Verify real Google OAuth and production quota reads — blocked by unavailable production Google session/provider access.

## Requested Paddle, content, and sitemap updates
- [x] Correct the Google sign-in wording and header badge text.
- [x] Add pricing, refund-policy, and contact pages with route metadata.
- [x] Add dynamic tool overview and FAQ content above related tools.
- [x] Update footer links and include the three new pages in the sitemap.
- [x] Verify routes, sitemap, tests, and preview without changing existing tool integrations.

## Admin controls, Hugging Face light tools, IP limits
- [x] Super admin signs in with Google only (no MFA/QR).
- [x] Header "AI Tools: ON/OFF" switch for the super admin; paused message for regular users.
- [x] Subscription plans popup opens automatically at 0 runs/credits.
- [x] One `hf-light-tools` edge function powers all 16 Category 3 tools with HUGGINGFACE_API_KEY.
- [x] 2 free runs per 24h per user and per IP, then 1 credit per run.
- [ ] Live Hugging Face replies and real IP limits — need the SQL update and edge function deployed to the production Supabase project.

## Category 2 (Fal.ai) tools
- [x] One `fal-heavy-tools` edge function powers Magic Eraser, Upscaler, Text-to-Image, Headshots and Thumbnails with FAL_KEY.
- [x] Lifetime 2 free runs per user and per IP, then 1 credit per run; plans popup at 0.
- [x] Text-to-Video is paid-only; server picks 5s (1 credit) or 10s (2 credits); credits used/left shown beside the video.
- [ ] Live Fal.ai results and real IP limits — need 0002 SQL and the edge function deployed to the production Supabase project.
