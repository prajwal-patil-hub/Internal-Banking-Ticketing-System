# SOP / User Manual — Netlify-ready

Self-contained static site. One `index.html`, one `netlify.toml`, no build step.

## Preview locally

```bash
cd docs/manual
python -m http.server 8080
# open http://localhost:8080
```

Or just double-click `index.html` — it's all inline CSS, no bundler, no server required.

## Deploy — Option A: drag-and-drop (30 seconds, no account linking)

1. Go to <https://app.netlify.com/drop>.
2. Drag the **`docs/manual/`** folder onto the drop zone.
3. Netlify assigns a URL like `https://adjective-noun-123abc.netlify.app`.
4. Optional: in **Site settings → Change site name**, pick a subdomain like `success-bank-sop`.

That's it — share the URL with anyone who needs the manual.

## Deploy — Option B: connect this Git repo (auto-deploys on push)

1. In Netlify, **Add new site → Import an existing project**.
2. Pick this repository, branch `claude/analyze-and-fix-code-e1Dvq` (or `main` once merged).
3. **Base directory**: `docs/manual`
4. **Build command**: *(leave empty)*
5. **Publish directory**: `.` (relative to base)
6. Deploy. Every push updates the live manual.

The `netlify.toml` in this directory handles the publish path and sets sensible
security headers (CSP allowing Google Fonts only, no camera/mic/geolocation,
`X-Frame-Options: DENY`, strict referrer policy).

## Custom domain

Netlify → **Domain management → Add custom domain**. Point a CNAME of your choice
(e.g. `sop.internal.successbank.com`) at the `.netlify.app` host. Netlify provisions
a Let's Encrypt cert automatically.

## Updating the manual

Edit `index.html`, commit, push. If you used Option B, Netlify redeploys in ~15 s.
If you used Option A, repeat the drag-and-drop or wire up the site to the repo later.

## What's in it

21 sections covering:

- Orientation — roles, access, demo logins, keyboard & accessibility
- Daily use — Dashboard, Tickets, Comments, SLA Monitor, Escalations, AI, Audit
- Admin & ops — Users, Branches, Demo seed, AI provider configuration
- Standard workflows — ticket lifecycle, SLA pause/resume, escalation, reopen
- Reference — security & compliance, troubleshooting, FAQ

Includes a brass/forest/cream "old money" palette matching the app, a sticky
numbered TOC, a dark-mode toggle, and auto-adapts to the viewer's OS theme.
