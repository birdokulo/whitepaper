---
title: Open official geodata for Europe
subtitle: Every address, street and building – free, in one format, easy to build on
version: 0.1
status: Draft
---

> [!NOTE]
> First draft, 2026-12-14. Notes like this one and the section "Open points" stay in the Markdown only – the PDF
> leaves them out. Statements that are not verified yet are marked **OPEN**. The survey of Section 2 is birdokulo's
> own (2026-12-14, `birdokulo/docs/sources.md`); the legal texts were read on EUR-Lex the same day.

## 1. Summary

Europe has decided that its official geodata should be open. INSPIRE has asked for common formats since 2007; since
9 June 2024 the Implementing Regulation (EU) 2023/138 obliges every Member State to publish its addresses, buildings,
cadastral parcels and administrative units free of charge, under CC BY 4.0 or a freer licence, through APIs and as
a bulk download.

In practice, a developer who wants to find an address anywhere in Europe still meets dozens of different answers. We tried
it in December 2026 for every country from Portugal to Ukraine: some publish one clean file a day, some ask for an
account and a written application, some offer a JavaScript client and no file at all, and some publish nothing. Every
country has its own format, coordinate system, field names and licence text. Nobody can build on that without
writing a converter per country – so most applications use OpenStreetMap or a commercial service from outside the
Union, and the official data, paid for by the public, goes unused.

This paper describes where that could lead instead: **every official address, street and building in Europe – free,
in one simple delivery format, behind one simple protocol, and easy to build into one's own applications** – while
each country keeps its data, its systems and its responsibility. It proposes the delivery profile, shows with
birdokulo – a free geocoder with its own map engine – that the idea works, and names the steps to get there.

## 2. Where Europe stands

### The law

- **INSPIRE** (Directive 2007/2/EC) defines addresses, buildings and cadastral parcels as spatial data themes and
  asks for network services to find, view and download them.
- The **Open Data Directive** (Directive (EU) 2019/1024) makes public data re-usable. Its Article 14(1) lets the
  Commission list *high-value datasets* that are "available free of charge", "machine readable", "provided via APIs"
  and "provided as a bulk download, where relevant". It "builds on the existing access regimes in the Member States
  and does not change the national rules for access to documents" (recitals).
- **Implementing Regulation (EU) 2023/138** lists them. It was published on 20 January 2023, entered into force on
  the twentieth day after and applies "from 16 months after entry into force" (its final article) – 9 June 2024. Its geospatial
  category includes *Addresses* and *Buildings* as INSPIRE defines them. The key attributes of an address are a unique
  identifier, a geometry, the address locator (house number), the thoroughfare name, the administrative units, the
  postal descriptor (postcode) and the date of the last update; of a building a unique identifier, the footprint, the
  number of floors and the type of use. They are to be published under "the Creative Commons BY 4.0 licence or any
  equivalent or less restrictive open licence", in an open machine-readable format, "through application programming
  interfaces … and bulk download", "in their most up-to-date version" (Annex, 1.2). Member States report on their
  implementation two years after entry into force and every two years after, on request (Article 5).
- Bodies that must earn their costs could be exempted from "free of charge" for "no more than two years following the
  entry into force" of the implementing act (Directive 2019/1024, Article 14(5)) – that is, until February 2025.

So, on paper, the addresses and building footprints of every Member State are open data today. Three-dimensional
building models are not part of the list.

### The practice (December 2026)

We looked for each country's official addresses with a point per address and tried to fetch them as a developer
would: without an account, without accepting terms by hand, with a plain HTTP client.

| What we found | Countries |
|---|---|
| One open file (or a few) for the whole country, fetched in minutes | Austria, Belgium, Croatia, Czechia, France, Latvia, Luxembourg, the Netherlands, Poland, Slovakia, Switzerland and Liechtenstein, Norway |
| Open, but through a paged web service rather than a file | Finland (3,879,424 addresses in 40 pages), Iceland, the Faroe Islands |
| Open, but coordinates only where municipalities entered them | Italy (18.4 of 27.5 million access points, 67 %, as of March 2026) |
| Free, but behind an account, an application or terms accepted in an application | Denmark, Sweden, Slovenia, Estonia (JavaScript application or SFTP restricted abroad) |
| Published under a licence of its own that forbids passing the data on | Spain's cadastre (a CC BY 4.0 alternative, CartoCiudad, has no direct download link we could find) |
| Licence unclear | Lithuania, Serbia (portal not readable by a client), Poland (its terms say "free for any use", the licence is not named) |
| No open national dataset found | Hungary, Romania, Bulgaria, Greece, Cyprus, Malta; outside the Union Albania, Bosnia and Herzegovina, Montenegro, North Macedonia, Kosovo, Moldova |
| Sold | Ireland, Northern Ireland; Great Britain's full addresses (its open product has points without address text) |

Germany shows both sides within one country. Fifteen of its sixteen states publish house coordinates openly, each in
its own variant of the national format and each on its own portal; Bayern sells them. The nationwide product of
all states is not open data. One state switched its downloads off for almost four weeks (20 November to 14 December
2026) for security reasons; another needs a free account, a third prepares each download as a job.

Seen from a developer, the obstacles are rarely the law – they are:

1. **Access:** accounts, applications, CAPTCHAs, JavaScript download clients without a file list.
2. **Format:** a different file layout, field set and coordinate system per country, often per region.
3. **Licence:** a text per country, sometimes only in a PDF, sometimes contradicting the metadata.
4. **Stability:** download addresses that change with every release, no checksums, no notice of changes.
5. **Coverage:** postcodes missing (most German states, Italy), coordinates missing (Italy), a point on the
   parcel rather than at the door (Luxembourg).

Where it works, it works very well: Austria (one CSV twice a year), Switzerland (a daily file, entrance
coordinates, a STAC catalogue), France (a daily national file with the kind of each position) and Norway (a weekly
national CSV) show that one file per country, at a stable address, is enough.

## 3. Why it matters

- **Precision:** official house coordinates stand at the building or its entrance, by law and maintained by the
  authority that assigns addresses. OpenStreetMap is remarkable, but where both exist in Germany it held between 70.5 % and
  96 % of a state's addresses (birdokulo's measurement, December 2026).
- **Public services:** emergency dispatch, statistics, planning, health and schools need the same addresses across
  borders – most of all along them.
- **Sovereignty:** where the official data is hard to use, Europe's applications geocode with services from outside
  the Union. **OPEN:** figures on how much.
- **Innovation:** the Open Data Directive names small companies as the main beneficiaries. A small company cannot
  write and maintain forty converters.

## 4. The vision

Every official address, street and building in Europe is

1. **free** – CC0 or CC BY 4.0 with one short attribution line, stated in the data itself, fetchable without an
   account;
2. **uniform** – delivered in one simple common profile beside whatever each country publishes today;
3. **reachable the same way** – one small protocol: a catalogue that lists the files, their dates and checksums, at
   addresses that do not change;
4. **easy to build on** – loaded by free tools in one step: "Europe" becomes a list of URLs, not a project.

Nothing is centralised. Each country keeps its registers, its systems, its update cycle and its responsibility; the
common profile is one more output of what it already publishes, and anybody can mirror, combine and serve it. A
European portal, if there is one, is a list of national catalogues, not a copy of the data.

## 5. A delivery profile

INSPIRE's data specifications are complete and complex: GML application schemas that few application developers
read. The profile proposed here is the opposite – deliberately small, a common denominator that every national
dataset can be turned into automatically. It does not replace INSPIRE; it is a simple view of the same data, and it
implements the high-value dataset arrangements as they stand.

**Files.** One file per country (or per region where a country is organised so), as GeoParquet or as CSV with a fixed
header, UTF-8, coordinates in ETRS89 longitude and latitude (EPSG:4258) beside the national projection where useful.
**OPEN:** GeoParquet or CSV first, and whether both.

**Addresses** – the key attributes of Regulation 2023/138, nothing more mandatory:

| Field | Content |
|---|---|
| `id` | the national persistent identifier |
| `lon`, `lat` | the address point |
| `position` | what the point is: `entrance`, `building`, `parcel`, `postal`, `interpolated` |
| `number`, `addition` | the house number split as the register keeps it (`7`, `a`; ranges such as `7-9` kept) |
| `street` | the thoroughfare name; further languages in `street:<lang>` |
| `postcode` | where the register has it |
| `place`, `municipality`, `municipality_code` | the administrative units, with the national code |
| `updated` | date of the last change of the record |

**Buildings** – a footprint, the number of floors and the use, as the regulation asks, plus a link to a 3D model
where one exists (CityGML or CityJSON, by tile).

**Streets** – the axis of each named street with its identifier, where a register keeps it (**OPEN:** which
countries do).

**Catalogue.** One JSON document per publisher at a stable URL: for every file its URL, size, SHA-256, date of the
data, licence (an SPDX identifier) and attribution text, and the date of the next planned update. STAC, which
Switzerland already uses, or an INSPIRE ATOM feed can carry the same; the profile names the fields, not the
container. **OPEN:** which of the two to recommend.

**Rules of delivery.** No account, no CAPTCHA, no JavaScript needed to find a file; the same URL for "the latest"
and dated URLs for each release; ranges (HTTP range requests) and checksums, so mirrors and incremental updates work;
changes announced in the catalogue.

## 6. Proof that it works: birdokulo

birdokulo is a free geocoder (AGPL-3.0) with its own map engine (MIT), written in Rust, published by falkOSS. It reads
the official house coordinates of the German states – one national format in many variants, plus Shapefile, GML and
web services – together with OpenStreetMap, and answers from one file on one server:

- Germany from 14 official sources and OpenStreetMap: 22,297,864 addresses in 1,225,679 streets, built in 12 minutes,
  an index of 981 MB, a median answer of 5.7 ms (2026-12-11, one machine; spec § 8).
- Its map engine draws vector tiles on the client's GPU (native, Flutter, browser) from the same open data – Germany
  with its nine neighbours as context, 3D buildings from the states' LoD2 models.
- It already writes a common intermediate format from every national source it reads – the profile of Section 5 is
  that format, written down for others.

What birdokulo offers towards the vision, as free software:

1. **Converters** from each national format to the common profile – the source modules it needs anyway.
2. **A check** of a published dataset as a developer meets it: reachable without an account, bulk download, licence
   stated, checksums, number of addresses with coordinates, distance to OpenStreetMap – the survey of Section 2 as a
   tool, for publishers to run on their own data.
3. **A European demonstration** built from the open national files only, with figures per country, published once
   the licences of the combination are clear.
4. **Feedback to the publishers:** addresses where the official data and OpenStreetMap disagree by far, collected
   and reported back.

## 7. The way there

1. **Show it:** the profile, the converters for the countries that publish openly today and the check, as free
   software; a yearly report "How open are Europe's addresses?".
2. **Talk to those who decide:** the national mapping and cadastral agencies and their association EuroGeographics;
   the Commission, which receives the Member States' reports on the high-value datasets, and the Joint Research
   Centre, which maintains INSPIRE (**OPEN:** the right units and contacts); in Germany the AdV and the BKG.
3. **Start with willing countries** – those that already publish one open file (Austria, Czechia, France, the
   Netherlands, Switzerland) – and extend in rings: German-speaking countries, Germany's neighbours, the Union,
   the rest of Europe.
4. **Fund it as public-interest infrastructure,** not as a contract per authority. **OPEN:** which programmes fit
   (for example NLnet / NGI Zero, the Sovereign Tech Agency) and their current calls.

What falkOSS does not propose: to run a central European database, to take over national systems, or to replace
INSPIRE.

## 8. Licences and governance

The paper is published under CC BY 4.0. birdokulo is free software (AGPL-3.0-or-later; the map engine and the SDKs
MIT), published by falkOSS – everything included, no telemetry. The profile of Section 5 is meant to be free for
anyone to implement; where it should be maintained once others use it is **OPEN**.

## Sources

- Directive 2007/2/EC (INSPIRE). <https://eur-lex.europa.eu/eli/dir/2007/2/oj> (not re-read for this draft).
- Directive (EU) 2019/1024 on open data and the re-use of public sector information, Article 14 and recitals.
  <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L1024> (read 2026-12-14).
- Commission Implementing Regulation (EU) 2023/138, OJ L 19, 20.1.2023, p. 43; Articles 3–5, 7 and Annex 1.
  <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R0138> (read 2026-12-14).
- birdokulo, "Official addresses in Europe" and the German sources, with every publisher's page:
  <https://birdokulo.github.io/birdokulo/sources.html> (survey of 2026-12-14).
- birdokulo specification § 8 (measurements): <https://birdokulo.github.io/birdokulo/spec.html>.

---

## Open points

- OPEN: verify the INSPIRE references (themes, annexes) against the directive's text.
- OPEN: whether Regulation 2023/138 says anything on registration for API access (not in the passages read); what the
  Member States' reports (Article 5) say per country.
- OPEN: the Commission's and the JRC's responsible units; EuroGeographics' current pan-European work (Open Maps for
  Europe) and how it relates.
- OPEN: figures for Section 3 (use of non-European geocoders; cost of national converters).
- OPEN: CSV or GeoParquet; STAC or ATOM; the street axis per country.
- OPEN: legal review of combining ODbL (OpenStreetMap) with CC BY in one published dataset.
- OPEN: publisher and timing – falkOSS is not yet founded (*i. G.*); the shareholders' decision on publishing this
  paper.
