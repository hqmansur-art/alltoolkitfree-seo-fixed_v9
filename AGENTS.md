<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Architecture rules
- Tool registry lives in `src/lib/tools.ts`; the home grid and generic `/$category/$tool` page read from it, so every tool must be registered there (renamed paths go in `aliases` so old URLs 301).
- Premium AI tools get their own static route files (`src/routes/<segment>.<slug>.tsx`) with UI in `src/components/premium/`; static routes win over the generic page.
- All AI calls go through `src/lib/ai-engine.ts` so the backend can be swapped in one place; Category 3 (light-tier) tools reach Hugging Face only via the single `hf-light-tools` edge function, whose tool list must match `LIGHT_TOOL_SLUGS` in `src/lib/light-tools.ts` (unit-tested).
- Light-tier runs are metered server-side in that edge function (free runs per user and per hashed IP, then `consume_tool_token('light')` credits); the browser gate never consumes light runs itself, so limits cannot be bypassed client-side.
- Category 2 (heavy-tier) tools reach Fal.ai only via the single `fal-heavy-tools` edge function; its tool list and the hidden video duration/credit rule live in `supabase/functions/fal-heavy-tools/rules.ts` and must match `FAL_TOOL_SLUGS` in `src/lib/heavy-tools.ts` (unit-tested), so pricing stays server-side.
- Heavy runs are metered server-side in that function (lifetime free runs per user and per hashed IP via `claim_heavy_free_run`, then `consume_tool_token('heavy')`; Text-to-Video is credits-only with refunds tracked in `heavy_jobs`); `consume_tool_token` never grants free runs itself.
- The AI kill-switch lives in `public.system_settings.ai_tools_enabled`, enforced by the edge function and `consume_tool_token`/`tool_quota` (-2 = paused); the super admin bypasses it and is identified by Google sign-in email only (no MFA).
- Photo Resizer UI lives in `src/components/photo-resizer.tsx`; pure crop, physical sizing and JPEG density logic live in `src/lib/photo-resizer.ts` with rule tests, keeping exports and previews consistent.
- Decode uncommon photo formats with browser-only dynamic imports, so HEIC/TIFF support does not enter SSR evaluation.

- Tools marked premium in the registry use the shared Google-identity and quota gate; other tools remain public, while AI engine calls stay simulated until replaced behind the same contract.
- Application auth uses `src/lib/app-auth.ts`: Vercel selects direct OAuth from its injected public environment settings; the managed editor preview retains its generated client and broker so production sessions never mix with preview sessions.
- Tool login destinations and user-scoped prompt acknowledgements live in `src/lib/tool-auth-state.ts`; validate destinations against the premium registry and require verified Google auth before acknowledgement, while server quota and admin checks remain authoritative.
- Shared login restoration initializes authentication only for a pending tool return and contains startup failures; premium gates handle configuration and network failures locally so public pages remain independent of auth availability.
- Group image-category tools through the stable `categoryTools` partition so always-free tools precede beta tools without changing URLs or other categories.
- public/sitemap.xml is generated from src/lib/tools.ts via `bun run sitemap`; rerun after adding tools.
- Vercel deploys via vercel.json using the Nitro vercel preset; Lovable hosting keeps the default build.
- Keep public About, pricing, refund, and contact content on dedicated top-level routes with route-specific metadata so each page has a stable, shareable URL.
