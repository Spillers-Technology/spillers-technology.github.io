# spillerstech.us

**Spillers Technology** is Joseph “Joey” Spillers’ independent software studio
in Indianapolis. Clients can hire Joey for a one-hour IT consultation. Hands-on
work and training are optional and scoped separately.

The homepage uses satin-black surfaces, warm ivory, champagne accents, and real
product screenshots. It shares the visual identity of Joey’s
[personal portfolio](https://spilloid.github.io).

## Page structure

1. **Consulting** — one paid hour with Joey, five example questions, and an email request. Agree on the fee before scheduling.
2. **Custom work and training** — workshops, integrations, MCP tools, and help with deployment.
3. **About** — Joey’s background and how he works with a team.
4. **Software** — AnchorDesk, ComFlow, Partner Center Bridge, and kvm-it with screenshots, maturity, and source links.
5. **Workshop** — NetViz, RetroSpool, OpsQuest, PortGlass, flyw8t, SpoolSmith and tuldMi, followed by Corporate-Simulator and SpillerMug.
6. **Contact** — a short email prompt, public source, and the ComFlow demo line with a recording notice.

Use GitHub’s `/releases/latest` for stable downloads. For a prerelease or a specific
asset, check which release actually contains it. The OpsQuest APK link points to
the release with the Android build. Check each repository’s license before
describing a project as open source. The four featured products use MIT.
SpillerMug uses BSD-2-Clause.

## Product positioning

- **AnchorDesk** — self-hosted service desk with project contracts, SLA targets and device-linked tickets.
  Jira sync is beta. ConnectWise, NinjaOne and Datto are alpha.
- **ComFlow** — self-hostable or multi-tenant voicemail review and ticket handoff.
- **Partner Center Bridge** — Windows workbench or shared server for Microsoft 365. Tenant audits are beta.
- **kvm-it** — bench KVM for BIOS and installer access. Joey uses it in daily support work and distributes it to coworkers.
- **NetViz** — site-scoped discovery, managed probes and read-only inventory export to AnchorDesk.
- **RetroSpool** — pre-1.0. The capture and rendering pipeline, operator console, and
  submission intake work. Automatic queue polling and S3, SFTP, and FTPS delivery are planned.
- **OpsQuest** — public trial (Android APK on GitHub Releases).
- **PortGlass** — pre-1.0. A signed Windows build provides access to one approved device through a site probe.
- **flyw8t** — public prerelease with Windows site enrollment, device activity and attended screenshot permissions.
- **SpoolSmith** — copy and review Windows printer setups or package them for Intune.
- **tuldMi** — searchable transcripts with optional audio playback. Mac support is in preview. The app does not encrypt stored history.
- **Corporate-Simulator** — pre-1.0 meeting replay and human-authored motions and founder drafts. Live model seats are planned.
- **SpillerMug** — playable browser game.

## Files

- `docs/` — static files served by GitHub Pages from `main:/docs`.
- `docs/index.html` / `docs/style.css` — the homepage, served without a build step.
  Cloudflare can cache the CSS for four hours. When the stylesheet changes, update
  its `?v=` value in `docs/index.html` with the first 12 characters of
  `git hash-object docs/style.css`. Check the published homepage with a normal reload.
- `docs/assets/apps/` — each product's icon at 192 px, shown in a shared tile (`.appTile`); products without a mark get a monogram (`.appMono`). Check the version labels and download links on product cards after each release.
- `docs/assets/` — product screenshots (AnchorDesk, ComFlow, Partner Center Bridge, NetViz, kvm-it), the social card, and dependency-free
  interaction scripts.
- `docs/privacy.html` — plain-language disclosure for website replay and the
  ComFlow demo line.
- `docs/404.html`, `docs/robots.txt`, `docs/sitemap.xml`, and `docs/CNAME` —
  production recovery and search basics.

## Local use

```sh
python3 -m http.server 4173 --directory docs
```

Then open <http://127.0.0.1:4173>.

## Content guardrails

- Use **Spillers Technology** and **independent software studio**. Add “LLC” only
  after legal formation is effective, then update the legal identity everywhere
  together.
- Joey's personal projects belong on [spilloid.github.io](https://spilloid.github.io),
  not here, unless the operator moves one into the product line.
- Prefer direct release, source, or documentation links over unsupported metrics.
- Keep copy plain: no superlatives, no repeated claims, one sentence where one will do.
- Keep product maturity explicit and avoid guarantees broader than the underlying
  implementation.
- Screenshots use synthetic demo data; never publish tenant, customer, credential,
  or internal-topology data.
- The OpenReplay recorder (also used on spilloid.github.io) is loaded from OpenReplay's delivery network and sends
  data to the configured Spillers Technology ingest endpoint. Input values, email
  addresses, and numbers are configured to be obscured; the privacy page must stay
  linked whenever replay is enabled.
