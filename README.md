# AllToolkitFree

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/041bb8ec-77ac-4de6-89ba-7e8862c59739).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

## Vercel production replacement

1. Keep `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel's Production environment (a public `VITE_SUPABASE_PUBLISHABLE_KEY` is also supported). These must describe the same production backend. Vite embeds public variables at build time; redeploy after changing them. Never expose service-role keys or Google client secrets through `VITE_` variables.
2. The included `vercel.json` builds with `NITRO_PRESET=vercel`, which selects direct production Google OAuth. No `/~oauth` endpoint or Lovable broker is used for Vercel login. The managed editor preview retains its separate supported login mechanism; generated integration files are not modified.
3. Enable Google on your production authentication service using your own Google OAuth credentials. In Google Cloud, authorize the callback URL shown by that service. In the service's redirect allowlist, add your deployed site's origin and tool paths (or its documented same-origin wildcard). Login returns to the public tool URL, where the SDK completes the session before access is checked.
4. Your external backend needs the existing profiles/credits schema, quota functions and policies in `drizzle/migrations/0000_credits_and_profiles.sql`. Review and apply it to that backend if not already present. This ZIP does not migrate users, credits, or provider settings. Failed account/quota checks keep tools locked instead of granting access.
5. Both AI Regex Generator and AI SQL Query Builder now use the same Google login and light-tier quota gate as the other premium tools. Their AI logic remains the existing simulation, not a new Hugging Face API integration. Client UI gates do not replace backend authorization for any future private AI endpoint.
6. Run `npm test` and deploy. Verify a real Google login on your production domain and confirm both tools open for that Google account. Production credentials/provider settings cannot be verified from the editor preview.

The source distribution omits `.env`, dependencies, repository metadata, and generated build output.

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```


## Deploying the AI tools update (one time)
1. Supabase → SQL Editor: run `drizzle/migrations/0001_admin_switch_ip_limits.sql` (same file is in `supabase/migrations/`).
2. Deploy the edge function: `supabase functions deploy hf-light-tools --no-verify-jwt --project-ref gacvkxuodehklthxtfer`
   (it reads the existing `HUGGINGFACE_API_KEY` secret; optional `HF_TEXT_MODEL`, `HF_VISION_MODEL`, `IP_HASH_SALT`).
3. Supabase → SQL Editor: run `drizzle/migrations/0002_fal_heavy_tools.sql` (Category 2 Fal.ai limits + video credits).
4. Deploy the Fal.ai edge function: `supabase functions deploy fal-heavy-tools --no-verify-jwt --project-ref gacvkxuodehklthxtfer`
   (it reads the existing `FAL_KEY` secret; optional `IP_HASH_SALT` and model overrides `FAL_ERASER_MODEL`, `FAL_UPSCALER_MODEL`,
   `FAL_IMAGE_MODEL`, `FAL_HEADSHOT_MODEL`, `FAL_THUMBNAIL_MODEL`, `FAL_VIDEO_MODEL`).
5. Redeploy on Vercel as usual — no Vercel environment variables change.
