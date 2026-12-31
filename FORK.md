# About this fork

Fork of [carneirofc/firecrawl-playwright](https://github.com/carneirofc/firecrawl-playwright),
a stealth drop-in for Firecrawl's `playwright-service` (headed Google Chrome via Patchright
under Xvfb). Everything in the upstream README still applies. Image:
`ghcr.io/fundryi/firecrawl-playwright:latest` (`linux/amd64`).

## What this fork adds

All changes are in `api.ts` (`scrapePage`) and `helpers/challenge.ts`; tests in
`helpers/challenge.spec.ts`.

| Change | Why |
|---|---|
| Waits while an anti-bot interstitial is showing ("Just a moment...", "Checking your browser", DDoS-Guard and similar), up to `CHALLENGE_MAX_WAIT_MS` (default 20000) | Firecrawl's default wait is 0, so a Cloudflare page was returned while the challenge was still running |
| Reports the status of the document it returns (the last main-frame response), not the first response | After a cleared challenge the first response is 403 and the real page is 200; callers threw away good pages |
| Retries `page.content()` while the page is navigating | Grabbing content during the challenge redirect failed with "page is navigating" |
| Clicks Amazon's "Continue shopping" checkpoint, then opens the requested URL again | The checkpoint sometimes replaces the product page; the click itself lands on the home page |
| Waits up to `SETTLE_MS` (default 1500) for a follow-up navigation when the page is not a plain 200 or is smaller than `SETTLE_SMALL_PAGE_BYTES` (default 10000) | Cookie stubs that reload themselves (for example PMC's 203 "Cookies must be enabled") |
| Logs every main-frame document response (`↪ status method url`, query strings hidden) | Makes challenge and redirect chains visible in the container log |
| Adds the challenge and settle waits to upstream's time limit per scrape | Without it a slow page that then shows a challenge ends as a 500, and the fallback never runs |
| Optional second free browser, [Byparr](https://github.com/ThePhaseless/Byparr) (Firefox based), asked before the paid services and only for Cloudflare challenges (`helpers/fallback.ts`) | Since 2026-12-30 Cloudflare's checkbox challenge no longer clears in our Chrome, while Byparr passes it from the same IP address |
| `SSRF_PROXY_PORT`: the internal-address check as a proxy for Byparr | Byparr follows redirects on its own, so a public page could send it to an internal address |
| Fallback calls stop when the caller disconnects | A request Firecrawl had given up on kept spending paid credits |
| Optional last-resort fallback to paid unblocker APIs (`helpers/fallback.ts`): only when the browser result is still a bot wall (challenge title, DataDome/PerimeterX/Amazon markers, or a small 401/403/429/503 page), and only through providers whose credentials are set, in order. Off unless configured | Some walls (DataDome) beat every free browser; a small free tier covers occasional pages |

## Fallback settings (all optional, environment only)

| Variable | Meaning |
|---|---|
| `BYPARR_URL` | enables Byparr, for example `http://byparr:8191` |
| `BYPARR_TIMEOUT_MS` | default 18000. Firecrawl moves on 30 s after its request, so lower `CHALLENGE_MAX_WAIT_MS` (for example to 8000) when Byparr is on |
| `SSRF_PROXY_PORT` | opens the checked proxy on this port. Set Byparr's `PROXY_SERVER` to it and give Byparr a Docker network without internet access. It has no login: never publish the port. Not available together with egress proxies |
| `SCRAPEDO_TOKEN` | enables Scrape.do |
| `BRIGHTDATA_API_KEY` + `BRIGHTDATA_ZONE` | enables Bright Data Web Unlocker |
| `FALLBACK_PROVIDERS` | order, default `byparr,scrapedo,brightdata` |
| `FALLBACK_TIMEOUT_MS` | per paid provider, default 90000 |
| `FALLBACK_SKIP_HOSTS` | comma list of hosts never sent to a paid provider |

Internal targets are refused before any provider is called (the upstream SSRF check runs first).

## Upkeep

- `sync-upstream` (weekly, or started by hand) merges upstream `main` and starts the image build when it changed. A conflict, or an upstream change to `.github/workflows` (the job's token may not push those), fails the job and is merged locally.
- `image` builds on every push to `main`, on demand, and weekly (fresh Chrome stable).
- No credentials, hostnames or settings of any deployment belong in this repo; configuration is environment variables only.
