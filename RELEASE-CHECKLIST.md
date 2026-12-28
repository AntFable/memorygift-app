# MemoryGift 1.4.1 clean public-source release checks

This source-only candidate is based on the reviewed V1.4.1 code, with one original people-free cake example replacing
the previous third-party cake photograph; credits and licence boundaries were updated. It is not the exact installed
Windows binary and does not include a signed installer.

- [x] Project owner approved public source and MIT for original project-owned code.
- [x] All original supplied source archive integrity checks were verified before staging.
- [x] Original cake image replaced with a new 1024 × 768 Blender render: cake, candles, dish; no people or logos.
- [x] All remaining production and synthetic test photos inspected: no recognisable people or personal media; EXIF absent.
- [x] Source and embedded JSON/HTML media inventoried; no known user data, secret/account/path indicators, profiles or private gifts.
- [x] Native test WAV is 0.5 seconds of silence, not a real voice recording. Test imagery is fictional QA material.
- [x] Separate third-party font OFL, WebView2 notices and two Wikimedia CC BY 2.0 attributions retained.
- [x] Existing 70 source test assertions and 2 added sample/credit regressions pass (72/72).
- [x] Chromium actual browser synthetic harness passed all 219 viewport/export checks, plus real 390 × 844 and 1280 × 780 views and
      export checks on the changed sample (standalone interactive HTML, static booklet, PDF; replacement image decoded and credits correct).
- [x] Exact static build output SHA-256: `0a636302088df41b10402411209b93d7030ae5d9b2e280e1a4df926378cfd0fd`.
- [x] New original cake JPEG SHA-256: `6c321ccc2224518e5e82c29eddbb4b4ffae71ce29c394f04e516b84b2babad6b`.
- [x] Distribution excludes generated HTML, generated QA host, browser proof outputs, binaries, SDK packages, credentials, local profiles, drafts and recipient exports.
- [ ] Independent clean Windows x64 device: install official Edge WebView2 Runtime, rebuild/test launch and all native import/export paths.
- [ ] Actual new phone checks: verify PDF on iPhone/Android, desktop interactive HTML; direct iPhone HTML attachment opening remains unreliable.
- [ ] If distributing compiled binaries, separately verify signing, installer trust and vendor redistribution obligations.

No app store or binary publication implied by source availability. Never upload personal drafts/exports or real user media.
