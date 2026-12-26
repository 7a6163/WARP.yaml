# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Cloudflare Worker (also deployable as Pages advanced mode) that registers Cloudflare WARP credentials and serves them as a Mihomo/Clash YAML, Shadowrocket, or Surge subscription, plus a small admin panel. There is no `package.json`, build step, linter, or committed test suite.

## Commands

```sh
npx wrangler dev                 # local server; reads .dev.vars (cp .dev.vars.example .dev.vars, set ADMIN)
npx wrangler deploy              # needs your own KV id in wrangler.toml and `wrangler secret put ADMIN`
npx wrangler tail                # production logs, including the one `[vpngate] {json}` line per YAML /sub
node --check _worker.js          # syntax check; works for admin/*.js too
```

**Local edits to `admin/` do not show up in `wrangler dev` by default**, because the worker proxies them from GitHub `main`. To see them, serve the folder and override the source in `.dev.vars`:

```sh
python3 -m http.server 8123 -d admin        # with ADMIN_RAW_BASE=http://localhost:8123 in .dev.vars
```

**Checks without wrangler:** `_worker.js` imports directly into Node as ESM. The default export takes `fetch(request, env)`, so a script can pass a `Map`-backed `KV` mock and stub `globalThis.fetch`. The named exports at the bottom of the file exist for such scripts (`clearKvCache` and `clearLoginFailures` reset module state between cases). For authenticated calls, use the `key` returned by `/api/login` as the `X-Auth-Key` header, from the same hostname and User-Agent (the key is a hash of both plus `ADMIN`). `test/`, `tools/`, `demo/`, and `api/` are gitignored, so anything put there stays local; code comments that cite `demo/...` refer to files not in the repo.

## Architecture

`_worker.js` is the entire backend: one zero-dependency ESM file in numbered sections (use the `/* --- N. title --- */` banners to navigate). It must stay a single file, since users deploy by pasting it into the Cloudflare editor.

**`/sub` flow** (`handleSub`): check token against KV → load WG and MASQUE credentials → `resolveEndpoints` → branch on User-Agent. `shadowrocket` gets base64 `wg://`/`masque://` links; `surge` gets a full managed profile with only the AmneziaWG endpoints as plain WireGuard (Surge has no AmneziaWG, CONNECT-IP MASQUE, or OpenVPN); everything else gets YAML rendered from `MIHOMO_TEMPLATE`, with VPN Gate OpenVPN landing nodes from `loadVPNGatePool`. IPv6 clients also get nodes from each protocol's `ipv6s`. All branches share `expandEndpoints`; YAML and Shadowrocket must keep the same WARP nodes, order, and names. `/stats` (`统计节点数`) must count by the same expansion rules.

**Endpoints exist in two places:** `CFG.endpoints` in `_worker.js` is the fallback; `admin/ips.json` is fetched on every request and overrides it per protocol key. The shared `MASQUE` key is the legacy form: it drives H3, and also H2 when the remote file has no `MASQUE_H2`. Keep it, as older deployments only read that key.

**Template rendering** (`renderMihomoConfig`) replaces four `__PLACEHOLDER__` tokens line by line, skips comment lines, and throws if any remain. Group names such as `🚀 节点选择` are hardcoded in both the template and the JS (`renderLandingProxies`, `VPNGATE_DIALER_PROXY`), so rename them together.

**KV:** the binding must be named `KV`. Only the credential keys (`warp:wg:v1`, `warp:masque:v1`) go through the in-isolate cache. `auth:subToken` must stay uncached so a token reset takes effect immediately, and `vpngate:pool:v2` must stay uncached because each YAML request reads and overwrites the stock. Login-failure counts are in isolate memory only, never KV.

**Admin panel** (`admin/`): framework-free HTML/CSS/JS. `login.html` is served unauthenticated and cannot load `/admin/app.css`, so its styles are inlined; keep its design tokens in sync with `app.css`. `fallbackLoginHtml()` in `_worker.js` is a separate built-in login page, used when the upstream fetch fails.

## Constraints

- **Merging `admin/` to `main` is a live release to every deployment using the default `ADMIN_RAW_BASE`**, while users update their `_worker.js` on their own schedule. Panel and `ips.json` changes must therefore work with older workers; don't change the request contract from the frontend.
- The registration entry hosts (`REG_PROXIES`) are internal: never put them in responses, error messages, logs, comments, or docs.
- Only `/api/keys` may return private keys or device tokens. `/sub` failures return a bare 404 with no reason, and `/sub` must not touch KV before a non-empty token is present.
- VPN Gate and `ips.json` failures must never fail a subscription; they degrade to KV stock and `CFG.endpoints`. An upstream failure must not overwrite the KV stock.
- Per-device AmneziaWG obfuscation values are derived by hash from private key + endpoint, so the same node gets the same values on every fetch; don't randomize them. Keep `s1/s2 = 0` and `h1..h4 = 1..4`, which WARP requires.
- `admin/*.js` uses `var`/`function` style with no arrow functions or modules (`async`/`await` is used).

## Conventions

- Comments, UI text, and commit messages are in Chinese; commits use conventional prefixes (`feat: …`, `fix: …`). Some function names are Chinese too.
- Work lands on `alpha` and is merged to `main` by PR.
- `README.md` documents behavior in detail (node counts, naming, routes, KV keys, known client limits). Update it when changing any of these.
