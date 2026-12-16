# DEPLOY.md — Birdfries Taste Of Home Cafe (t_dae59116)

## Deploy receipt — 2026-12-16
- Platform: Railway, workspace "Ramon Leon's Projects", fleet co-host project `d26b7ebe-7e42-4325-90b8-0d5a9c8479ff` (onsmalltalk-fleet-5)
- Service: `birdfries-taste-of-home-cafe` id `b8e1809a-fe13-4791-8173-b63f388f41d7` (created via GraphQL serviceCreate)
- Demo origin: https://birdfries-taste-of-home-cafe-demo.up.railway.app (domain 91df6e5e-d451-4e16-b9f3-77a63c6777d0, renamed from -production)
- Pitch subdomain (wildcard router): https://birdfries-taste-of-home-cafe.onsmalltalk.com — map entry live in wildcard-router map.json (206 slugs), router redeployed 1bbce5b7 SUCCESS; **cert-gated**: *.onsmalltalk.com wildcard cert not yet issued at build time (edge serves *.up.railway.app default; sibling be-mi-sea same state). Issuance owned by card t_0294f820 + waker 5a2a379b (~12-18 23:00 PT LE window). Hold the send until it reads valid.
- Deploys: initial 8448b286 → var-triggered redeploy 3048cc7b → gallery inject e4bf5428 → photo recompress d723b66c → phone-mangle fix 577409db (all SUCCESS)
- railpack.json: node provider pin (startCommand `node server.js`) — staticfile-trap guarded
- BREVO_API_KEY set (89-char xkeysib value); relay proof: POST /contact → 303 → /thanks, log `MAILSENT {"to":["jarvis+websites@onsmalltalk.com"]}`
- Git: github.com/gnaritas/birdfries-taste-of-home-cafe (public)

## Proofs (2026-12-16, post phone-fix)
- _verify.py: PASS 0F/0W, 9 pages, max page 368KB (<500KB cap), identical NAP footers
- curl walk: / /menu /breakfast /catering /about /contact /privacy all 200; /nope 404; x-robots-tag noindex present; /open pixel 200 image/gif 43B
- utm GET 200; funnel lines canonical shape (OPEN/CLICK/CONTACT with JSON + ISO ts)
- RENDER-SWEEP PASS 2026-12-16: 9 pages × 2 viewports (1280/390), DOM gates PASS (zero overflow, zero console errors), vision CLEAN ×4 (desktop sheet, mobile sheet, home desktop full-res, contact mobile full-res); shots in shots/

## Photos (photos-first ruling)
- GBP harvester shop_photos.py: fid 0x89ad3591a0ef8513:0x28c05989e7176bf7, matched "Birdfries Taste of Home Cafe", 22 E Main St — 6/10 usable, receipt photos/photos_receipt.json
- Vision-checked: all 6 frames cafe food, no signage mismatch
- Gallery injected: 4 photos (shop_photos_inject.py), recompressed to normal quality (94.8/63.0/110.3/94.5 KB = 363KB)

## Bank status
BUILT + DEPLOYED + pitch-staged (PITCH_BODY.md, v7 subject, founder bundle $249 + $39/mo, t1 token birdfries-taste-of-home-cafe-t1). NOT pitched — send owned by send-seat/wave lane; registry guard clear (cast + gp_card rows only, 2026-12-15). tz America/New_York seeded.