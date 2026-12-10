# Session Notes

## 2026-12-10 — December lineup: Colombia, Ethiopia, Bali

### Accomplished
- **`content/menu.json` rotated to DECEMBER 2026** (month `2026-12`). Briefings pasted by Bryon in
  chat (Burman copy), rewritten in his voice with a little research on top:
  - `miraflores-gigante` — Colombia Huila Finca Miraflores Washed. Tres Esquinas, Gigante,
    1,600–1,900 masl, Castillo, three generations, hand-sorted. Roast 3. Journey lands on Gigante
    facing the Cordillera Oriental (bearing 80). Look-arounds: San Agustín Archaeological Park,
    Tatacoa Desert (Cuzco side, near the observatories).
  - `guji-natural` — Ethiopia Guji Highlands Natural (Grade 3). Oromia, 1,800–2,200 masl,
    landrace/heirloom, vertisol, Guji/Oromo forest protection, Gada system. Roast 3. Journey lands
    near Hambela in the Guji highlands. Look-arounds (Oromia theme): Sanetti Plateau in Bale
    Mountains (15 km radius, Ethiopian wolves), Wenchi crater lake, Meskel Square in Addis.
  - `bali-highlands-blend` — Indonesia Bali Kintamani Highlands Blend (wet-hulled + natural from
    one operation, Mokka/Java idea). 1,200–1,500 masl, Subak Abian, 2008 GI. Roast 3. Journey
    lands on the Batur caldera rim. Look-arounds: Penelokan viewpoint, Tegallalang terraces,
    Tanah Lot, Uluwatu. Bali has official Google coverage, so these should walk.
- Travel captions this month: Colombia "south, 2,700 miles", Ethiopia "northeast, 7,500",
  Bali "northwest, 9,900" (over the pole).

### Still open
- **Header art is in, uncropped.** Bryon attached the three paintings as files on the second try
  (pasted images arrive inline only, with nothing on disk; attached files land under the session's
  images folder). He asked for the whole piece, so `.plate-art` in `app/globals.css` no longer
  forces 4:3: the box takes the image's own shape (`img { width: 100% }`), and only the glyph
  fallback (`.plate-art:not(:has(img))`) keeps the 4:3 frame. The three files are the full
  1125x1500 paintings, progressive JPEG q82: `gigante-colombia.jpg`, `guji-ethiopia.jpg`,
  `kintamani-bali.jpg`. Side effect worth knowing: the cold brew card's square header now shows
  square instead of cropped to 4:3, and any future header shows at its native ratio.
- No pano pins again (no Maps key reachable from the cloud container). Ethiopia has no official
  Street View, so the three Oromia stops ride on user 360s; Sanetti got a wide radius on purpose.
- **Google Maps billing**: in November every look-around rendered inverted with a "For
  development purposes only" watermark, which is Google's billing-problem signal, not a code
  issue. Bryon was going to fix it in the Cloud console. Unverified whether it is fixed.
- Headless check was local only (cards + build). Flyovers and look-arounds not exercised.

## 2026-10-24 — November lineup: China, Kenya, Guatemala

### Accomplished
- **`content/menu.json` rotated to NOVEMBER 2026** (month `2026-11`). Briefings rewritten in
  Bryon's voice from the supplier copy in the "Untitled document" Google Doc (Burman/Torch
  product text) plus web research for the farm stories:
  - `black-sheep-ximeng` — China Yunnan Black Sheep Double Anaerobic. Ximeng (Wa autonomous
    county, Pu'er), 1,400–1,600 masl, Catimor, Torch Coffee. Roast 2.5 (briefing says light to
    medium; lighter = wilder). Journey lands on Ximeng facing the Myanmar border hills.
    Look-arounds: Great Wall at Mutianyu, downtown Kunming (Jinma Biji archways).
  - `rui-ruiru-anaerobic` — Kenya Nyeri Rui Ruiru Anaerobic Natural. Mathira, 1,800–2,000 masl,
    SL28/SL34/Ruiru 11, six-day sealed ferment + ~30 days raised-bed drying, factory revived in
    2020 with Crowd Farm Africa. Roast 3. Journey aims bearing 40 at Mount Kenya.
    Look-arounds: Maasai Mara (Keekorok, 8 km radius, Google drove it in 2019), Point Lenana on
    Mount Kenya, Nairobi National Park.
  - `finca-vista-hermosa` — Guatemala Huehuetenango Finca Vista Hermosa. Agua Dulce / San Pedro
    Necta, 1,600–1,800 masl, Bourbon + Caturra, washed 24–36 h, patio dried, Martinez family
    (sources disagree on the grandfather's first name, so the copy says "Edwin's grandfather").
    Roast 3. Journey aims northeast at the Cuchumatanes. Look-around: Tikal (Gran Plaza).
- **Travel caption is now computed** (`routeFacts()` in `components/JourneyMap.tsx`). It used to
  be hardcoded "Traveling south. The dashed line is roughly 2,100 miles." for every coffee,
  which has been wrong since the first non-Central-American origin. Now: great-circle miles
  rounded to the nearest hundred and an 8-point heading from the initial bearing. Yunnan reads
  "north, 8,000 miles" because the drawn route goes over the Arctic; Kenya "east, 7,700";
  Guatemala "south, 1,900". Honest to the line on the map.

### Still open from this session
- **Header art is in.** Bryon uploaded three paintings through the chat (Downloads is invisible to
  a cloud session). Cropped to the card's 4:3 frame with PIL and saved as progressive JPEG q82:
  `ximeng-china.jpg` (black sheep on the Great Wall, centered on the sheep), `nyeri-kenya.jpg`
  (mountain to the drying beds), `huehuetenango-guatemala.jpg` (volcanoes to the coatis). Crops
  were chosen by hand; the uncropped originals are not in the repo.
- **No pano pins this month.** Scouting panos needs the Google Maps key, and this session could
  not reach the production site, Vercel env vars (403), or Street View metadata with a key. All
  six look-arounds use radius search with BEST preference. Mutianyu, Kunming, Mara, Point Lenana,
  Nairobi NP, and Tikal all have plenty of 360s, but radius search can flap between panos of
  mixed quality (see the Burundi note below). Next local session: open the live site, Look
  around at each spot, and pin the best `pano:` ids the way Rwanda/El Salvador are pinned.
- Headless verification this session was local only (`next build` + `next start` + Playwright
  screenshots of the cards). Mapbox and Google tiles were unreachable from the container, so
  the flyover and Street View were NOT exercised. First deploy deserves a click through all
  three journeys and all six look-arounds on humblegrounds.coffee.
- Roast levels (2.5 / 3 / 3) are my read of the supplier roast advice, not Bryon's cupping.
  Cold brew untouched.

## 2026-07-19 (later) — Tasting Key, About Bryon, FAQ

### Accomplished
- **"Taste along" / Tasting Key shipped** on all three coffee cards. Bryon's HTML prototype
  (deconstructed flavor wheel) ported to `components/TastingKey.tsx` — full-screen overlay,
  z-index 80, opens per-coffee so the coffee name rides along with the submission. Dynamic
  import (JourneyMap pattern): the flavor tree only downloads on tap. Submissions POST to
  new `app/api/tasting/route.ts` (same Resend shape as /api/order; logs to console when
  keys are absent; payload types in `lib/types.ts`). Prototype's fake-success fallback
  removed — a failed send now shows a real error. Verified end-to-end headlessly:
  clicked Fruity → A berry → Blueberry → chips → add → share → send; server received it.
- **About Bryon section** (`#about`, between How to get it and Ask Bryon): never the same
  coffee twice, 20 years roasting, not pretentious, and pointers to Go there / Taste along
  styled like the actual buttons. Closer line italic in roast-brown.
- **FAQ section** (`#faq`, "GOOD TO KNOW / Common questions", after About): 7 native
  `<details>` accordions, no JS — brew ratios (1:16 lead), washed vs natural, honey
  process, anaerobic fermentation, roast levels/first crack, storage, why coffee changes
  over the first weeks. Sourced from Bryon's Coffee_Education_Guide.md.

### Context / gotchas a fresh agent needs
- **JSX whitespace bug in this Next (16.2.10/Turbopack)**: a literal space between an
  inline closing tag (`</strong>`) and following text sometimes compiles away, running
  words together ("Taste alongopens"). Trigger is unpredictable (identical-looking lines
  differ). Fix: explicit `{" "}` after the tag. After editing prose with inline tags,
  verify with: `curl -s localhost:3111/ | grep -oE "</strong>[a-zA-Z][a-z]*"` (empty = good).
- Tasting emails go to ORDER_EMAIL_TO with subject "Tasting notes: <name> — <coffee>".
  First real production submission still unverified against a real inbox (same as orders).
- Education guide §6 (interactive roasting simulator) deliberately NOT built — banked as a
  possible future toy alongside Go there / Taste along.
- Puppeteer verify recipe unchanged (scratchpad install, swiftshader); remember the opener:
  click "press to open", wait ~2.5s, then "skip" — or screenshots show only the door.

### Email pipeline — diagnosed and VERIFIED in production (same session, later)
- Orders weren't landing because the Vercel project was missing ORDER_EMAIL_TO
  (RESEND_API_KEY was present). The route's console.log fallback made it look like
  success. Bryon added ORDER_EMAIL_TO in Vercel = bryon@humblegrounds.coffee.
- humblegrounds.coffee MX → Google; that address is an ALIAS of bryonskvor@gmail.com.
  Gotcha: mail from your own alias gets NO Gmail notification and files with a "Sent"
  label — it arrives silently. Recommended a Gmail filter (from:bryon@humblegrounds.coffee
  → never spam, mark important, label "Coffee orders").
- Verified live: contact form, tasting notes, and a test order ("TEST ORDER (Claude
  diagnostic)") all delivered to the inbox. Customer confirmation: Resend says delivered,
  but Gmail hides self-addressed copies — still worth one test order from a NON-Bryon
  address (kskvor2714@gmail.com has emailed the alias; good candidate).
- The humblegrounds Vercel project is in a DIFFERENT account than the Claude Vercel
  connector (which has remodel-guide etc.). Bryon planned to disconnect/reconnect the
  claude.ai connector to the account that owns humblegrounds — after that, the connector
  will see humblegrounds but NOT the other projects.

### Next steps
- One test order from a non-Bryon email address to see the customer confirmation land.
- Gmail filter for from:bryon@humblegrounds.coffee (alerts are silent without it).
- Cold brew pricing / system idea; Mexico tasting notes + process string; plate
  illustrations (unchanged backlog).

## 2026-07-19 — Emails, pricing, and Street View "Look around"

### Accomplished
- **Opener swapped** to the new video (better crack hit at the end). Gotcha: the file dropped
  into `public/assets/opener/` was a 2-byte placeholder; the real one was `~/Downloads/New opener.mp4`.
  Re-encoded webm WITH audio (opener plays with sound), pulled a poster frame. Config in
  `lib/openerConfig.ts` points at `new-opener.*`; old opener files still on disk, unreferenced.
- **Resend emails live.** Order slip now requires the customer's email; `/api/order` sends
  Bryon the order (reply-to customer) AND a confirmation to the customer from
  `Humble Grounds <bryon@humblegrounds.coffee>` ("Bryon will be in touch soon to let you know
  the arrival"). Confirmation failure never fails the order. New `/api/contact` +
  `components/ContactForm.tsx` power the "Ask Bryon" section above the footer; footer's
  CONTACT_EMAIL placeholder replaced with the real address.
- **Honduras coffee fixed**: renamed "Honduras Comayagua Santa Lucia Reserve Organic",
  station Finca Santa Lucia · Tres Pinos, process "Washed · sun-dried · certified organic",
  full two-paragraph farm story (Raul Rodriguez, Don Ermenegildo, Ovata/Pacamara, toucans,
  75 pickers/15 families, school rebuild). JourneyMap now splits aboutFarm on \n\n.
- **Pricing shipped**: 16 oz bags, $20 local / $26 shipped (`bagSize`/`bagPriceLocal`/
  `bagPriceShip` in menu.json). Cards show both prices; slip totals by delivery method;
  `/api/order` recomputes the total SERVER-SIDE from the menu (never trusts the client) and
  puts it in both emails. Cold brew: "price coming soon", orderable, flagged price-TBD.
- **Venmo real**: @Bryon-Skvor. **Delivery day**: deliberately blank ("fluid") — copy reads
  naturally without it; setting `deliveryDay` re-inserts the day in all three spots.
- **"Go there" doubled** (1.625rem, 2px dashed underline) so the journey isn't missed.
- **Street View "Look around" shipped** — the big one. After the flyover lands, the arrival
  card shows one button per spot (`journey.lookArounds[]` in menu.json, rendered by
  `components/LookAround.tsx`): Veracruz = downtown walk + El Tajín (official walkable
  imagery, heading 315 → pyramid); Honduras = Comayagua plaza (2022 contributed 360,
  cathedral at golden hour, heading 40); Burundi = Bujumbura lakeshore market (PINNED pano,
  see below) + Gitega National Museum. Maps JS API loads only on click.

### Context / gotchas a fresh agent needs
- Google Maps key: `NEXT_PUBLIC_GOOGLE_MAPS_KEY` in `.env.local` AND Vercel. Key is
  website-restricted (localhost:3000 + humblegrounds.vercel.app + humblegrounds.coffee).
  Watch out: Google's UI silently accepts comma-separated patterns in ONE row — they must
  be separate rows or nothing matches (cost an hour of RefererNotAllowedMapError).
- With `loading=async`, `google.maps.importLibrary` appears AFTER script onload — the
  loader in LookAround.tsx polls for it. Don't "simplify" that away.
- Metadata/getPanorama passes referer checks that PANORAMA RENDERING enforces — a spot can
  "find" imagery but render black if the referer isn't allowlisted, and heavy testing gets
  tile 429s that also render black (panorama binds, attribution shows, tiles never paint).
  Prod has its own quota context; don't panic over local black frames.
- Burundi has near-zero coverage: no Kibira, no Gishora, no real beach pano that renders.
  BEST-preference radius search FLAPS between panos there, hence `pano:` pinning in the
  LookAroundSpot type (radius search stays as self-heal fallback). Scouted candidates and
  pano ids are in this session's scratchpad scripts (gone now) — re-scout via
  StreetViewService in a puppeteer page if needed.
- Puppeteer verify recipe still: install in scratchpad, swiftshader flags, drive prod/local,
  read screenshots. React owns <html>/<body> (App Router), so DOM injected by tests gets
  eaten by hydration — drive the real UI instead.
- Order flow has ZERO placeholders left. Resend domain assumed verified (user said set up);
  customer copy untested against a real inbox — worth one live test order.

### Next steps
- Test a real order end-to-end (does the confirmation land in a real inbox?).
- Cold brew pricing; Bryon's idea: sell a home cold-brew SYSTEM once + mail coffee packets
  for it (cheaper to ship than liquid) — see memory `cold-brew-system-idea`.
- Mexico tasting notes once cupped; Mexico `process` string still empty.
- Plate illustrations for the three coffees + cold brew (asset backlog).
- humblegrounds.coffee domain: when connected, it's already in the Google key allowlist;
  Resend from-address already matches.

## 2026-07-17 — Origin journeys shipped

### Accomplished
- Built and shipped the "Go there" origin journey feature end to end, live at humblegrounds.vercel.app:
  plate card → full-screen Mapbox globe flyover from Oberlin → dashed ink great-circle route →
  3D terrain arrival with story caption. All three coffees have journeys:
  - Montaña de La Choca, Comayagua, Honduras (peak in Parque Nacional Montaña de Comayagua)
  - Kayanza Masha Anaerobic Natural, Gatara commune, Burundi (1,672 masl, red bourbon)
  - Veracruz Finca La Laja, Tlaltetela cloud forest (Sampieri family since 1920; camera aims at Pico de Orizaba)
- Designed the field-guide Mapbox style (paper land, wash water, ink coastlines, dashed borders,
  engraved contours + hillshade, globe with gold-rim paper atmosphere). Uploaded to Studio:
  `mapbox://styles/photi/cmrottqq5001901s1bormg70f`. Repo fallback: `assets/map/humble-grounds-field-guide.json`.
- Replaced the Ethiopia placeholder lineup in `content/menu.json` with the real July coffees.
- Fixed en route: Studio rejecting geojson sources (route/waypoints moved to runtime),
  fonts 404ing (Mapbox-hosted serifs), and the big one — zero-height map container
  (mapbox-gl CSS cascade; see gotcha #2 in `assets/map/README.md`).
- Verified everything by driving production headlessly (Puppeteer + swiftshader) and reading
  screenshots: opener → Go there → skip → arrival, for all three origins.
- Wrote the monthly playbook: **`assets/map/README.md`** — how to rotate journeys each month,
  camera tips, architecture, and the hard-won gotchas.

### State
- Feature complete and verified on production. Bryon's Studio font + water color choices are
  published and LOCKED (his words) — do not restyle the map without him.
- Mexico coffee still has `"notes to come"` tasting notes and no process string (not yet cupped).
- Prices, DELIVERY_DAY, VENMO_HANDLE still placeholders (pre-existing, §8 of projectcontext.md).
- Proof screenshots sitting untracked in repo root (`prod-*.png`, `shot-*.png`) — deletable.
- Puppeteer install lives in the session scratchpad (gone next session; recipe in the README).

### Next steps
- Plate illustrations for the three July coffees + cold brew (asset backlog item 3 — the art loop
  in `scripts/generate-art.mjs` and `assets/art/` was started in a prior session).
- Mexico tasting notes once cupped; fill Mexico `process`.
- Consider journey polish: hand-drawn compass rose SVG overlay on the map corner; fix the
  opener's aria-hidden focus warning (skip button retains focus inside aria-hidden ancestor).
- Illustrated opener video work (C1–C5 clips) still pending per projectcontext.md §4.

### Context
- The journey data model: optional `journey` block per coffee in `content/menu.json` —
  everything about monthly rotation is in `assets/map/README.md`.
- Env vars must carry the `NEXT_PUBLIC_` prefix and exist in BOTH `.env.local` and Vercel
  (they bake in at build; redeploy after changing).
- The Vercel project hosting humblegrounds.vercel.app is NOT in the Vercel account connected
  to Claude's MCP connector (that one only has remodel-guide, cannagraphy, etc.) — deploy
  status must be checked by polling the site.
- lngLat is [longitude, latitude]. Longitude first. Always.
