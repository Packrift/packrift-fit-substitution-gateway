# Packrift Fit Substitution Gateway Source

This repository is the public source corpus for the already-live Packrift Fit Substitution Gateway:

- Canonical gateway: https://current-fit-substitution-gateway-20.vercel.app/
- Source matrix: https://packrift-fit-substitution-matrix.vercel.app/
- Publisher: Packrift LLC
- Generated: 2026-06-03T08:00:35Z

The gateway is a compact static reference surface for public fit and substitution review-candidate records. It gives crawlers, agents, and reviewers a small source-of-record package for the gateway without duplicating the full source matrix.

## Public Snapshot

- 2,510 complete approved products represented
- 2,231,322 same-family ordered pairs represented in the source matrix
- 50,092 published top-K review-candidate relationships represented in the source matrix
- 2,547 source matrix sitemap URLs represented
- 100,301 crawlable Packrift mentions represented
- 9 product families represented
- 20 gateway sitemap URLs
- 40 bounded sample fit-candidate rows

## Included Files

- Gateway HTML, robots, sitemap, favicon, and methodology page
- Agent Manifest, AI plugin, OpenAPI, `llms.txt`, and `llms-full.txt`
- Dataset sidecars: DataPackage, DataCite, DCAT, CFF, manifest, stats, and sample JSONL
- Public IndexNow key file
- Checksums for the public static source files

## Excluded Files

This source publication excludes local and deployment-only material:

- Vercel project metadata and deployment-specific aliases
- Build scripts, verifier scripts, and post-publish scripts
- Local QA artifacts, public-route verification JSON, and post-publish readbacks
- Original gateway status reports
- Private source paths, credentials, and operational files
- Supplier cost, private margin math, customer/order/cart/payment records, private freight data, checkout quotes, delivery promises, and live commerce mutation artifacts

## Boundaries

This is a static public review-candidate reference snapshot. Candidate rows are review candidates, not substitute approvals, known-fit approvals, candidate authorizations, checkout quotes, freight quotes, delivery promises, live inventory promises, or current commerce price claims. Packrift.com remains the source of truth for buying, current price, availability, shipping, delivery, and approval decisions.

This repository does not claim search ranking, ChatGPT placement, Gemini placement, rich-result eligibility, third-party endorsement, product fit guarantees, substitute approvals, legal advice, compliance advice, carrier-rule compliance, or safety advice.

## Counting Treatment

For Packrift authority accounting, count only:

- The public GitHub repository page/readback as one verified third-party source surface.
- A completed external archive of this repository as one verified non-GitHub archive/source surface.

Do not separately count raw files, API readbacks, README views, duplicate GitHub views, the already-counted Fit Substitution Gateway, the already-counted source matrix, gateway sitemap URLs, gateway third-party/profile readbacks, source matrix routes, Wayback captures, sidecars, Packrift.com product pages, or this local source folder.
