# Link audit — suspicious links

> Informational record of the links that **could not be verified as fully working**
> during the audit of `README.md` and `CONTRIBUTING.md`.
> Links that are 100% confirmed dead are removed from the list itself; everything
> below was **kept in the list** because it is not conclusively broken.

- **Audit date:** 2026-12-24
- **Checker:** `scripts/check_links.py` (the repository's own tool), run in CI over the whole file
- **Coverage:** 501 unique HTTP(S) URLs plus every local file, heading anchor and badge
- **Full runs:** 2 (results below are merged across all runs)
- **Independent re-check:** doubtful URLs were fetched again from a second, separate network

This file is intentionally **not** part of the automated link check: it documents URLs
that are expected to fail or to be unreachable for automated clients.

## Results at a glance

| Status | Count | Meaning |
| --- | --- | --- |
| ✖ dead | 0 | 100% confirmed broken — nothing to remove in this run |
| ✖ error | 5 | connection/TLS/5xx failures — **kept**, listed below |
| ⚠ blocked | 21 | bot protection (403/429) — **kept**, listed below |
| ↪ redirect | 69 | answers with 2xx after redirect — **kept** |
| ✓ ok | 404 | verified working |
| · allowlisted | 3 | hosts excluded by policy — listed below |

## 1. Connection failures (not conclusively dead)

These URLs did not complete a request from the checker. None of them returned a
definitive "gone" answer (404/410), so they were **left in the list**.

| Location | URL | Observed failures | Independent re-check |
| --- | --- | --- | --- |
| README.md:172 | <https://www.automatad.com/> | RemoteDisconnected: Remote end closed connection without response (failed in 2/2 runs) | loads (redirects to mile.tech) |
| README.md:184 | <https://www.kiosked.com/> | URLError: <urlopen error [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handshake failure (_ssl.c:1018)> (failed in 2/2 runs) | still failing — HTTP 500 |
| README.md:208 | <https://www.sonobi.com/> | HTTP 502 (failed in 1/2 runs) | loads |
| README.md:220 | <https://www.yieldmo.com/> | RemoteDisconnected: Remote end closed connection without response (failed in 2/2 runs) | loads |
| README.md:408 | <https://www.lineup.com/> | RemoteDisconnected: Remote end closed connection without response (failed in 2/2 runs) | loads |

## 2. Blocked by bot protection (HTTP 403/429)

These hosts refuse automated clients (datacenter IPs, no browser fingerprint).
The sites themselves are alive and open in a normal browser, so they stay in the list.

| Location | URL | HTTP |
| --- | --- | --- |
| README.md:128 | <https://www.basis.com/> | 403 |
| README.md:130 | <https://www.choozle.com/> | 403 |
| README.md:163 | <https://www.33across.com/> | 403 |
| README.md:213 | <https://www.undertone.com/> | 403 |
| README.md:236 | <https://bitmovin.com/demos/stream-test> | 403 |
| README.md:281 | <https://well-known.dev/> | 403 |
| README.md:310 | <https://www.snowflake.com/> | 403 |
| README.md:315 | <https://www.transunion.com/> | 403 |
| README.md:336 | <https://www.geoedge.com/> | 403 |
| README.md:337 | <https://www.humansecurity.com/> | 403 |
| README.md:350 | <https://www.adjust.com/> | 429 |
| README.md:378 | <https://www.partnerize.com/> | 403 |
| README.md:386 | <https://www.tableau.com/> | 403 |
| README.md:471 | <https://codepen.io/> | 403 |
| README.md:513 | <https://www.webpagetest.org/> | 403 |
| README.md:571 | <https://www.appbrain.com/> | 429 |
| README.md:586 | <https://securitytrails.com/> | 403 |
| README.md:590 | <https://www.sincera.io/> | 403 |
| README.md:591 | <https://open.sincera.io/> | 403 |
| README.md:614 | <https://adage.com/> | 403 |
| README.md:636 | <https://www.thedrum.com/> | 403 |

## 3. Redirects

Every redirect below answers with a 2xx status, so none of them is a broken link.
Cross-domain redirects are listed separately because the original content may be gone
even though the URL still opens.

### 3.1 Cross-domain redirects (47) — worth a manual look

| Original URL | Lands on | Note |
| --- | --- | --- |
| <https://ads.google.com/ups/routing?source=206&subid=xs-ip-gemini-adlt> | <https://business.google.com/us/google-ads/?source=206&subid=xs-ip-gemini-adlt> | Routing parameter forwarded to Google Ads. |
| <https://awesome.re> | <https://github.com/sindresorhus/awesome#readme> | Canonical target is the Awesome list on GitHub. |
| <https://clearcode.cc/adtech-book/> | <https://www.avenga.com/> | Book page is gone; the URL now lands on a corporate homepage. |
| <https://demo.theoplayer.com/test-your-stream-with-statistics> | <https://optiview.dolby.com/developers/test-stream/> | Demo moved to an optiview.dolby.com URL. |
| <https://iabtcf.com/> | <https://iabgpp.com/> | TCF site now consolidates into iabgpp.com. |
| <https://jqplay.org/> | <https://play.jqlang.org/> | jq playground now lives at play.jqlang.org. |
| <https://liftoff.io/> | <https://liftoff.ai/> | Now lands on liftoff.ai. |
| <https://lookerstudio.google.com/> | <https://datastudio.google.com/overview> | Lands on the datastudio.google.com URL. |
| <https://mobiledevmemo.com/> | <https://mdm.co/> | Now lands on a different domain (mdm.co). |
| <https://powerbi.microsoft.com/> | <https://www.microsoft.com/en-us/microsoft-fabric/features/power-bi/> | Power BI URL now lands on the Microsoft Fabric page. |
| <https://privacysandbox.google.com/cookies/chips> | <https://web.dev/articles/partitioned-cookies> | Docs moved to web.dev. |
| <https://privacysandbox.google.com/cookies/fedcm> | <https://developer.chrome.com/docs/identity/fedcm/overview> | Docs moved to developer.chrome.com. |
| <https://privacysandbox.google.com/protections/private-state-tokens> | <https://developer.chrome.com/docs/privacy-security/private-state-tokens> | Docs moved to developer.chrome.com. |
| <https://proxyman.io/> | <https://proxyman.com/> | Now lands on proxyman.com. |
| <https://segment.com/> | <https://www.twilio.com/en-us/segment> | Now lands on the Twilio Segment page. |
| <https://shaka-player-demo.appspot.com/> | <https://shaka-project.github.io/shaka-player-release/> | Demo moved to shaka-project.github.io. |
| <https://springserve.com/vast-tag-tester/> | <https://www.magnite.com/> | The VAST tester tool page is gone; lands on the Magnite homepage. |
| <https://tagmanager.google.com/> | <https://accounts.google.com/v3/signin/identifier?continue=https://tagmanager.google.com/&followup=https://tagmanager.google.com/&passive=1209600&service=analytics&flowName=GlifWebSignIn&flowEntry=ServiceLogin&dsh=S-921739456:1798137530563138> | Lands on a Google sign-in page. |
| <https://videojs.com/> | <https://videojs.org/> | Now lands on videojs.org. |
| <https://www.aditude.io/> | <https://www.aditude.com/> | Now lands on aditude.com. |
| <https://www.adlightning.com/> | <https://boltive.com/> | Now lands on a different brand domain (boltive.com). |
| <https://www.beachfront.com/> | <https://www.seedtag.com/ctv> | Now lands on a Seedtag CTV page. |
| <https://www.chartboost.com/> | <https://loopme.ai/chartboost/> | Now lands on a LoopMe page. |
| <https://www.citrusad.com/> | <https://www.epsilon.com/us/products-and-services/retail-media-network> | Now lands on an Epsilon product page. |
| <https://www.connatix.com/> | <https://jwx.com/> | Now lands on a different brand domain (jwx.com). |
| <https://www.creatopy.com/> | <https://www.thebrief.ai/> | Now lands on a different brand domain (thebrief.ai). |
| <https://www.fyber.com/> | <https://www.digitalturbine.com/> | Now lands on the Digital Turbine homepage. |
| <https://www.geniee.co.jp/en/> | <https://en.geniee.co.jp/> | Now lands on en.geniee.co.jp. |
| <https://www.google.com/adsense/> | <https://accounts.google.com/v3/signin/identifier?continue=https://adsense.google.com/adsense/login?continue%3Dhttps://adsense.google.com/adsense/&followup=https://adsense.google.com/adsense/login?continue%3Dhttps://adsense.google.com/adsense/&osid=1&passive=1209600&service=adsense&flowName=GlifWebSignIn&flowEntry=ServiceLogin&dsh=S19552609:1798137525415057> | Lands on a Google sign-in page. |
| <https://www.habu.com/> | <https://liveramp.com/> | Now lands on the LiveRamp homepage. |
| <https://www.is.com/> | <https://unity.com/grow> | Now lands on a Unity page. |
| <https://www.jivox.com/> | <https://davincicommerce.ai/> | Now lands on a different brand domain (davincicommerce.ai). |
| <https://www.lambdatest.com/> | <https://www.testmuai.com/> | Now lands on a different brand domain (testmuai.com). |
| <https://www.marketecture.tv/> | <https://news.marketecture.tv/> | Now lands on news.marketecture.tv. |
| <https://www.nativo.com/> | <https://ads.life360.com/> | Now lands on an ads.life360.com page. |
| <https://www.netlink.vn/> | <https://www.google.com/ads/publisher/partners/find-a-partner/> | Suspicious: redirects to Google's partner directory, not to the original site. |
| <https://www.parsely.com/> | <https://www.parse.ly/> | Domain moved to parse.ly. |
| <https://www.pathmatics.com/> | <https://sensortower.com:443/product/digital-advertising/pathmatics> | Now lands on a Sensor Tower product page. |
| <https://www.proper.io/> | <https://www.sovrn.com/> | Now lands on the Sovrn homepage. |
| <https://www.smaato.com/> | <https://verve.com/brand-marketplace-for-publishers/> | Now lands on a Verve page. |
| <https://www.springserve.com/> | <https://www.magnite.com/> | SpringServe URL now lands on the Magnite homepage. |
| <https://www.tapjoy.com/> | <https://unity.com/products/tapjoy> | Now lands on a Unity product page. |
| <https://www.thetradedesk.com/us/edge-academy> | <https://edgeacademy.thetradedesk.com/> | Now lands on edgeacademy.thetradedesk.com. |
| <https://www.treasuredata.com/> | <https://www.treasure.ai/> | Now lands on a different domain (treasure.ai). |
| <https://www.vungle.com/> | <https://liftoff.ai/> | Now lands on the Liftoff domain. |
| <https://www.yieldlab.de/> | <https://virtualminds.com/> | Now lands on the Virtual Minds domain. |
| <https://xandr.com/> | <https://about.ads.microsoft.com/en> | Now lands on Microsoft Advertising. |

### 3.2 Same-site redirects (22) — low risk

Path/protocol/locale changes inside the same domain:

- <https://admob.google.com/> → <https://admob.google.com/home/>
- <https://analytics.google.com/> → <https://analytics.google.com/analytics/web/>
- <https://aps.amazon.com/> → <https://aps.amazon.com:443/aps/index.html>
- <https://developers.google.com/ad-manager/api/start> → <https://developers.google.com/ad-manager/api/soap/start> — API docs now start at the SOAP reference
- <https://developers.google.com/publisher-tag> → <https://developers.google.com/publisher-tag/guides/get-started>
- <https://github.com/guardian/commercial-core> → <https://github.com/guardian/commercial>
- <https://github.com/privacysandbox/fledge-docs> → <https://github.com/privacysandbox/protected-auction-services-docs>
- <https://iabtechlab.com/standards/gpp/> → <https://iabtechlab.com/gpp/>
- <https://iabtechlab.com/standards/mraid/> → <https://iabtechlab.com/mraid-3-0-ready-to-play-rich-flawless-ads-in-app-on-your-phone/>
- <https://keitaro.io/> → <https://keitaro.io/en/>
- <https://richmediagallery.com/tools/> → <https://richmediagallery.com/> — ⚠ the tool page is gone; lands on the homepage
- <https://search.google.com/search-console> → <https://search.google.com/search-console/about> — product page → about page
- <https://support.appsflyer.com/hc/en-us/articles/218254203-Protect360-anti-fraud-guide> → <https://support.appsflyer.com/marketers/docs/protect360-anti-fraud-guide>
- <https://www.airbridge.io/> → <https://www.airbridge.io/en>
- <https://www.applovin.com/> → <https://www.applovin.com/en>
- <https://www.applovin.com/max/> → <https://www.applovin.com/en>
- <https://www.apptopia.com/> → <https://apptopia.com/en>
- <https://www.data.ai/> → <https://www.data.ai/account/login/> — ⚠ lands on a login page
- <https://www.iubenda.com/> → <https://www.iubenda.com/en/>
- <https://www.kongregate.com/> → <https://www.kongregate.com/en>
- <https://www.mintegral.com/> → <https://www.mintegral.com/en>
- <https://www.quantcast.com/> → <https://www.quantcast.com/home>

## 4. Hosts excluded from checking (allowlist)

Skipped on purpose because they block automated clients — see
`.github/link-check-allowlist.txt`:

- <https://www.reddit.com/r/adops/> (README.md:632)
- <https://www.reddit.com/r/adtech/> (README.md:633)
- <https://www.reddit.com/r/programmatic/> (README.md:634)

## 5. Confirmed dead and already removed

| URL | Evidence |
| --- | --- |
| `https://www.radiantmediaplayer.com/vast-inspector.html` | HTTP 404 from two independent networks (removed from `README.md` in PR #11; the rest of the site is alive) |

## How to re-run

```bash
python3 scripts/check_links.py README.md CONTRIBUTING.md
python3 scripts/check_links.py --local-only   # files and anchors only, no network
```
