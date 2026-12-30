---
title: Open official geodata for Europe
subtitle: Every address, street and building – free, in one format, easy to build on
version: 0.3
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.1) is in this repository's history; its delivery profile and its steps
> are now in the main repository (`docs/design.md`, `docs/roadmap.md`). Notes like this one and the section "Open points"
> stay in the Markdown only – the PDF leaves them out. Statements that are not verified yet are marked **OPEN**.

*This paper says why birdokulo exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/birdokulo/birdokulo).*

## 1. The problem

Somebody calls an ambulance and names a street and a number. A nurse plans the visits of the day. A parcel, a pizza, a
polling card, a fibre cable, the question whether the new flat lies in the catchment area of the school: behind each of
them stands the same small task. Words that a person says have to become a place on the map. The trade calls it
*geocoding*.

It looks solved. Type an address into a phone and a pin drops. But look at who drops the pin, and what they learn. Every
address that is looked up is sent to somebody. The addresses a care service looks up are the homes of its patients. Those
of a law firm are its clients. A single address says little; a day's list says a great deal.

And the answer comes on conditions. Google's terms for its geocoder, for example, allow the coordinates to be kept for
30 days. For longer they may be kept only for the one user they were looked up for, and must not be shared with others
[1]. A municipality that asks such a service where its own houses stand may not make a list of the answers for
everyone.

That is the odd part. **The best answer already exists, and the public has paid for it.** Houses do not number themselves.
An authority assigns each number, surveys the building and keeps a register. Nobody knows better where number 7 is.
Europe has even decided by law that these registers are to be open to everyone. Yet hardly anyone who builds an application
can use them, because each country, and often each region, hands them out in its own way.

So three things go unused at once: the best data, the law that opened it, and the chance to look up an address without
telling a stranger.

## 2. How it came to this

House numbers were never made for visitors. The historian Anton Tantner has shown that they came up in the eighteenth
century so that the state could reach into the house: to recruit and to billet soldiers, to levy taxes, to police.
That numbers help people find their way is an argument the officials do not seem to have used at all. In the Habsburg
lands a decree of 8 March 1770 had numbers painted above the doors, in the order in which the commission walked by, as
part of a census that prepared a new way of recruiting [2].

From this instrument of control grew something everybody needs. But it stayed what it was at the beginning: a matter of
authorities, each with its own register.

**Denmark** showed early what lies in it. There, about 270 municipalities each set their own terms and prices for
address data; the post and the emergency services kept rival collections, and private ones sprang up beside them. From
2003 an agreement made the data free of charge, fully in effect from 2005. A study for the Danish authority put the
direct benefit for the years 2005 to 2009 at 62 million euros, against costs of 2 million [3].

**Volunteers** did not wait for their governments. OpenStreetMap collects addresses by hand, all over the world, and
OpenAddresses keeps a list of official sources with a description of how to read each one [4].

**The European Union** went by way of the law, in three steps. INSPIRE, a directive of 2007, named addresses,
cadastral parcels and buildings among the themes for which the Member States are to offer common services [5]. The
Open Data Directive of 2019 let the Commission name datasets of high value that must be free of charge,
machine-readable and available through interfaces and, where relevant, as a bulk download [6]. And the implementing
regulation of 2023 did name them: addresses with their house number, street, postcode and coordinates, and buildings
with their footprint, number of floors and use, under the licence CC BY 4.0 or a freer one, through an interface and
as a bulk download, "in their most up-to-date version" [7]. It has applied since 9 June 2024.

On paper, then, every house number of the Union is open data. We went to see.

## 3. What there is today

### Where Europe stands

In December 2026 we looked for the official addresses of every country from Portugal to Ukraine and tried to fetch them as
a developer would: without an account, without accepting terms by hand, with a plain program [8].

| What we found | Countries |
|---|---|
| One open file, or a few, for the whole country, fetched in minutes | Austria, Belgium, Croatia, Czechia, France, Latvia, Luxembourg, the Netherlands, Poland, Slovakia, Switzerland and Liechtenstein, Norway |
| Open, but through a service that hands the data out page by page or on request | Finland, Iceland, the Faroe Islands |
| Open, but with coordinates only where the municipality entered them | Italy (18.4 of 27.5 million, 67 %, March 2026) |
| Free, but behind an account, an application or terms to be accepted | Denmark, Sweden, Slovenia, Estonia (web application, or a server restricted abroad) |
| Open, but in one file per province | Spain (CartoCiudad, 52 provinces; the cadastre beside it has a licence of its own that forbids passing the raw data on) |
| File or register found, licence unclear | Lithuania, Serbia |
| Feed under maintenance when we looked | Portugal |
| No open national dataset found | Hungary, Romania, Bulgaria, Greece, Cyprus, Malta; outside the Union Albania, Bosnia and Herzegovina, Montenegro, North Macedonia, Kosovo, Moldova |
| Only in part | Ukraine (single communities) |
| Sold | Ireland, Northern Ireland; Great Britain's full addresses (its open product has points without the text of the address) |

Germany shows the whole of Europe within one country. Fifteen of its sixteen states publish house coordinates openly,
each in its own variant of a national format and on its own portal; Bavaria sells them. The product that covers all
states is not open data. One state switched its downloads off for more than three weeks at the end of 2026.

"Not found" means that we did not find it, not that it does not exist. But if someone who searches for days does not
find it, neither will a small company in an afternoon.

Seen from there, the obstacle is rarely the law. There are five others:

1. **Access:** accounts, applications, riddles against robots, download pages that no program can read.
2. **Format:** other files, other fields, other coordinate systems in every country, often in every region.
3. **Licence:** a text of its own per country, sometimes only in a PDF, sometimes at odds with the catalogue.
4. **Stability:** addresses for downloading that change with every release, no checksums, no notice of a change.
5. **Coverage:** postcodes missing, coordinates missing, a point on the plot instead of at the door.

And where it works, it works very well. Austria offers one file twice a year, Switzerland one a day with the entrance of
every house, France one a day that says of each point what it stands for, Norway one a week. Nothing more is needed: **one
file per country, at an address that stays.** These countries have already proved the idea of this paper.

### Who fills the gap

**OpenStreetMap** is one of the great works of the commons, and in many places the only free map there is. Two good
geocoders stand on it. *Nominatim* searches it by name and address and can be installed on a server of one's own [9]; its
public service, run on donated servers, asks for at most one request a second and forbids suggestions while
typing [10]. *Photon* offers just that, in several languages and forgiving of typing errors; for the whole planet it
recommends 64 GB of memory [11]. What neither can do is find a house that no volunteer has entered. Where we could
compare in Germany, OpenStreetMap had between 70.5 % and 96 % of a state's official addresses [12].

**OpenAddresses** goes to the official sources and has been doing for years, worldwide, what this paper asks for. It
collects what is published, but cannot change how it is published: every source keeps its own licence, and each needs
its own description of the fields [4]. **Overture Maps** builds on it and on others: more than 475 million addresses
in 41 countries, with mixed licences, still marked as an alpha version; Germany is covered only in part [13].

**The mapping agencies** themselves have shown that they can work together. Their association EuroGeographics published
harmonised maps of Europe under one licence, with money from the Union, and in a prototype even parcels,
buildings and addresses of a few countries [14].

**The commercial services** are convenient, fast and often excellent. Their price is not only money: the question goes to
them, and the answer comes on their terms.

What is missing is the piece between the registers and the people: official data that arrives in one form, and a tool that
anybody can run themselves to make something of it.

## 4. The idea

**Whoever wants to find an address should not have to ask anyone.** Neither a company for permission, nor an authority for
a file, nor a programmer for the forty-first converter.

That takes two halves, and birdokulo is meant to join them.

The first half is **a common form for the data**. Not a new standard that replaces the old: INSPIRE's specifications
are complete, and complex accordingly. Nor a central database in Brussels. We propose one more output of what each
country has already: a small, plain file with the few fields the regulation asks for, at an address that does not
change, with its date, its licence and its checksum beside it. It lists places, not people: no names, no residents, no
owners. Each country keeps its register, its systems and its responsibility. Europe then is a list of files, not a
project.

Nobody has to wait for that. As long as a country publishes only its own format, a free converter can turn it into the
common form. Each converter is a proof that the step is small, and each one is meant to become unnecessary.

The second half is **a tool that proves it**: a free geocoder with a map of its own, which reads the official data and
OpenStreetMap and runs wherever its users want it. Six principles guide it:

- **The question stays in the house.** Who looks up an address on their own server tells nobody.
- **Addresses are not just text.** `7–9` is a block, `72 & 74` a list, "Str." a street. Whoever knows that finds more than a
  search for letters does.
- **Honest answers.** Every result says how good it is: this very door, somewhere in between, or only the street. A guess is
  never passed off as a find.
- **Sources stay visible.** The register and the volunteers' map remain layers of their own, each with its origin and its
  licence. They complement each other; neither is swallowed by the other.
- **Small enough for everyone.** A town hall or a club should be able to run it without a data centre.
- **What helps us helps others.** What is learned in reading a country's data – its format, its gaps, its mistakes – goes back
  to those who publish it and to those who want to use it.

### The map belongs to it

An address is found when somebody can see where it is. But a map tells on people just as a search does: whoever loads
it piece by piece from a stranger's server shows that server which street they are looking at. So the map has to come
from the same house as the answer.

birdokulo therefore prepares its map itself, from OpenStreetMap and from the official models of buildings and terrain,
and the user's own device draws it. The search and the map can be used together or each on its own.

## 5. The vision

Every official address, street and building in Europe is

1. **free** – under a licence that everybody knows, stated in the data itself, fetched without an account;
2. **uniform** – in one simple form, beside whatever a country publishes for its own purposes;
3. **reachable the same way** – a small catalogue names the files, their dates and their checksums, at addresses that stay;
4. **easy to build on** – "Europe" is one step in a program, not a year of work.

What becomes of that?

An ambulance control centre near a border finds the house on the other side as surely as the one on this side. Today it
is most of all along the borders that the registers end.

A care service plans its rounds on a computer in its own office. No one outside learns who is being cared for.

A small company in Riga or Porto has an idea that needs addresses and starts the same afternoon, with the same data as
the largest in the world. The Open Data Directive had companies like this one in mind: it calls charges for public
data an important barrier for start-ups and small firms [6].

A municipality notices that a new street is missing on the maps, because its register and the volunteers' map are laid side
by side every night. The volunteers get a hint, the authority another one, and both get better.

A village that wants its own map, with footpaths, benches and defibrillators, puts it on top of official houses and streets
and shows it on its own page, drawn on its visitors' devices, without a third party watching.

And once a year anyone can read how open Europe's addresses really are: country by country, tried out rather than asked for,
with praise where it works.

It need not begin everywhere at once. If a few countries go ahead, those that already offer a good file today, the
others can see what it brings. **That is the aim: that the registers the public has paid for serve the public – and that
finding a place gives nobody away.**

What we do not want is just as clear: no European central database, no take-over of national systems, no replacement for
INSPIRE or for OpenStreetMap.

## 6. Why free and open

Data that belongs to all needs a tool that belongs to all. If the only good way to open a public register led through one
vendor's program, the register would be public in name only.

There is also a plainer reason. "We do not store your searches" is a promise one has to believe of a service. With a
program that runs in one's own house and whose source anyone can read, there is nothing to believe.

And there is the bad day. When the line to the outside is down, a service on the internet finds nothing. A geocoder in
the control centre's own rooms still knows every street.

birdokulo is therefore free software. It is published by [falkOSS](https://falkoss.org), which is being founded to
work for the common good and measures itself against its [manifesto](https://github.com/falkoss/manifesto). The
geocoder and the program that prepares the map are under AGPL-3.0-or-later, so that improvements stay free even when
somebody offers them as a service; what draws the map in an app, and the building blocks for apps, are under MIT, so
that anyone can build them into their own programs. One edition, everything included, no telemetry. The common form
for the data is meant for everyone, with or without birdokulo, and this paper is under CC BY 4.0: agencies, ministries
and competitors are welcome to copy from it.

## 7. The name

```
birdo  (Esperanto: bird)
okulo  (Esperanto: eye)
birdokulo – a bird's eye
```

*birdokulo* is Esperanto: *birdo* (bird) and *okulo* (eye) [15] – a bird's eye, the view from above that sees every
street and every house. Say *bir-do-KU-lo*. On the command line it is `birdokulo`, with `birdo` – Esperanto for bird –
as a short alias.

The mark is the eye of a golden eagle, drawn like a measuring instrument: the iris is a scale, and a crosshair runs
through the pupil. It is the eye that finds the place.

## Sources

Web pages retrieved on 2026-12-30 unless noted otherwise.

[1] Google Maps Platform, *EEA Service Specific Terms*, section 6.2 (Geocoding API, caching).
<https://cloud.google.com/terms/maps-platform/eea/maps-service-terms>

[2] Anton Tantner, *Addressing the Houses: The Introduction of House Numbering in Europe*, Histoire & mesure XXIV-2, 2009.
<https://journals.openedition.org/histoiremesure/3942?lang=en>

[3] *Denmark's Open Address Data Set*, Open Data's Impact (GovLab), with the figures of the Danish study of 2010.
<https://odimpact.org/case-denmarks-open-address-data-set.html>

[4] OpenAddresses, README and contributing guide. <https://github.com/openaddresses/openaddresses>

[5] Directive 2007/2/EC (INSPIRE), recital 3, Annex I (addresses, cadastral parcels) and Annex III (buildings).
<https://www.legislation.gov.uk/eudr/2007/2/contents>

[6] Directive (EU) 2019/1024 on open data and the re-use of public sector information, Article 14 and recitals.
<https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L1024> (retrieved 2026-12-14)

[7] Commission Implementing Regulation (EU) 2023/138, OJ L 19, 20.1.2023, p. 43; Annex, section 1.
<https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R0138>

[8] birdokulo, *Official addresses in Europe* and the sources of the German states, with every publisher's address; survey of
2026-12-14. <https://birdokulo.dev/sources.html>

[9] Nominatim, documentation. <https://nominatim.org/release-docs/latest/>

[10] OpenStreetMap Foundation, *Nominatim Usage Policy*. <https://operations.osmfoundation.org/policies/nominatim/>

[11] Photon, README. <https://github.com/komoot/photon>

[12] birdokulo, *Getting the data*, comparison of December 2026. <https://birdokulo.dev/data.html>

[13] Overture Maps Foundation, documentation, *Addresses*. <https://docs.overturemaps.org/guides/addresses/>

[14] EuroGeographics, *Open Maps for Europe*. <https://eurogeographics.org/open-maps-for-europe/>

[15] Reta Vortaro, articles *bird/o* and *okul/o*. <https://www.reta-vortaro.de/revo/art/bird.html>,
<https://www.reta-vortaro.de/revo/art/okul.html>

---

## Open points

- OPEN: whether Regulation 2023/138 says anything on registration for access through an interface; what the Member States'
  reports (Article 5) say per country.
- OPEN: figures on how much of Europe's geocoding goes to services outside the Union, and what national converters cost.
- OPEN: what followed EuroGeographics' project after 2022 and how it relates to this proposal.
- OPEN: whether national licences and terms were read correctly – the survey of [8] marks its own gaps; Poland's file is
  "free for any use", but the name of its licence was not found.
- OPEN: a legal review of combining OpenStreetMap (ODbL) with official data in one published dataset.
- OPEN: publisher and timing – falkOSS is not yet founded (*i. G.*); the shareholders' decision on publishing this paper.
