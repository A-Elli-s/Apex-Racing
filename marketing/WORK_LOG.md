# Apex marketing work log

## 2026-12-01
- Published original evergreen race-weekend guide: https://apexracingworld.com/race-weekend-guide.html (main cde2b8682b4b35ee73b78ced1878c604773d396d).
- Added sitemap entry and homepage footer link on dev and main (main 2603ad64d346af26d0b51e4d1de2cdc2afd78ff0 and ac390a24d63c4653748fa3c87be9309212ae0f98).
- Verified guide round-trip on dev and seven linked file targets on main. No racing data modified. Live HTTP check unavailable through web tool; deployment and indexing unverified.
- Metricool: only allsportsway007 TikTok connected; no Apex-branded account confirmed. No post sent; avoid duplicating racing video pipeline.
- Analytics: no verified site traffic, acquisition or affiliate conversion data available in this run. No metrics claimed.
- Next: verify deployment, inspect analytics access, build relevant original promotional media and identify permission-based community partnerships. No outreach or paid commitments made.

## 2026-12-02
- Live homepage verified HTTP 200 using fresh fetch. Published original interactive 12-item race-day packing checklist on dev then main: https://apexracingworld.com/race-day-checklist.html (main 540f3a0fb550144d78cd07afdca80add59459329). Fresh live fetch returned HTTP 200 with expected title and checklist content.
- Added checklist to sitemap and linked from homepage footer and race-weekend guide; verified repository round trips. Main commits 2adabe5eeeefcd65ea2f33ede36d88a623d12a9f, 4483467c2a6d81bdb75656b0fcb2f3755b17ff32, 4e693d0e7ed60a78811b44aed2a1599424a8329d. Replaced six unresolved dev footer page links with five existing homepage section anchors, also added valid navigation to main. No racing data modified.
- Metricool still exposes only allsportsway007 TikTok, not a dedicated Apex account or website analytics connection. No post published; no traffic, indexing or affiliate revenue metrics claimed. Existing GTM container found in main homepage source; analytics property access not established.
- Next: verify sitemap and homepage link deployment; investigate search performance and permission-based partnerships. No outreach or paid commitments made.

## 2026-12-03
- Fresh public homepage scrape succeeded; inspected main and dev. Found both editorial landing pages lacked the existing homepage Google Tag Manager container. Copied only the existing container snippet into each page on dev, verified exact round-trip and no other content differences, then published to main and verified repository contents. Main commits 3636ad4499d50aa4ca85b0c77cf18efbe897d56d and c6e1fb4cebb02c8e219025cfae73560bc9293af8. No racing data modified. Live deployment and actual GA4 event collection not confirmed.
- Metricool brand settings checked: only existing motorsports TikTok account, no dedicated Apex account or website connector. No post sent; no actual traffic or revenue data available.
- Next: confirm analytics container configuration and landing page tracking, research permission-based community placements, and improve internal navigation. No outreach or paid commitments made.

## 2026-12-04
- Improved the existing race-day checklist (https://apexracingworld.com/race-day-checklist.html) with browser-local saved selections, completion count and explicit print control. No personal data sent by this feature. All 12 items retained; dev and main exact round-trip verified, identical blob 6b4617bb0a7b603223a2bd826e353fc4d1301d3d; main commit d98dcf6eac5b38842d28ff158de2fe11df16ff8b. No racing data touched. Browser interaction and deployment not verified; public homepage and checklist fetch unavailable today.
- Weekly review Dec 1–4: two evergreen landing pages, sitemap and internal links, tracking snippet coverage, checklist usability improvement. Actual traffic, acquisition, affiliate clicks and revenue unavailable; no growth claimed. No paid commitments or social posts this run. Prior account identity limitation remains unresolved; not rechecked today.
- Next: obtain GA4/Search Console reporting access, verify live checklist behavior, research permission-based community sharing and track referrals. No outreach this run.

## 2026-12-05
- Added Open Graph and summary-card metadata to race-weekend guide for clearer link previews; staged dev 77d195d7ee92a97e6d1a3c0fc5c3bbee9dfa015d, verified exact round-trip before publishing main 9de9f58d5cf9c8e478e35eb8cb89764235041ea8, verified main round-trip. No racing data touched. Live checklist fetch failed in web tool; deployment and social preview not confirmed.
- Community research: https://motorsportforums.com/index.php has relevant active racing discussions; https://grassrootsmotorsports.com/forum/ has enthusiast and sim racing sections. Seek moderator/editor permission before any promotional placement. Exclude unsolicited promotional posts on https://racing-forums.com/help/terms/ and https://localracechat.com/site-rules/ due to explicit restrictions. No outreach or posts sent.
- Suggested tagged link for approved future placement: https://apexracingworld.com/race-day-checklist.html?utm_source=motorsportforums&utm_medium=community&utm_campaign=race_day_checklist . No referral results yet. Actual analytics and affiliate revenue remain unavailable; account identity limitation from prior runs not rechecked. No spending or racing pipeline changes.
- Next: obtain reporting access and moderator-approved distribution; verify deployed pages and share previews.

## 2026-12-06
- Fresh Firecrawl checks returned HTTP 200 for homepage and race-day checklist; checklist rendered 0 of 12 items ready and saved-selection instructions. Homepage calendar, watch and shop anchors verified in main source. Actual browser clicks/storage not tested.
- Added a narrowly scoped GTM dataLayer event `apex_resource_click` on checklist navigation, with resource `race_day_checklist` and destination `marketplace`, `calendar`, `watch` or `guide`. No personal data or navigation changes; marketplace intent is not an affiliate sale or Amazon click. Dev commit 7c1e93f445d0b966d0719afb237b416a92395e44 verified before main 49b6021c6a133a5ad61bb702f9467f25b5854d70; main exact round-trip verified. Latest deployment and event firing not verified. GTM custom-event trigger and GA4 event tag must be configured and tested before reporting counts.
- Metricool rechecked: only allsportsway007 TikTok connected; no dedicated Apex account. No post or outreach; prior permission-based prospects retained. No paid commitments or racing data changes. Actual traffic, acquisition and affiliate revenue unavailable.
- Next: obtain GTM/GA4 reporting and configuration access, validate event in preview/debug, pursue moderator-approved distribution; no duplicate racing footage work.

## 2026-12-07
- Fresh public race-weekend guide scrape succeeded before changes. Verified five championship page files and calendar, standings, watch and shop anchors in both homepage branches. Added three direct contextual navigation links to the existing guide; dev blob 6c89f56d9bf4db4a7d7ce742d590d0a8bbcf1f13 verified on reread after initial verification mismatch, then main commit 240c598fee10d5aa2a1f133f7cb7029a5fb32762 verified by matching blob. No racing data modified. Latest deployment not verified.
- Metricool rechecked: only existing allsportsway007 TikTok account; no posts or outreach. Existing community prospects retained; no new community research today. No paid commitments. Traffic, affiliate conversion and GA4 reporting unavailable. Next: obtain reporting access and approved distribution; verify deployed links.

## 2026-12-08
- Fresh public guide fetch returned HTTP 200 and confirmed all three contextual links from Dec 7 deployed. Extended existing `apex_resource_click` dataLayer instrumentation to ten guide destinations (calendar, standings, watch, marketplace, checklist and five championships), using resource `race_weekend_guide`. Only a script was appended; no racing data, links or affiliate terms changed. Dev b09ae27ea384f9a94e6f112d189b8edae58c02e8 verified before main d9f65b8eba02dcb2e4c173e917f0c508bc1cc92e; main reread verified. New event firing and live deployment not tested. GTM/GA4 configuration and reporting access still needed; no visitor or revenue figures claimed.
- Metricool brand check confirmed only allsportsway007 TikTok; no posts or outreach, no new community research, no paid commitments. Existing community prospects retained. Next: configure shared GTM event trigger and GA4 destination/resource parameters, validate collection, obtain approved distribution rather than duplicating footage production.

## 2026-12-14
- Fresh public guide fetch returned HTTP 200 before changes. Added original 2027 season planning advice to the existing guide, including calendar confirmation, overlapping races, replay availability, ticket and travel budgeting, and a checklist link. No unverified schedule dates, racing data or existing functionality changed. Dev commit 9dc6bcd488a5009524d37a4d2d67990da4057b07 exact round-trip verified before main d3c9157ab7f21919c1e2140f07d9d5e998dc4f12; main exact round-trip verified. https://apexracingworld.com/race-weekend-guide.html . Latest live deployment and browser behavior not yet verified.
- Metricool rechecked: only allsportsway007 TikTok connected; no dedicated Apex account, no posts. No new community research or outreach, no paid commitments. Actual traffic, acquisition and affiliate conversions unavailable. Next: verify deployment, pursue permission-based distribution and obtain reporting access; avoid duplicating racing data or footage pipeline.
