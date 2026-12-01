# Existing site inventory — awo-erzgebirge.de

**Researched:** 2026-12-01 by the Coordinator chat (research sub-task).
**Method:** ~37 HTTP requests with `curl` (1 s apart) to the homepage, the main navigation and a
sample of detail pages; HTML parsed offline. No browser rendering, no screenshots, no PDFs opened.
Anything not directly visible in the fetched HTML is marked **(inferred)**.

**Privacy note:** the live site publishes many staff and volunteer names, direct phone numbers and
private email addresses. They are deliberately **not** copied into this document (see CLAUDE.md:
no real personal data in the repo). Fields are described instead.

URLs below are relative to `https://awo-erzgebirge.de`.

---

## 1. Site map

The main menu is a hover mega-menu (desktop) / off-canvas menu (mobile). Top-level items marked
*(no page)* are `javascript:void(0)` — they open a dropdown but have no landing page of their own.
73 links in the menu, 49 of them under `/index.php/angebote/…`, URLs up to 5 path segments deep.

- **Home** — `/index.php`
- **Über uns** *(no page)*
  - Kreisverband *(no page)*
    - Vorstand — `/index.php/ueber-uns/kreisverband/vorstand`
    - Ortsgruppen — `/index.php/ueber-uns/kreisverband/ortsvereine`
    - Selbsthilfegruppen — `/index.php/ueber-uns/kreisverband/selbsthilfegruppen`
    - Feiern und Übernachten — `/index.php/ueber-uns/kreisverband/feiern-und-uebernachten`
    - Kooperationspartner — `/index.php/ueber-uns/kreisverband/kooperationspartner`
  - Ansprechpartner — `/index.php/ueber-uns/ansprechpartner`
  - Leitsätze — `/index.php/ueber-uns/leitsaetze`
  - Spenden — `/index.php/ueber-uns/spenden`
  - Mitglied werden — `/index.php/ueber-uns/mitglied-werden`
- **Einrichtungen** *(no page; URLs use `/angebote/`)*
  - Altenhilfe, Sozial- und Suchtzentrum und psychosoziale Hilfen *(no page)*
    - Ambulanter Pflegedienst — `/index.php/angebote/pflege-suchthilfe-und-psychosoziale-hilfen/ambulanter-pflegedienst`
      - (not in menu) Ambulanter Pflegedienst Schneeberg — `…/ambulanter-pflegedienst/ambulante-dienste-schneeberg`
    - Gesundheits- und Therapiezentrum — `…/pflege-suchthilfe-und-psychosoziale-hilfen/psychosoziale-ambulanz`
      - (not in menu, linked from page) sub-pages e.g. `…/psychosoziale-ambulanz/ambulant-betreutes-wohnen`, `…/psychosoziale-ambulanz/zusaetzliche-betreuungsleistungen`, `/index.php/component/sppagebuilder/130-ergotherapie`
    - Seniorenarbeit *(no page)*: Pflegekurse, Demenz-Netzwerk, Quartiersbüro Stützengrün, Betreuungs- und Entlastungsleistungen, Kontaktbüro Pflegeselbsthilfe, Kontaktstelle Nachbarschaftshilfe, Prävention und Gesundheitsförderung — all under `…/seniorenarbeit/<slug>`
    - Sozial- und Suchtzentrum *(no page)*: 7 pages under `…/suchthilfe/<slug>` (Weitere besondere Wohnform für chronisch mehrfachgeschädigte Abhängigkeitskranke; Sozialtherapeutische Außenwohngruppe …; Weitere besondere Wohnform für Menschen in besonders schwierigen Lebenslagen; Soziotherapeutische Praxis; Suchttherapeutische Nachsorge; Zusätzliche Betreuungs- und Entlastungsleistungen für suchtkranke Pflegebedürftige; Privatleistungen). Slugs do not match titles (`ambulante-soziotherapie-2`, `-3`, `-4`).
  - Integration und Bürgerdienst *(no page)*
    - Haus der Hilfe — `/index.php/angebote/integration-und-buergerdienst/begegnungsstaette-schneeberg`
    - Integration/Migration — `…/integration-migration`
      - Jugendmigrationsdienst, Kompetenzstelle Jugendmigration, Asylverfahrensberatung — `…/integration-migration/<slug>`
    - Stadtteilbüro Heide / Rockelmann — `…/stadtteilbuero-heide-rockelmann`
  - Kinder, Jugend und Familie *(no page)*
    - Familientherapeutische Tagesgruppe, Heilpädagogische Wohngruppen (`kinder-jugend-und-familie-2`), Eingliederungshilfen, Familienarbeit Johanngeorgenstadt (`familienarbeit-johannstadt`), Schulsozialarbeit, Familienerholung — `/index.php/angebote/kinder-jugend-und-familie/<slug>`
    - Freizeitzentren und Schulclubs — `…/freizeitzentren-und-schulclubs`
      - Schulclub Schwarzenberg, Freizeitzentrum PHÖNIX, Schulclub Beierfeld
  - Beratung und Beratungsstellen — `/index.php/angebote/iberatung-und-beratungsstellen` (typo `iberatung` in URL)
    - Erziehungs- und Familienberatung; Sozial- und Schuldnerberatung; Beratungsstelle für Schwangerschaft und Partnerschaft; "Wendepunkt – Gemeinsam ans Ziel"; Interventions- und Koordinierungsstelle (IKOS ERZ); Geschütztes Wohnangebot für Frauen (slug `telefonberatungsangebot-fuer-familien-in-besonderen-lebenslagen`)
  - Kindertagesstätten — `/index.php/angebote/kindertagesstaetten`
    - 8 Kitas: Sonnenschein Schwarzenberg, Kinderland Rittersgrün, Klosterzwerge Grünhain, Spatzennest Aue, Knirpsenland Lößnitz, Buratino Marienberg, Rappelkiste Marienberg, Weg ins Leben Johanngeorgenstadt — `…/kindertagesstaetten/<slug>`
  - Institut für sozialraumorientierte Gesundheitsförderung — `/index.php/angebote/institut-fuer-sozialraumorientierte-gesundheitsfoerderung`
- **Karriere** *(no page)*
  - Stellenausschreibungen — `/index.php/karriere/stellenausschreibungen`
  - Praktika und Praxispartner — `/index.php/karriere/praktika-und-praxispartner`
  - Freiwilligenmanagement — `/index.php/karriere/ehrenamt` (page heading: "Ehrenamt")
- **Aktuelles** — `/index.php/aktuelles`
- **Kontakt** — `/index.php/kontakt`

**Footer:** © line, Impressum (`/index.php/impressum`), Datenschutzerklärung
(`/index.php/datenschutzerklaerung`), Haftungsausschluss (`/index.php/haftungsausschluss`).

**Not in navigation but linked:** Schulungen / Weiterbildungen — `/index.php/weiterbildungen` (homepage
teaser "zur Übersicht"); returns **HTTP 500** (see §5).

**Not present:** no Barrierefreiheit / accessibility statement page (`/index.php/barrierefreiheit` →
404 page), no Leichte Sprache, no search, no `robots.txt` (serves the 404 page with status 200).

Article detail pages use non-SEF Joomla URLs:
`/index.php/component/content/article/<catid>-<category>/<id>-<slug>?Itemid=101`.

---

## 2. Content types an admin would need to manage

| Content type | Fields visible on the site | Approx. count | Example URL |
|---|---|---|---|
| **News (Aktuelles)** | Title, teaser image (some), short teaser text (homepage only), body text, inline PDF links, hit counter (in markup, hidden via CSS), prev/next links, share buttons (Facebook, Twitter, Google+, LinkedIn). **No visible date, author or category.** | 20 on `/aktuelles` (no pagination; article IDs go up to 480 across all categories, so older items exist but are not listed — inferred) | `/index.php/component/content/article/8-aktuelles/480-kinowerbung-schneeberg?Itemid=101` |
| **Press releases (Pressemitteilungen)** | Number/year + title as PDF link, grouped by year and by publisher (gGmbH vs. Kreisverband e.V.) | 13 PDFs (2025–2026) | `/index.php/aktuelles` (bottom section) |
| **Kita newsletter "Knirpsenpost"** | Issue number + month as title; article body is only one PDF link | 10 listed (issues 51–60) | `/index.php/component/content/article/10-knirpsenpost/470-60-knirpsenpost-09-2026?Itemid=101` |
| **Job postings (Stellenausschreibungen)** | Title (incl. "(m/w/d)", location), PDF link. Detail page contains **only** the PDF link — no HTML description, no date, no deadline, no contact, no apply button. Category page adds a static "3 Gründe, um bei uns zu starten" block. Includes volunteer roles and internships in the same list. | 9 | list: `/index.php/karriere/stellenausschreibungen`; detail: `…/9-stellenausschreibungen/479-ergotherapeut-in-schwarzenberg-nov?Itemid=101` |
| **Facilities / services (Einrichtungen / Angebote)** | Name, head of facility ("Leitung"/"Einrichtungsleitung"), address, phone(s), mobile(s), fax, email link, "mehr Informationen" link, photos, free-text sections. Larger pages have in-page jump menus (e.g. Über uns, Unser Team, Unser Konzept, …). Some pages have several sub-units each with their own contact block (e.g. Gesundheits- und Therapiezentrum: 5+ units). | ~49 menu pages + unlinked sub-pages | `/index.php/angebote/pflege-suchthilfe-und-psychosoziale-hilfen/psychosoziale-ambulanz` |
| **Kitas** (special facility type) | Name, Leitung, address, phone, fax, email; sections Über uns (Öffnungszeiten, Kapazität), Unser Team, Unser Konzept, Unser Kitajahr (Tagesablauf as time table), Unsere Partner, Unsere Projekte (funding programme logos/text), photo gallery | 8 | `/index.php/angebote/kindertagesstaetten/kinderhaus-sonnenschein` |
| **Contact persons (Ansprechpartner)** | Photo, name, role, phone(s), fax, email link; grouped by department (Kreisverband, Geschäftsführung, Fachbereichsleitung, Finanzen und Controlling, Allgemeine Verwaltung, Personalverwaltung, Betriebsrat). Same person data is re-typed on many facility pages. | ~20 cards on the page; contact blocks repeated on most of the ~50 service pages | `/index.php/ueber-uns/ansprechpartner` |
| **Local groups (Ortsgruppen)** | Group name, location, contact person, address, phone(s), email | 3 seen | `/index.php/ueber-uns/kreisverband/ortsvereine` |
| **Self-help groups (Selbsthilfegruppen)** | Group name, contact person(s), address, phone/mobile, email (some private addresses), meeting place + recurring time (e.g. "Jeden Freitag, 16:00 - 18:00 Uhr"), PDF flyers/calendars | 3 groups | `/index.php/ueber-uns/kreisverband/selbsthilfegruppen` |
| **Events / courses** | No event type exists. Dates are written into page text (e.g. Pflegekurse "startet am 16.04.2026 … endet am 21.05.2026") or put in PDFs ("Kurstermine 2026", "Veranstaltungskalender 2026"). Weiterbildungen overview exists but is broken. | unknown | `/index.php/angebote/pflege-suchthilfe-und-psychosoziale-hilfen/seniorenarbeit/pflegekurse` |
| **Documents / PDFs** | Link text + "(PDF)" suffix; no file size, date, or description. Stored under `/images/…` and `/data/…` | 40 unique PDFs on the ~35 pages fetched (site-wide total higher — inferred) | see §3 |
| **Homepage blocks** | Hero slider (Smart Slider 3, 1 image "Wir sind hier."), 3 teaser tiles (Ferienunterkunft, Stellenausschreibungen, Schulungen/Weiterbildungen), latest Knirpsenpost (4), latest news (5), YouTube video links (4), Facebook page embed | — | `/` |
| **Static/legal pages** | Rich text: Impressum, Datenschutzerklärung, Haftungsausschluss, Leitsätze, Spenden (bank details), Praktika, Ehrenamt | ~7 | `/index.php/impressum` |
| **Room rental / accommodation** | Description, capacity (≈35 guests, 21 beds), PDFs (price list, AGB, request form, flyer), external booking link (Tourismusverband Erzgebirge), contact, photo gallery, funding logo | 1 | `/index.php/ueber-uns/kreisverband/feiern-und-uebernachten` |

---

## 3. PDFs and forms

### 3.1 PDFs found (40 unique, from fetched pages only)

**Stellenausschreibungen** (`/index.php/karriere/stellenausschreibungen`)
- Ergotherapeut (PDF) — `/images/Stellenausschreibungen/2026/StA_Ergotherapeut_GuTZ_SZB_Nov_2026.pdf`
- Logopäde (PDF) — `https:/images/Stellenausschreibungen/StA_Logopde_April_2026_o_ED.pdf` (**malformed URL**, `https:/` with one slash)
- Mitarbeiter Betreuungsdienst (PDF) — `/images/StA-AWO-Erz_HW-Sttzengrn.pdf`
- Ehrenamtlicher Übungsleiter (PDF) — `/images/Stellenausschreibungen/StA-bungsleiter_Mai-2026.pdf`
- Pädagogischer Mitarbeiter (PDF) — `/images/Stellenausschreibungen/StA-Wendepunkt_MAB_ANA_ZP_Mrz-2026_mit-Frderlogos.pdf`
- Praktikum (PDF) — `/images/Stellenausschreibungen/StA-Praktikanten-Febr._2026.pdf`
- Fahrer Tafel (PDF) — `/images/Stellenausschreibungen/Anzeige-Ehrenamt-Tafelfahrer-2025-003.pdf`
- Pflegefachkraft (PDF) — `/images/Stellenausschreibungen/StAPflegefachkraft_Aug.-2024.pdf`
- Schulbegleiter/in (PDF) — `/images/Stellenausschreibungen/StA-Schulbegleitung_neu-Juli-2024.pdf`

**Aktuelles — Pressemitteilungen** (`/index.php/aktuelles`)
- 01/2026 Beratungsstelle für Schwangerschaft und Partnerschaft — `/images/Aktuelles/Pressemitteilung_01-26_Beratungsstelle-fr-Schwangerschaft-und-Partnerschaft_25.02.2026.pdf`
- 02/2026 Familienflohmarkt — `/images/Aktuelles/Pressemitteilung_Flohmarkt_09.05.2026.pdf`
- 01/2025 Neuer Vorstand AWO Landesverband — `/images/Aktuelles/Pressemitteilung_Neuer-Vorstand_AWO-Landesverband.pdf`
- 02/2025 DKMS Registrierungsaktion — `/images/Aktuelles/Pressemitteilung_DKMS.pdf`
- 03/2025 Veranstaltungsreihe Diabetes — `/images/Aktuelles/Pressemitteilung_Diabetes.pdf`
- 04/2025 Familienflohmarkt — `/images/Aktuelles/Pressemitteilung_Flohmarkt-12.04.2025.pdf`
- 05/2025 Spendenübergabe Festival — `/images/Aktuelles/Pressemitteilung_Spendenbergabe-IKOS-28.04.2025.pdf`
- 06/2025 Schwibbogen der Zukunft — `/images/Aktuelles/Pressemitteilung_Schwibbogen-der-Zukunft_16.05.2025.pdf`
- 07/2025 Familienflohmarkt — `/images/Aktuelles/Pressemitteilung-07_Flohmarkt-25.10.2025.pdf`
- 08/2025 Spielothek — `/images/Aktuelles/Pressemitteilung-08_Spielothek-fr-Knirpenland_28.10.2025.pdf`
- 09/2025 Weihnachtszimmer — `/images/Aktuelles/Pressemitteilung-09_Weihnachtszimmer-12_2025.pdf`
- (Kreisverband) 01/2025 Veranstaltungsreihe Selbsthilfegruppe Krebs. Ich bin nicht allein — `/images/Aktuelles/Pressemitteilung-Krebs.-Ich-bin-nicht-allein.2025.pdf` (linked twice, second link empty)
- (Kreisverband) 02/2025 AWO Geburtstagsparty — `/images/Aktuelles/Pressemitteilung-AWO-Geburtstagsparty.pdf`

**News articles / homepage**
- Interkulturelle Woche Zwickau 2026 — `/images/Aktuelles/Messe_der_Mglichkeiten_JMD_September_2026.pdf`
- Zuckertütenfest — `/images/Aktuelles/Zuckerttenfest-Kita-Kinderland-Webseite.pdf`
- Knirpsenpost 09/2026 (link text: "Sanierungsarbeiten in unserer Einrichtung") — `/images/Kindertagesstaetten/Kita_Knirpsenland/Knirpsenpost_September_2026_Webseite_verkleinert.pdf`

**Familienerholung** (`/index.php/angebote/kinder-jugend-und-familie/familienerholung`, also news item 124)
- Informationsblatt zur Förderung 2026 — `/images/Aktuelles/Infoflyer2026.pdf`
- Antrag auf Gewährung einer Zuwendung 2026 — `/images/Aktuelles/Antrag_Familienurlaub_2026_.pdf` (**application form as PDF**)
- Familienferien zu jeder Jahreszeit — `/images/Aktuelles/Familienferien-in-Deutschland-2026.pdf`

**Feiern und Übernachten**
- Flyer Aktivitäts- und Begegnungszentrum "Herzblick" — `/images/Aktuelles/Herzblick-DIN-Lang-98-x-21-mit-Anschnitt-1.pdf` (print file with bleed)
- Raumvermietung 2026_Kostenübersicht — `/images/Aktuelles/FB-KV-2.2-06-Preisliste_01.04.2026.pdf`
- Anfrageformular — `/images/Aktuelles/Anfrageformular.pdf` (**request form as PDF**)
- Allgemeine Geschäftsbedingungen — `/images/Aktuelles/Allgemeine-Geschftsbedingungen-01.01.2026.pdf`

**Mitglied werden**
- AWO Mitgliedsantrag — `/data/AWO_Mitgliedsantrag.pdf` (**membership form as PDF**)
- Ihre Vorteile als AWO Mitglied — `/images/Aktuelles/Mitgliedergewinnung_22.07.2024.pdf`

**Pflegekurse**
- Kurstermine 2026 — `/images/Termine_2026.pdf`
- Pflege-Pause 2026 — `/images/Einrichtungen/Pflegeselbsthilfe/Aushang-Pflege-Pause-2026.pdf`

**Selbsthilfegruppen**
- Veranstaltungskalender 2026 — `/images/Aktuelles/nderung-Veranst.Kalender-2026-April-2026.pdf`
- Flyer Selbsthilfegruppe (Krebs) — `/images/Aktuelles/Flyer_Selbsthilfegruppe-Krebs.Ich-bin-nicht-allein.pdf`
- Aushang Selbsthilfegruppe Rosa Wolke — `/images/Aktuelles/SHG-Rosa-Wolke---Aushang-A4---26.06.2026.pdf`
- Flyer Selbsthilfegruppe Rosa Wolke — `/images/SHG-Rosa-Wolke---DIN-lang-Flyer-4-Seiten.pdf-5.pdf`

Pages not fetched (most of the ~49 service pages, Vorstand, Leitsätze, Kooperationspartner, other
Kitas) very likely hold more PDFs (flyers, concepts) — **(inferred)**.

### 3.2 Forms

- **No HTML `<form>` element on any of the ~35 pages fetched**, including Kontakt.
- All "forms" are downloadable PDFs to print, fill in and return by post/email/phone:
  - Mitgliedsantrag (membership) — `/data/AWO_Mitgliedsantrag.pdf`
  - Antrag auf Gewährung einer Zuwendung 2026 (family holiday grant) — `/images/Aktuelles/Antrag_Familienurlaub_2026_.pdf`
  - Anfrageformular (room rental / accommodation request) — `/images/Aktuelles/Anfrageformular.pdf`
- Applications: "Bewerbungen bitte an: personal@…" (email) on the Ansprechpartner page; no online application.
- Room booking: external link to the Tourismusverband Erzgebirge booking system.
- Donations: bank details only (IBAN/BIC), no online donation.
- The **Datenschutzerklärung mentions a "Kontakt-Formular"** (name + email required) that does not exist on the site.
- `/index.php/weiterbildungen` loads the ChronoEngine library (`/libraries/cegcore2/…`, used by
  ChronoForms / ChronoConnectivity) and fails with "0 - Fehler: 0 … Call to a member function
  label() on null". It was probably a course listing or registration form — **(inferred)**.

---

## 4. Tech

- **CMS:** Joomla (`<meta name="generator" content="Joomla! - Open Source Content Management">`).
  Asset paths `/media/jui/…` and jQuery + jQuery Migrate indicate **Joomla 3.x** **(inferred)** —
  Joomla 3 reached end of life in August 2023.
- **Template:** JoomShaper `shaper_educon` (an education-themed template) on the **Helix3** framework
  (`/plugins/system/helix3/`), Bootstrap 3-era markup (`col-md-*`, `hidden-xs`, `pull-left`).
- **Extensions visible:** SP Page Builder (`com_sppagebuilder`, most pages built with it), Smart
  Slider 3 (homepage hero), ChronoEngine/cegcore2 (Weiterbildungen), Magnific Popup, jQuery parallax,
  Font Awesome 4.
- **Third parties:** Cookiebot consent (`consent.cookiebot.com/uc.js`, auto-blocking mode), Google
  Fonts loaded from `fonts.googleapis.com` (Open Sans), Facebook Page plugin iframe on the homepage,
  YouTube links (4), share links to Facebook / Twitter / Google+ (discontinued) / LinkedIn on articles.
- **Hosting:** domainfactory GmbH (per Impressum); technical implementation by a local IT service
  provider (per Impressum).
- **Languages:** German only (`lang="de-de"`). No language switcher, no English or other languages —
  notable because Jugendmigrationsdienst / Asylverfahrensberatung serve migrants.
- **Accessibility features: none found.**
  - No accessibility statement (Erklärung zur Barrierefreiheit), no feedback mechanism.
  - No Leichte Sprache, no DGS / sign-language videos.
  - No font-size or contrast switcher, no skip link.
  - ARIA only from Smart Slider (3 `aria-label`s on the homepage).
- **Brand colours seen (template preset):** red `#e00d0d` / `#e30713` / `#c5111b`, grey `#959595`,
  font Open Sans.

---

## 5. UX / design problems worth fixing

**Navigation & information architecture**
1. **Deep, wide mega-menu:** 73 links, up to 4 menu levels (e.g. Einrichtungen → Altenhilfe… →
   Sozial- und Suchtzentrum → "Weitere besondere Wohnform für chronisch mehrfachgeschädigte
   Abhängigkeitskranke"). Long, jargon-heavy labels; organised by internal department, not by
   visitor need (e.g. "I need care for a parent", "I'm looking for a Kita").
2. **Parent items are not pages** (9 × `javascript:void(0)`: Über uns, Einrichtungen, Karriere,
   sub-groups). No overview pages, no breadcrumbs; the menu is the only way in.
3. **Label/URL mismatches:** menu says "Einrichtungen", URLs say `/angebote/`; "Freiwilligenmanagement"
   → page "Ehrenamt"; "Geschütztes Wohnangebot für Frauen" → slug `telefonberatungsangebot-…`;
   "Ortsgruppen" → `ortsvereine`; typo `iberatung` in URL; title-unrelated slugs (`ambulante-soziotherapie-4`).
4. **Hidden pages:** sub-pages reachable only via "mehr Informationen" links (e.g.
   `…/ambulanter-pflegedienst/ambulante-dienste-schneeberg`, `/index.php/component/sppagebuilder/130-ergotherapie`).
5. **No site search.**

**Broken / outdated content**
6. **Weiterbildungen page returns HTTP 500** with a raw PHP error, but is promoted on the homepage.
7. **Broken link** on the Kita overview: "Weg ins Leben Johanngeorgenstadt" → `…/weg_ins_leben` → 404
   (menu uses `weg-ins-leben`).
8. **Malformed PDF link** on Stellenausschreibungen (`https:/images/…`).
9. **Closed service still in the menu:** Sozial- und Schuldnerberatung announces it ceased on
   01.01.2026, but stays in navigation.
10. **Stale dates:** Pflegekurse says "Der nächste Pflegekurs … startet am 16.04.2026"; job PDFs dated
    2024; news item slug `…familienurlaub-2022` reused for 2026 content.
11. **Soft 404s:** missing pages redirect to `/index.php/404errorpage` with status 200 (bad for SEO
    and monitoring); `robots.txt` is missing.
12. **Contact data inconsistencies** on Ansprechpartner: at least one card's email link points to a
    different person's address; a role without a name reuses another person's contact; on
    Schuldnerberatung a `mailto:` href differs from its visible address. Root cause: contact details
    re-typed per page instead of stored once.
13. **Privacy:** private (gmail/web.de/freenet) addresses and mobile numbers of volunteers are
    published; Datenschutzerklärung is short (~590 words), cites a non-existent contact form and a
    Facebook "Gefällt mir" plugin, and does not mention Cookiebot, Google Fonts or YouTube; Haftungs-
    ausschluss cites the Telemediengesetz (replaced by the DDG in 2024). Impressum labels the VAT
    ID line as "Handelsregister" **(inferred: it is a USt-IdNr. format)**.

**Content patterns**
14. **Jobs are PDF-only:** detail page = one PDF link. Not searchable, not mobile-friendly, not
    screen-reader-friendly (PDF accessibility unverified), no structured data (Google for Jobs), no
    filters (location, area, full/part-time), no apply flow.
15. **Forms are PDF-only** (membership, family holiday grant, room request) — print, fill, return.
16. **News has no dates, no categories, no pagination**; older items are unreachable from the list.
    Knirpsenpost issues are "articles" containing just a PDF; link texts don't match the issue.
17. **Events buried in prose and PDFs** — no calendar, no "upcoming" list.
18. **Contact blocks duplicated:** the same facility contact appears twice in the HTML (desktop and
    mobile variants via `sppb-hidden-*` classes), and in-page jump menus are duplicated too
    (Kita Sonnenschein) — screen readers may hear both **(inferred: depends on CSS `display:none`)**.

**Accessibility (WCAG 2.2 AA / BITV)**
19. **Low contrast:** template preset sets `body { color: #959595 }` → ~3.0:1 on white (needs 4.5:1).
    Page-builder blocks may override it per element — not verified visually. Brand red `#e00d0d` on
    white is ~4.96:1 (passes for text, fine for large text/UI).
20. **Heading structure:** the logo is the `<h1>` on every page; news detail pages have no heading for
    the article title at all (title is a paragraph); homepage has two `<h1>`s; levels are skipped
    (h1 → h3/h4 on Stellenausschreibungen, news).
21. **Alt text:** gallery images use `alt="Image"` (8 of 9 on Kita Sonnenschein, 10 of 11 on Feiern
    und Übernachten); hero slide `alt=""`.
22. **Generic link texts:** "mehr Informationen", "Mehr lesen", "Mail", "Weiter"/"Zurück".
23. **Hover-only dropdowns** with flyouts opening to the left (`left: -240px`) and no-href parents —
    likely hard for keyboard users **(inferred from markup; not tested)**.
24. **Phone links** with spaces/hyphens and one with an empty `href` for a fax number.
25. **Slider ignores reduced-motion:** Smart Slider config has `prefersReducedMotion=false` and
    parallax/animation settings; currently only one slide is in it.

**Visual / technical debt**
26. Bootstrap 3 / jQuery-era template built for an education site; page-builder layouts per page,
    so pages look inconsistent and editors must hand-build each block **(inferred)**.
27. Mobile: a separate off-canvas menu duplicates the whole 73-link tree; content duplicated per
    breakpoint. Actual mobile rendering not tested.

---

## 6. Open questions for the client

1. **Structure:** Should navigation be organised by target group/need (Senioren & Pflege, Kinder &
   Familie, Beratung, Migration, Arbeiten bei der AWO …) instead of by department? Can we merge the
   7 Suchthilfe sub-pages and the 7 Seniorenarbeit sub-pages into fewer pages?
2. **Two organisations:** How should AWO Erzgebirge gGmbH and AWO Kreisverband Aue/Schwarzenberg e.V.
   be separated (press releases, Ortsgruppen, Selbsthilfegruppen, Mitglied werden, room rental)?
3. **Jobs:** Should job postings become structured web pages (title, location, area, hours, start
   date, deadline, description, contact) with the PDF optional? Do you want an online application
   form, or keep email to personal@…? Volunteers and internships in the same list or separate?
4. **Forms:** Which PDF forms should become online forms (membership, family holiday grant, room
   request, contact, course registration)? Where must submissions go (email per facility, central
   admin inbox, both)? Do any require signatures that rule out online submission?
5. **Weiterbildungen:** What was on the broken Schulungen/Weiterbildungen page? Is there a course
   catalogue with registration that should become an events/courses module?
6. **Events:** Do you want a central event calendar (Pflegekurse, Selbsthilfe meetings, Kita
   events, Flohmärkte), filterable by location?
7. **News:** Should news have dates, categories (e.g. per facility/area) and an archive? Should Kita
   newsletters (Knirpsenpost) and press releases live in the news system or a document library?
8. **Contacts:** Can contact persons be managed once and reused across pages? Which staff/volunteer
   names, photos, mobile numbers and private email addresses may be published (consent)?
9. **Facilities:** Confirm the full list of current facilities and services (e.g. Schuldnerberatung
   closed; Weg ins Leben link broken). Is a location map / "near me" search wanted?
10. **Accessibility:** Who writes the Erklärung zur Barrierefreiheit and handles feedback? Is
    Leichte Sprache and/or DGS (sign-language) content wanted, and for which pages? Are existing
    PDFs to be made accessible or replaced by HTML?
11. **Languages:** Are other languages needed (e.g. for Jugendmigrationsdienst, Asylverfahrensberatung)?
12. **Legal/privacy:** Who updates Datenschutzerklärung and Impressum? Keep Facebook embed, YouTube
    and Cookiebot? Is analytics wanted?
13. **Donations / membership:** Should online donation (e.g. PayPal, SEPA) or online membership be
    offered?
14. **Editors:** Who publishes content today (central PR vs. each facility)? Do facility heads need
    their own logins with rights limited to their pages?
15. **Migration:** Which old content must be migrated (all ~480 articles? only current)? Must existing
    URLs be redirected? Who owns the domain and current hosting contract (domainfactory)?
16. **Brand:** Are the red tones and Open Sans mandated by the AWO Bundesverband corporate design,
    and is there a current logo/style guide to follow?
