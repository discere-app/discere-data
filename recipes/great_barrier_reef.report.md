# Bericht: Great Barrier Reef & Korallenmeer (`recipes/great_barrier_reef.json`)

Erzeugt von `scripts/build_deck.py`. Daten bestimmen die Reihenfolge, Verbreitungsdaten und Führer bestätigen das Vorkommen, die Highlights sind von Hand gewählt.

- Referenz-DB: v3 (FishBase v26.06, SeaLifeBase v26.06)
- Salz/Süß: FishBase/SeaLifeBase v25.04 (species.parquet)
- iNaturalist: 1594 Taxa (Seiten: 4)
- OBIS: 4495 Arten mit Nachweisen außer iNaturalist
- Bild: https://upload.wikimedia.org/wikipedia/commons/thumb/0/09/Agincourt_Reef%2C_Great_Barrier_Reef%2C_Queensland_%28483804%29_%289440777727%29.jpg/330px-Agincourt_Reef%2C_Great_Barrier_Reef%2C_Queensland_%28483804%29_%289440777727%29.jpg — Robert Linsdell, CC BY 2.0, https://commons.wikimedia.org/wiki/File:Agincourt_Reef,_Great_Barrier_Reef,_Queensland_(483804)_(9440777727).jpg

## Gebiete

- iNaturalist: Great Barrier Reef, AU (50423), Great Barrier Reef World Heritage Site, QL, AU (131021), New Caledonia (7083), New Caledonia (with lagoon), NC (176505), Vanuatu (7082)
- OBIS: Great Barrier Reef und westliches Korallenmeer, Neukaledonien und Vanuatu
- FishBase/SeaLifeBase-Verbreitung: 036:AU-QLD, 540, 548

## Übersicht

- Arten der Reihenfolge-Quelle, aufgelöst: 1585; nicht aufgelöst: 6
- ausgeschlossen: 559
  - zu wenige Nachweise: 496
  - zu klein: 31
  - kein Meeresfisch: 27
  - nur tiefer als die Tauchgrenze: 4
  - von Hand ausgeschlossen: 1
- Kandidaten nach den Filtern: 1026
- Deck: 156 Arten (Level 1: 46, Level 2: 60, Level 3: 50); Umfang laut Rezept 40/60/50 plus Highlights
- Highlights: 7 im Deck, 0 verworfen

## Zu entscheiden

Warnungen, keine Ausschlüsse: Jede Zeile wird im Rezept entschieden (`exclude` mit Grund, Level) oder bewusst belassen. Schwellen: `warnings` im Rezept.

| Art | Subdeck | Warnung | Zahlen |
|---|---|---|---|
| *Neoglyphidodon nigroris* | level-2 | wenige Beobachter | 311 von 601 Beobachtungen von 2 Personen (52 %); 108 Beobachter insgesamt |
| *Stegastes lacrymatus* | level-2 | wenige Beobachter | 285 von 556 Beobachtungen von 2 Personen (51 %); 134 Beobachter insgesamt |
| *Salarias alboguttatus* | level-2 | wenige Beobachter | 361 von 516 Beobachtungen von 2 Personen (70 %); 63 Beobachter insgesamt |
| *Pomacentrus amboinensis* | level-2 | wenige Beobachter | 272 von 494 Beobachtungen von 2 Personen (55 %); 89 Beobachter insgesamt |
| *Diodon hystrix* | level-2 | wenige Beobachter | 250 von 457 Beobachtungen von 2 Personen (55 %); 84 Beobachter insgesamt |

## Hinweise: Namen

Diese Arten führt das Deck nicht unter dem bevorzugten Namen der Referenz-DB, sondern unter dem der Quelle, bei iNaturalist unter dem, unter dem sie in der Region zählt. Nichts zu entscheiden: Die App löst jeden davon über die Synonyme der Referenz-DB zur selben Art auf.

| Name im Deck | Subdeck | Referenz-DB |
|---|---|---|
| *Concholabrus fasciatus* | level-3 | *Cheilinus fasciatus* |
| *Acanthaster solaris* | invertebrates | *Acanthaster planci* |
| *Pteraeolidia semperi* | invertebrates | *Pteraeolidia ianthina* |

## Verworfene Highlights

Keine.

## iNaturalist-Namen zugeordnet

Laut `recipes/inat_names.json`: iNaturalist nennt die Art anders als die Referenz-DB; die Zählung kommt zu der der Referenz-DB-Art.

| iNaturalist | Referenz-DB | iNat | Art | Beleg |
|---|---|---|---|---|
| *Coris schroederii* | *Coris batuensis* | 318 | Abspaltung | https://www.inaturalist.org/taxon_changes/157302 |
| *Pseudanthias cheirospilos* | *Pseudanthias squamipinnis* | 205 | Abspaltung | https://www.inaturalist.org/taxon_changes/147467 |
| *Eviotops sebreei* | *Eviota sebreei* | 72 | Umbenennung | https://www.inaturalist.org/taxon_changes/178922 |
| *Pinnoctopus dierythraeus* | *Callistoctopus dierythraeus* | 42 | Umbenennung | https://www.inaturalist.org/taxon_changes/172610 |
| *Eviotops atriventris* | *Eviota atriventris* | 23 | Umbenennung | https://www.inaturalist.org/taxon_changes/178886 |
| *Eviotops bacatus* | *Eviota bacata* | 23 | Umbenennung | https://www.inaturalist.org/taxon_changes/178887 |
| *Eviotops prasites* | *Eviota prasites* | 17 | Umbenennung | https://www.inaturalist.org/taxon_changes/178916 |
| *Pinnoctopus aspilosomatis* | *Callistoctopus aspilosomatis* | 16 | Umbenennung | https://www.inaturalist.org/taxon_changes/172611 |
| *Pinnoctopus alpheus* | *Callistoctopus alpheus* | 14 | Umbenennung | https://www.inaturalist.org/taxon_changes/172612 |
| *Eviotops longirostris* | *Eviota longirostris* | 12 | Umbenennung | https://www.inaturalist.org/taxon_changes/178903 |
| *Pinnoctopus ornatus* | *Callistoctopus ornatus* | 8 | Umbenennung | https://www.inaturalist.org/taxon_changes/172615 |
| *Ascarosepion plangon* | *Sepia plangon* | 7 | Umbenennung | https://www.inaturalist.org/taxon_changes/131452 |
| *Eviotops spilotus* | *Eviota spilota* | 7 | Umbenennung | https://www.inaturalist.org/taxon_changes/178925 |
| *Acanthosepion ellipticum* | *Sepia elliptica* | 6 | Umbenennung | https://www.inaturalist.org/taxon_changes/131475 |
| *Eviotops nigriventris* | *Eviota nigriventris* | 4 | Umbenennung | https://www.inaturalist.org/taxon_changes/178908 |
| *Filistriatus sexfilis* | *Polydactylus sexfilis* | 2 | Umbenennung | https://www.inaturalist.org/taxon_changes/165559 |
| *Eviotops bifasciatus* | *Eviota bifasciata* | 2 | Umbenennung | https://www.inaturalist.org/taxon_changes/178889 |
| *Eviotops oculineatus* | *Eviota oculineata* | 2 | Umbenennung | https://www.inaturalist.org/taxon_changes/178909 |
| *Ascarosepion papuense* | *Sepia papuensis* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/131455 |
| *Ascarosepion pfefferi* | *Metasepia pfefferi* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/131489 |
| *Eviotops ancora* | *Eviota ancora* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/178883 |
| *Eviotops dorsogilvus* | *Eviota dorsogilva* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/178893 |
| *Eviotops sigillatus* | *Eviota sigillata* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/178924 |

## Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Hippocampus kuda* | 842 | Fast alle Beobachtungen stammen aus einem Monitoring in Nouméa, am Great Barrier Reef selbst ist das Seepferdchen kaum beobachtet. |

## Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Mobula alfredi* | Der Riffmanta versammelt sich das ganze Jahr an den Putzerstationen von Lady Elliot Island. | 133 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Cheilinus undulatus* | Der Napoleon, größter Lippfisch der Welt, ist am Ribbon Reef zahm und neugierig. | 26 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Epinephelus lanceolatus* | Der Riesenzackenbarsch ist das Wahrzeichen des Cod Hole und der größte Barsch der Riffe. | 371 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Carcharhinus amblyrhynchos* | Graue Riffhaie patrouillieren in Gruppen an den Steilwänden von Osprey Reef im Korallenmeer. | 140 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Caretta caretta* | Die Unechte Karettschildkröte nistet bei Mon Repos, dem wichtigsten Nistplatz im Südpazifik. | 191 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Dugong dugon* | Der Dugong weidet in den Seegraswiesen innerhalb des Riffs; an Australiens Küsten lebt der größte Teil des Weltbestands. | – | Verbreitung | Level 1 |
| *Balaenoptera acutorostrata* | Der Zwerg-Zwergwal kommt im Winter an die Ribbon Reefs und schwimmt dort mit Schnorchlern. | – | Verbreitung | Level 1 |

## Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 153/156 (98 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 82/156 (53 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/156 (0 %)
- Familien ohne Volksnamen `de`: 8/40 (20 %): *Aetobatidae*, *Balaenopteridae*, *Cheloniidae*, *Dugongidae*, *Epinephelidae*, *Liopropomatidae*, *Mobulidae*, *Octopodidae*
- Familien ohne Volksnamen `en`: 0/40 (0 %)

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Dugong dugon*: Verbreitung
- *Balaenoptera acutorostrata*: Verbreitung
- *Diagramma labiosum*: Reihenfolge-Quelle

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gemeinsamer wissenschaftlicher Name *teuthis lineatus*: *Acanthurus lineatus*, *Siganus lineatus*

## Deck

Spalten: Rang unter den Kandidaten, Zählung der Reihenfolge-Quelle (iNat), OBIS-Nachweise ohne den iNaturalist-Datensatz, Einträge der FishBase/SeaLifeBase-Verbreitung in den Rezept-Regionen (~~durchgestrichen~~: Eintrag sagt „nicht vorhanden“), Wasser laut FishBase/SeaLifeBase.

### Level 1 (46)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 1 | *Chelonia mydas* (1293 Beobachter) | 3836 | 32751 | native ×3 | Meer |
| 2 | *Pomacentrus moluccensis* (429 Beobachter) | 1701 | 3272 | native ×3 | Meer |
| 3 | *Abudefduf sexfasciatus* (546 Beobachter) | 1687 | 116 | native ×3 | Meer |
| 4 | *Plectropomus leopardus* (394 Beobachter) | 1637 | 44479 | native ×2 | Meer |
| 5 | *Pomacanthus sexstriatus* (569 Beobachter) | 1610 | 241 | native ×3 | Meer |
| 6 | *Scolopsis bilineata* (409 Beobachter) | 1324 | 706 | native ×3 | Meer |
| 7 | *Triaenodon obesus* (470 Beobachter) | 1308 | 4215 | native ×3 | Meer |
| 8 | *Hemigymnus melapterus* (359 Beobachter) | 1286 | 3182 | native ×3 | Meer |
| 9 | *Chaetodon lunulatus* (404 Beobachter) | 1273 | 478 | native ×3 | Meer |
| 10 | *Amphiprion melanopus* (425 Beobachter) | 1251 | 421 | native ×3 | Meer |
| 11 | *Thalassoma hardwicke* (433 Beobachter) | 1250 | 314 | native ×3 | Meer |
| 12 | *Chlorurus microrhinos* (470 Beobachter) | 1200 | 2962 | native ×3 | Meer |
| 13 | *Scarus frenatus* (395 Beobachter) | 1149 | 2868 | native ×2 | Meer |
| 14 | *Amphiprion akindynos* (324 Beobachter) | 1123 | 855 | native ×2 | Meer |
| 15 | *Zebrasoma velifer* (359 Beobachter) | 1116 | 1468 | native ×3 | Meer |
| 16 | *Siganus doliatus* (370 Beobachter) | 1107 | 6415 | native ×2 | Meer |
| 17 | *Thalassoma lunare* (312 Beobachter) | 1095 | 605 | native ×3 | Meer |
| 18 | *Chlorurus spilurus* (344 Beobachter) | 1053 | 87 | native ×2 | Meer |
| 19 | *Amblyglyphidodon curacao* (259 Beobachter) | 1047 | 3132 | native ×3 | Meer |
| 20 | *Labroides dimidiatus* (325 Beobachter) | 1043 | 920 | native ×3 | Meer |
| 21 | *Zanclus cornutus* (412 Beobachter) | 1022 | 2029 | native ×3 | Meer |
| 22 | *Scarus rivulatus* (334 Beobachter) | 994 | 11123 | native ×2 | Meer |
| 23 | *Chaetodon aureofasciatus* (282 Beobachter) | 990 | 1810 | native ×1 | Brack/Meer |
| 24 | *Abudefduf whitleyi* (263 Beobachter) | 979 | 79 | native ×2 | Meer |
| 25 | *Acanthochromis polyacanthus* (255 Beobachter) | 912 | 3784 | native ×3 | Meer |
| 26 | *Cheilinus undulatus* (Highlight; 404 Beobachter) | 900 | 517 | native ×2 | Meer |
| 27 | *Chaetodon vagabundus* (271 Beobachter) | 896 | 1768 | native ×3 | Meer |
| 28 | *Gomphosus varius* (308 Beobachter) | 864 | 2628 | native ×3 | Meer |
| 29 | *Lutjanus carponotatus* (324 Beobachter) | 835 | 2339 | native ×1 | Meer |
| 30 | *Chaetodon auriga* (316 Beobachter) | 824 | 1286 | native ×3 | Meer |
| 31 | *Naso unicornis* (278 Beobachter) | 797 | 2785 | native ×3 | Meer |
| 32 | *Acanthurus lineatus* (348 Beobachter) | 781 | 1604 | native ×2 | Meer |
| 33 | *Chaetodon melannotus* (287 Beobachter) | 771 | 1872 | native ×2 | Meer |
| 34 | *Abudefduf bengalensis* (274 Beobachter) | 770 | 98 | native ×1 | Meer |
| 35 | *Dascyllus aruanus* (299 Beobachter) | 766 | 476 | native ×3 | Meer |
| 36 | *Chaetodon plebeius* (267 Beobachter) | 751 | 1982 | native ×3 | Meer |
| 37 | *Balistoides viridescens* (337 Beobachter) | 745 | 77 | native ×2 | Meer |
| 38 | *Pastinachus ater* (373 Beobachter) | 744 | 31 | native ×1 | Brack/Meer |
| 39 | *Canthigaster valentini* (183 Beobachter) | 736 | 493 | native ×3 | Meer |
| 40 | *Plectorhinchus chaetodonoides* (313 Beobachter) | 728 | 62 | native ×3 | Brack/Meer |
| 133 | *Mobula alfredi* (Highlight; 147 Beobachter) | 361 | 5439 | native ×1 | Süß/Meer |
| 371 | *Epinephelus lanceolatus* (Highlight; 70 Beobachter) | 96 | 23 | native ×3 | Brack/Meer |
| 140 | *Carcharhinus amblyrhynchos* (Highlight; 99 Beobachter) | 328 | 120188 | native ×3 | Meer |
| 191 | *Caretta caretta* (Highlight; 145 Beobachter) | 247 | 425 | native ×2 | Meer |
| – | *Dugong dugon* (Highlight) | – | – | native ×3 | Meer |
| – | *Balaenoptera acutorostrata* (Highlight) | – | – | native ×3 | Brack/Meer |

### Level 2 (60)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 41 | *Arothron hispidus* (149 Beobachter) | 702 | 199 | native ×3 | Brack/Meer |
| 42 | *Ostracion cubicum* (237 Beobachter) | 693 | 97 | native ×3 | Meer |
| 43 | *Caesio cuning* (340 Beobachter) | 679 | 670 | native ×3 | Meer |
| 44 | *Chaetodon rainfordi* (278 Beobachter) | 674 | 2903 | native ×1 | Meer |
| 45 | *Siganus corallinus* (305 Beobachter) | 671 | 2347 | native ×2 | Meer |
| 46 | *Ctenochaetus striatus* (219 Beobachter) | 669 | 942 | native ×3 | Meer |
| 47 | *Chromis viridis* (243 Beobachter) | 666 | 311 | native ×3 | Meer |
| 48 | *Chaetodon baronessa* (268 Beobachter) | 656 | 1921 | native ×3 | Meer |
| 49 | *Octopus cyanea* (193 Beobachter) | 645 | 86 | native ×3 | Meer |
| 50 | *Cheilinus chlorourus* (185 Beobachter) | 640 | 499 | native ×2 | Meer |
| 51 | *Chaetodon trifascialis* (217 Beobachter) | 636 | 1641 | native ×3 | Meer |
| 52 | *Rhinecanthus aculeatus* (278 Beobachter) | 634 | 264 | native ×2 | Meer |
| 53 | *Siganus vulpinus* (274 Beobachter) | 632 | 1635 | native ×2 | Meer |
| 54 | *Chaetodon citrinellus* (209 Beobachter) | 625 | 2033 | native ×3 | Meer |
| 55 | *Epinephelus merra* (202 Beobachter) | 620 | 787 | native ×3 | Meer |
| 56 | *Lutjanus bohar* (316 Beobachter) | 617 | 1227 | native ×3 | Süß/Brack/Meer |
| 57 | *Carcharhinus melanopterus* (361 Beobachter) | 614 | 166924 | native ×3 | Brack/Meer |
| 58 | *Gymnothorax javanicus* (210 Beobachter) | 612 | 61 | native ×2 | Meer |
| 59 | *Epibulus insidiator* (271 Beobachter) | 604 | 2770 | native ×3 | Meer |
| 60 | *Neotrygon trigonoides* (218 Beobachter) | 602 | 6 | native ×2 | Meer |
| 61 | *Neoglyphidodon nigroris* (108 Beobachter) | 601 | 1645 | native ×3 | Meer |
| 62 | *Plectorhinchus lineatus* (220 Beobachter) | 601 | 53 | native ×3 | Meer |
| 63 | *Chaetodon lineolatus* (250 Beobachter) | 600 | 1118 | native ×2 | Meer |
| 64 | *Arothron nigropunctatus* (293 Beobachter) | 599 | 134 | native ×3 | Meer |
| 65 | *Platax teira* (245 Beobachter) | 596 | 110 | native ×2 | Meer |
| 66 | *Pterois volitans* (230 Beobachter) | 592 | 99 | native ×3 | Meer |
| 67 | *Taeniura lymma* (339 Beobachter) | 588 | 112 | native ×3 | Meer |
| 68 | *Eretmochelys imbricata* (269 Beobachter) | 587 | 913 | native ×3 | Brack/Meer |
| 69 | *Fistularia commersonii* (246 Beobachter) | 572 | 160 | native ×3 | Meer |
| 70 | *Aetobatus ocellatus* (242 Beobachter) | 571 | 10 | native ×3 | Brack/Meer |
| 71 | *Neoglyphidodon melas* (191 Beobachter) | 568 | 1441 | native ×3 | Meer |
| 72 | *Amblygobius phalaena* (130 Beobachter) | 567 | 440 | native ×3 | Meer |
| 73 | *Hemiscyllium ocellatum* (323 Beobachter) | 566 | 133 | native ×1 | Meer |
| 74 | *Aulostomus chinensis* (257 Beobachter) | 562 | 79 | native ×3 | Meer |
| 75 | *Scarus ghobban* (207 Beobachter) | 558 | 1202 | native ×2 | Brack/Meer |
| 76 | *Stegastes lacrymatus* (134 Beobachter) | 556 | 2477 | native ×3 | Meer |
| 77 | *Cetoscarus ocellatus* (255 Beobachter) | 554 | 1181 | native ×3 | Meer |
| 78 | *Epinephelus quoyanus* (286 Beobachter) | 547 | 220 | native ×1, questionable ×1 | Meer |
| 79 | *Heniochus acuminatus* (130 Beobachter) | 544 | 264 | native ×3 | Brack/Meer |
| 80 | *Thalassoma nigrofasciatum* (195 Beobachter) | 543 | 18 | native ×2 | Meer |
| 81 | *Dascyllus reticulatus* (206 Beobachter) | 525 | 1196 | native ×3 | Meer |
| 82 | *Salarias alboguttatus* (63 Beobachter) | 516 | 25 | native ×2 | Meer |
| 83 | *Chromileptes altivelis* (206 Beobachter) | 504 | 251 | native ×2, questionable ×1 | Meer |
| 84 | *Parupeneus barberinus* (196 Beobachter) | 497 | 380 | native ×3 | Meer |
| 85 | *Pomacentrus amboinensis* (89 Beobachter) | 494 | 2191 | native ×3 | Meer |
| 86 | *Chaetodon ephippium* (200 Beobachter) | 487 | 852 | native ×3 | Meer |
| 87 | *Salarias fasciatus* (97 Beobachter) | 485 | 250 | native ×2 | Brack/Meer |
| 88 | *Chromis atripectoralis* (224 Beobachter) | 482 | 1839 | native ×2 | Meer |
| 89 | *Stegastes nigricans* (109 Beobachter) | 475 | 386 | native ×3 | Meer |
| 90 | *Zebrasoma scopas* (200 Beobachter) | 475 | 2809 | native ×2 | Meer |
| 91 | *Lutjanus fulviflamma* (185 Beobachter) | 473 | 1197 | native ×3 | Brack/Meer |
| 92 | *Paracirrhites forsteri* (185 Beobachter) | 467 | 168 | native ×3 | Meer |
| 93 | *Siganus lineatus* (214 Beobachter) | 465 | 393 | native ×3 | Meer |
| 94 | *Cephalopholis cyanostigma* (194 Beobachter) | 462 | 957 | native ×1 | Meer |
| 95 | *Scarus oviceps* (226 Beobachter) | 458 | 1016 | native ×2 | Meer |
| 96 | *Diodon hystrix* (84 Beobachter) | 457 | 76 | native ×2 | Meer |
| 97 | *Amphiprion perideraion* (241 Beobachter) | 456 | 143 | native ×3 | Brack/Meer |
| 98 | *Chelmon rostratus* (195 Beobachter) | 455 | 1324 | native ×1 | Brack/Meer |
| 99 | *Chaetodon flavirostris* (153 Beobachter) | 453 | 951 | native ×2 | Brack/Meer |
| 100 | *Chaetodon unimaculatus* (235 Beobachter) | 450 | 772 | native ×3 | Meer |

### Level 3 (50)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 101 | *Chaetodon ulietensis* | 448 | 556 | native ×3 | Meer |
| 102 | *Dischistodus melanotus* | 436 | 593 | native ×3 | Meer |
| 103 | *Scarus altipinnis* | 433 | 1891 | native ×3 | Meer |
| 104 | *Halichoeres trimaculatus* | 432 | 320 | native ×2 | Meer |
| 105 | *Concholabrus fasciatus* | 430 | 2263 | native ×3 | Meer |
| 106 | *Centropyge bicolor* | 429 | 271 | native ×3 | Meer |
| 107 | *Acanthurus xanthopterus* | 426 | 396 | native ×3 | Meer |
| 108 | *Abudefduf vaigiensis* | 425 | 58 | native ×3 | Meer |
| 109 | *Caranx ignobilis* | 425 | 4721 | native ×3 | Brack/Meer |
| 110 | *Halichoeres hortulanus* | 422 | 2107 | native ×3 | Meer |
| 111 | *Choerodon graphicus* | 418 | 66 | native ×2 | Meer |
| 112 | *Balistapus undulatus* | 416 | 406 | native ×3 | Meer |
| 113 | *Heniochus chrysostomus* | 413 | 181 | native ×3 | Meer |
| 114 | *Plectropomus laevis* | 409 | 3653 | native ×3 | Meer |
| 115 | *Plectropomus maculatus* | 408 | 7334 | native ×1 | Meer |
| 116 | *Parapercis queenslandica* | 407 | 112 | native ×2 | Meer |
| 117 | *Sufflamen chrysopterum* | 406 | 356 | native ×3 | Meer |
| 118 | *Dendrochirus zebra* | 395 | 106 | native ×3 | Meer |
| 119 | *Scarus schlegeli* | 393 | 2497 | native ×3 | Meer |
| 120 | *Chrysiptera taupou* | 392 | 62 | native ×3 | Meer |
| 121 | *Cymbacephalus beauforti* | 391 | – | native ×1 | Meer |
| 122 | *Naso lituratus* | 390 | 1291 | native ×2 | Meer |
| 123 | *Priacanthus hamrur* | 390 | 71 | native ×3 | Meer |
| 124 | *Parupeneus multifasciatus* | 388 | 642 | native ×3 | Meer |
| 125 | *Caesio caerulaurea* | 386 | 231 | native ×3 | Meer |
| 126 | *Chaetodon speculum* | 386 | 498 | native ×3 | Meer |
| 127 | *Monotaxis grandoculis* | 386 | 1498 | native ×3 | Meer |
| 128 | *Plectorhinchus gibbosus* | 377 | 115 | native ×3 | Süß/Brack/Meer |
| 129 | *Monotaxis heterodon* | 376 | 30 | native ×1 | Meer |
| 130 | *Acanthurus triostegus* | 366 | 751 | native ×3 | Meer |
| 131 | *Chrysiptera rollandi* | 364 | 2141 | native ×3 | Meer |
| 132 | *Lethrinus nebulosus* | 362 | 9945 | native ×3 | Brack/Meer |
| 134 | *Chaetodon bennetti* | 357 | 83 | native ×2 | Meer |
| 135 | *Chaetodon rafflesii* | 355 | 399 | native ×3 | Brack/Meer |
| 136 | *Oxymonacanthus longirostris* | 349 | 158 | native ×2 | Meer |
| 137 | *Parapercis australis* | 346 | 157 | native ×2 | Meer |
| 138 | *Caranx melampygus* | 331 | 130 | native ×3 | Brack/Meer |
| 139 | *Arothron manilensis* | 330 | 237 | native ×3 | Brack/Meer |
| 141 | *Meiacanthus atrodorsalis* | 326 | 195 | native ×3 | Meer |
| 142 | *Choerodon fasciatus* | 324 | 2421 | native ×3 | Meer |
| 143 | *Naso brevirostris* | 324 | 198 | native ×1 | Meer |
| 144 | *Thalassoma lutescens* | 323 | 280 | native ×2 | Meer |
| 145 | *Lethrinus harak* | 322 | 200 | native ×3 | Brack/Meer |
| 146 | *Pomacanthus semicirculatus* | 320 | 141 | native ×3 | Meer |
| 147 | *Coris batuensis* | 318 | 313 | native ×2 | Meer |
| 148 | *Cirripectes chelomatus* | 313 | 100 | native ×3 | Meer |
| 149 | *Anampses neoguinaicus* | 312 | 185 | native ×3 | Meer |
| 150 | *Diploprion bifasciatus* | 312 | 268 | native ×3 | Meer |
| 151 | *Scarus niger* | 301 | 3652 | native ×3 | Meer |
| 152 | *Diagramma labiosum* | 300 | – | – | Brack/Meer |

## Grenzfälle

Je 10 Arten vor und nach jeder Level-Grenze, in der Reihenfolge, in der die Levels sie nehmen (Highlights ab Level 2 übersprungen).

### Level 1/2

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 31 | *Naso unicornis* (278 Beobachter) | 797 | 2785 | native ×3 | Meer | 1 |
| 32 | *Acanthurus lineatus* (348 Beobachter) | 781 | 1604 | native ×2 | Meer | 1 |
| 33 | *Chaetodon melannotus* (287 Beobachter) | 771 | 1872 | native ×2 | Meer | 1 |
| 34 | *Abudefduf bengalensis* (274 Beobachter) | 770 | 98 | native ×1 | Meer | 1 |
| 35 | *Dascyllus aruanus* (299 Beobachter) | 766 | 476 | native ×3 | Meer | 1 |
| 36 | *Chaetodon plebeius* (267 Beobachter) | 751 | 1982 | native ×3 | Meer | 1 |
| 37 | *Balistoides viridescens* (337 Beobachter) | 745 | 77 | native ×2 | Meer | 1 |
| 38 | *Pastinachus ater* (373 Beobachter) | 744 | 31 | native ×1 | Brack/Meer | 1 |
| 39 | *Canthigaster valentini* (183 Beobachter) | 736 | 493 | native ×3 | Meer | 1 |
| 40 | *Plectorhinchus chaetodonoides* (313 Beobachter) | 728 | 62 | native ×3 | Brack/Meer | 1 |
| | **Grenze** | | | | | |
| 41 | *Arothron hispidus* (149 Beobachter) | 702 | 199 | native ×3 | Brack/Meer | 2 |
| 42 | *Ostracion cubicum* (237 Beobachter) | 693 | 97 | native ×3 | Meer | 2 |
| 43 | *Caesio cuning* (340 Beobachter) | 679 | 670 | native ×3 | Meer | 2 |
| 44 | *Chaetodon rainfordi* (278 Beobachter) | 674 | 2903 | native ×1 | Meer | 2 |
| 45 | *Siganus corallinus* (305 Beobachter) | 671 | 2347 | native ×2 | Meer | 2 |
| 46 | *Ctenochaetus striatus* (219 Beobachter) | 669 | 942 | native ×3 | Meer | 2 |
| 47 | *Chromis viridis* (243 Beobachter) | 666 | 311 | native ×3 | Meer | 2 |
| 48 | *Chaetodon baronessa* (268 Beobachter) | 656 | 1921 | native ×3 | Meer | 2 |
| 49 | *Octopus cyanea* (193 Beobachter) | 645 | 86 | native ×3 | Meer | 2 |
| 50 | *Cheilinus chlorourus* (185 Beobachter) | 640 | 499 | native ×2 | Meer | 2 |

### Level 2/3

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 91 | *Lutjanus fulviflamma* (185 Beobachter) | 473 | 1197 | native ×3 | Brack/Meer | 2 |
| 92 | *Paracirrhites forsteri* (185 Beobachter) | 467 | 168 | native ×3 | Meer | 2 |
| 93 | *Siganus lineatus* (214 Beobachter) | 465 | 393 | native ×3 | Meer | 2 |
| 94 | *Cephalopholis cyanostigma* (194 Beobachter) | 462 | 957 | native ×1 | Meer | 2 |
| 95 | *Scarus oviceps* (226 Beobachter) | 458 | 1016 | native ×2 | Meer | 2 |
| 96 | *Diodon hystrix* (84 Beobachter) | 457 | 76 | native ×2 | Meer | 2 |
| 97 | *Amphiprion perideraion* (241 Beobachter) | 456 | 143 | native ×3 | Brack/Meer | 2 |
| 98 | *Chelmon rostratus* (195 Beobachter) | 455 | 1324 | native ×1 | Brack/Meer | 2 |
| 99 | *Chaetodon flavirostris* (153 Beobachter) | 453 | 951 | native ×2 | Brack/Meer | 2 |
| 100 | *Chaetodon unimaculatus* (235 Beobachter) | 450 | 772 | native ×3 | Meer | 2 |
| | **Grenze** | | | | | |
| 101 | *Chaetodon ulietensis* | 448 | 556 | native ×3 | Meer | 3 |
| 102 | *Dischistodus melanotus* | 436 | 593 | native ×3 | Meer | 3 |
| 103 | *Scarus altipinnis* | 433 | 1891 | native ×3 | Meer | 3 |
| 104 | *Halichoeres trimaculatus* | 432 | 320 | native ×2 | Meer | 3 |
| 105 | *Concholabrus fasciatus* | 430 | 2263 | native ×3 | Meer | 3 |
| 106 | *Centropyge bicolor* | 429 | 271 | native ×3 | Meer | 3 |
| 107 | *Acanthurus xanthopterus* | 426 | 396 | native ×3 | Meer | 3 |
| 108 | *Abudefduf vaigiensis* | 425 | 58 | native ×3 | Meer | 3 |
| 109 | *Caranx ignobilis* | 425 | 4721 | native ×3 | Brack/Meer | 3 |
| 110 | *Halichoeres hortulanus* | 422 | 2107 | native ×3 | Meer | 3 |

### Level 3/nicht im Deck

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 143 | *Naso brevirostris* | 324 | 198 | native ×1 | Meer | 3 |
| 144 | *Thalassoma lutescens* | 323 | 280 | native ×2 | Meer | 3 |
| 145 | *Lethrinus harak* | 322 | 200 | native ×3 | Brack/Meer | 3 |
| 146 | *Pomacanthus semicirculatus* | 320 | 141 | native ×3 | Meer | 3 |
| 147 | *Coris batuensis* | 318 | 313 | native ×2 | Meer | 3 |
| 148 | *Cirripectes chelomatus* | 313 | 100 | native ×3 | Meer | 3 |
| 149 | *Anampses neoguinaicus* | 312 | 185 | native ×3 | Meer | 3 |
| 150 | *Diploprion bifasciatus* | 312 | 268 | native ×3 | Meer | 3 |
| 151 | *Scarus niger* | 301 | 3652 | native ×3 | Meer | 3 |
| 152 | *Diagramma labiosum* | 300 | – | – | Brack/Meer | 3 |
| | **Grenze** | | | | | |
| 153 | *Amphiprion clarkii* | 297 | 92 | native ×3 | Meer | – |
| 154 | *Scolopsis margaritifera* | 297 | 150 | native ×2 | Meer | – |
| 155 | *Ascarosepion latimanus* | 294 | 48 | native ×2 | Meer | – |
| 156 | *Halichoeres melanurus* | 294 | 350 | native ×2 | Meer | – |
| 157 | *Sepioteuthis lessoniana* | 291 | 19 | native ×3 | Brack/Meer | – |
| 158 | *Dascyllus trimaculatus* | 289 | 330 | native ×3 | Meer | – |
| 159 | *Heniochus monoceros* | 289 | 39 | native ×3 | Meer | – |
| 160 | *Pomacentrus adelus* | 288 | 892 | native ×3 | Meer | – |
| 161 | *Acanthurus blochii* | 287 | 1387 | native ×2 | Meer | – |
| 162 | *Lutjanus argentimaculatus* | 287 | 4826 | native ×3 | Süß/Brack/Meer | – |

## Abgleich mit Führern

Das Rezept nennt keinen Führer.
## Änderungen gegenüber dem bestehenden Deck

- neu: 40: *Acanthastrea pachysepta*, *Acropora florida*, *Acropora gemmifera*, *Acropora humilis*, *Acropora millepora*, *Acropora muricata*, *Acropora spathulata*, *Astrea curta*, *Chicoreus ramosus*, *Diploastrea heliopora*, *Duncanopsammia peltata*, *Echinopora horrida*, *Echinopora lamellosa*, *Fimbriaphyllia ancora*, *Fungia fungites*, *Galaxea fascicularis*, *Heliofungia actiniformis*, *Herpolitha limax*, *Isopora palifera*, *Leptoria phrygia*, *Merulina scabricula*, *Montipora digitata*, *Mycedium elephantotus*, *Pachyseris rugosa*, *Pachyseris speciosa*, *Pavona cactus*, *Pavona decussata*, *Pavona varians*, *Pectinia lactuca*, *Physogyra lichtensteini*, *Plerogyra sinuosa*, *Pocillopora grandis*, *Pocillopora verrucosa*, *Polyphyllia talpina*, *Porites cylindrica*, *Psammocora haimiana*, *Trachyphyllia geoffroyi*, *Tubastraea coccinea*, *Tubastraea micranthus*, *Turbinaria reniformis*
- entfallen: 0

## Subdeck `corals` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 258 Taxa (Seiten: 1)
- OBIS: 756 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 165
  - zu wenige Nachweise: 165

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|

### Highlights

Das Rezept nennt keine.

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 40/40 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 33/40 (82 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 1/40 (2 %)
- Familien ohne Volksnamen `de`: 14/14 (100 %): *Acroporidae*, *Agariciidae*, *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Merulinidae*, *Oculinidae*, *Pectiniidae*, *Plerogyridae*, *Pocilloporidae*, *Poritidae*, *Psammocoridae*
- Familien ohne Volksnamen `en`: 14/14 (100 %): *Acroporidae*, *Agariciidae*, *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Merulinidae*, *Oculinidae*, *Pectiniidae*, *Plerogyridae*, *Pocilloporidae*, *Poritidae*, *Psammocoridae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „großpolypige Steinkoralle“: *Echinopora horrida*, *Mycedium elephantotus*
- gleicher Volksname `en` „Bubble coral“: *Plerogyra sinuosa*, *Physogyra lichtensteini*
- gleicher Volksname `en` „Cactus coral“: *Pavona decussata*, *Pavona cactus*
- gleicher Volksname `en` „Stony coral“: *Leptoria phrygia*, *Astrea curta*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Pocillopora damicornis* | 325 | 1402 | native ×3 | Meer | Hexacorallia |
| 2 | *Turbinaria reniformis* | 253 | 570 | native ×1 | Meer | Hexacorallia |
| 3 | *Galaxea fascicularis* | 249 | 1098 | native ×1 | Meer | Hexacorallia |
| 4 | *Pocillopora verrucosa* | 225 | 370 | native ×2 | Meer | Hexacorallia |
| 5 | *Diploastrea heliopora* | 215 | 419 | native ×1 | Meer | Hexacorallia |
| 6 | *Fimbriaphyllia ancora* | 213 | 133 | native ×2 | Meer | Hexacorallia |
| 7 | *Fungia fungites* | 209 | 793 | native ×2 | Meer | Hexacorallia |
| 8 | *Duncanopsammia peltata* | 194 | 405 | native ×1 | Meer | Hexacorallia |
| 9 | *Plerogyra sinuosa* | 172 | 207 | native ×2 | Meer | Hexacorallia |
| 10 | *Echinopora lamellosa* | 164 | 670 | native ×1 | Meer | Hexacorallia |
| 11 | *Acropora florida* | 162 | 546 | native ×2 | Meer | Hexacorallia |
| 12 | *Pocillopora grandis* | 161 | 178 | native ×3 | Meer | Hexacorallia |
| 13 | *Tubastraea micranthus* | 154 | 45 | native ×1 | Meer | Hexacorallia |
| 14 | *Acropora humilis* | 147 | 1233 | native ×3 | Meer | Hexacorallia |
| 15 | *Acropora millepora* | 143 | 1498 | native ×3 | Meer | Hexacorallia |
| 16 | *Pectinia lactuca* | 141 | 418 | native ×2 | Meer | Hexacorallia |
| 17 | *Echinopora horrida* | 126 | 278 | native ×1 | Meer | Hexacorallia |
| 18 | *Pavona decussata* | 124 | 341 | native ×2 | Meer | Hexacorallia |
| 19 | *Heliofungia actiniformis* | 115 | 271 | native ×2 | Meer | Hexacorallia |
| 20 | *Trachyphyllia geoffroyi* | 112 | 148 | native ×1 | Meer | Hexacorallia |
| 21 | *Porites cylindrica* | 111 | 653 | native ×1 | Meer | Hexacorallia |
| 22 | *Montipora digitata* | 106 | 224 | native ×3 | Meer | Hexacorallia |
| 23 | *Herpolitha limax* | 104 | 507 | native ×2 | Meer | Hexacorallia |
| 24 | *Leptoria phrygia* | 97 | 554 | native ×1 | Meer | Hexacorallia |
| 25 | *Acropora gemmifera* | 90 | 600 | native ×3 | Meer | Hexacorallia |
| 26 | *Physogyra lichtensteini* | 90 | 200 | native ×3 | Meer | Hexacorallia |
| 27 | *Polyphyllia talpina* | 88 | 182 | native ×2 | Meer | Hexacorallia |
| 28 | *Pachyseris speciosa* | 86 | 681 | native ×2 | Meer | Hexacorallia |
| 29 | *Pavona cactus* | 84 | 261 | native ×2 | Meer | Hexacorallia |
| 30 | *Merulina scabricula* | 82 | 155 | native ×1 | Meer | Hexacorallia |
| 31 | *Acanthastrea pachysepta* | 80 | 386 | native ×2 | Meer | Hexacorallia |
| 32 | *Acropora muricata* | 76 | 1076 | native ×3 | Meer | Hexacorallia |
| 33 | *Psammocora haimiana* | 73 | 50 | native ×3 | Meer | Hexacorallia |
| 34 | *Acropora spathulata* | 71 | 175 | native ×1 | Meer | Hexacorallia |
| 35 | *Isopora palifera* | 70 | 749 | native ×2 | Meer | Hexacorallia |
| 36 | *Astrea curta* | 67 | 482 | native ×3 | Meer | Hexacorallia |
| 37 | *Tubastraea coccinea* | 67 | 20 | native ×1 | Meer | Hexacorallia |
| 38 | *Mycedium elephantotus* | 65 | 562 | native ×1 | Meer | Hexacorallia |
| 39 | *Pachyseris rugosa* | 60 | 306 | native ×2 | Meer | Hexacorallia |
| 40 | *Pavona varians* | 59 | 369 | native ×2 | Meer | Hexacorallia |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 31 | *Acanthastrea pachysepta* | 80 | 386 | native ×2 | Meer | Hexacorallia | ja |
| 32 | *Acropora muricata* | 76 | 1076 | native ×3 | Meer | Hexacorallia | ja |
| 33 | *Psammocora haimiana* | 73 | 50 | native ×3 | Meer | Hexacorallia | ja |
| 34 | *Acropora spathulata* | 71 | 175 | native ×1 | Meer | Hexacorallia | ja |
| 35 | *Isopora palifera* | 70 | 749 | native ×2 | Meer | Hexacorallia | ja |
| 36 | *Astrea curta* | 67 | 482 | native ×3 | Meer | Hexacorallia | ja |
| 37 | *Tubastraea coccinea* | 67 | 20 | native ×1 | Meer | Hexacorallia | ja |
| 38 | *Mycedium elephantotus* | 65 | 562 | native ×1 | Meer | Hexacorallia | ja |
| 39 | *Pachyseris rugosa* | 60 | 306 | native ×2 | Meer | Hexacorallia | ja |
| 40 | *Pavona varians* | 59 | 369 | native ×2 | Meer | Hexacorallia | ja |
| | **Grenze** | | | | | | |
| 41 | *Psammocora columna* | 59 | 444 | native ×3 | Meer | ? | nein |
| 42 | *Porites rus* | 57 | 330 | native ×2 | Meer | ? | nein |
| 43 | *Hydnophora rigida* | 55 | 301 | native ×1 | Meer | ? | nein |
| 44 | *Millepora tenera* | 55 | 3 | – | Meer | ? | nein |
| 45 | *Lobophyllia vitiensis* | 53 | 140 | native ×2 | Meer | ? | nein |
| 46 | *Turbinaria bifrons* | 51 | 121 | native ×1 | Meer | ? | nein |
| 47 | *Coelastrea aspera* | 47 | 412 | native ×1 | Meer | ? | nein |
| 48 | *Acropora kenti* | 46 | 2 | native ×1 | Meer | ? | nein |
| 49 | *Heteropsammia cochlea* | 46 | 298 | native ×1 | Meer | ? | nein |
| 50 | *Stylophora pistillata* | 45 | 989 | native ×2 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>5 Namen</summary>

*Plesiastrea peroni* (46), *Fimbriaphyllia yaeyamensis* (6), *Acropora squamosa* (5), *Acropora tersa* (5), *Favites valenciennesi* (5)

</details>

## Subdeck `invertebrates` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 2884 Taxa (Seiten: 6)
- OBIS: 16138 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 1097
  - zu wenige Nachweise: 1020
  - schon in einem anderen Subdeck: 40
  - kein Meeresfisch: 28
  - nur tiefer als die Tauchgrenze: 6
  - von Hand ausgeschlossen: 3

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Grapsus albolineatus* | 448 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Acanthopleura gemmata* | 198 | Käferschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Telescopium telescopium* | 186 | Mangrovenschnecke, lebt auf dem Schlick der Mangroven. |

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Odontodactylus scyllarus* | Der Pfauenfangschreckenkrebs schlägt mit seinen Keulen so schnell zu, dass Wasser verdampft; Taucher suchen ihn gezielt. | 229 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |
| *Charonia tritonis* | Das Tritonshorn frisst Dornenkronen-Seesterne und ist selten geworden, weil seine Schale begehrt ist. | 132 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |
| *Hexabranchus sanguineus* | Die Spanische Tänzerin ist die größte Nacktschnecke des Riffs und schwimmt bei Nacht mit wehendem Mantel. | 409 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 40/40 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 22/40 (55 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 3/40 (8 %)
- Familien ohne Volksnamen `de`: 23/23 (100 %): *Acanthasteridae*, *Actiniidae*, *Aplysiidae*, *Cardiidae*, *Chromodorididae*, *Comatulidae*, *Cypraeidae*, *Diadematidae*, *Echinasteridae*, *Echinometridae*, *Facelinidae*, *Goniasteridae*, *Hexabranchidae*, *Holothuriidae*, *Muricidae*, *Odontodactylidae*, *Ophidiasteridae*, *Oreasteridae*, *Plakobranchidae*, *Ranellidae*, *Stenopodidae*, *Stichopodidae*, *Strombidae*
- Familien ohne Volksnamen `en`: 13/23 (57 %): *Actiniidae*, *Chromodorididae*, *Comatulidae*, *Diadematidae*, *Echinasteridae*, *Echinometridae*, *Facelinidae*, *Goniasteridae*, *Hexabranchidae*, *Ophidiasteridae*, *Oreasteridae*, *Plakobranchidae*, *Stichopodidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

Keine.

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Tridacna maxima* | 1333 | 1358 | native ×3 | Brack/Meer | Bivalvia |
| 2 | *Linckia laevigata* | 1015 | 768 | native ×2 | Meer | Asteroidea |
| 3 | *Tridacna gigas* | 974 | 57 | native ×1, reintroduced ×1, ~~extirpated ×1~~ | Meer | Bivalvia |
| 4 | *Tridacna crocea* | 754 | 561 | native ×3 | Meer | Bivalvia |
| 5 | *Stichopus chloronotus* | 732 | 460 | native ×2 | Meer | Holothuroidea |
| 6 | *Echinaster luzonicus* | 728 | 211 | native ×1 | Meer | Asteroidea |
| 7 | *Stichopus herrmanni* | 707 | 85 | native ×2 | Meer | Holothuroidea |
| 8 | *Bohadschia argus* | 666 | 272 | native ×3 | Meer | Holothuroidea |
| 9 | *Holothuria atra* | 651 | 767 | native ×3 | Meer | Holothuroidea |
| 10 | *Hypselodoris tryoni* | 625 | 40 | native ×1 | Meer | Gastropoda |
| 11 | *Nardoa novaecaledoniae* | 624 | 137 | native ×1 | Meer | Asteroidea |
| 12 | *Tridacna squamosa* | 621 | 90 | native ×3 | Meer | Bivalvia |
| 13 | *Thelenota ananas* | 593 | 74 | native ×2 | Meer | Holothuroidea |
| 14 | *Echinometra mathaei* | 454 | 841 | native ×1 | Meer | Echinoidea |
| 15 | *Holothuria leucospilota* | 442 | 50 | native ×2 | Meer | Holothuroidea |
| 16 | *Tridacna derasa* | 420 | 67 | native ×3 | Meer | Bivalvia |
| 17 | *Hypselodoris infucata* | 396 | 3 | native ×1 | Meer | Gastropoda |
| 18 | *Acanthaster solaris* | 373 | 1356 | native ×1 | Meer | Asteroidea |
| 19 | *Goniobranchus fabulus* | 370 | 1 | native ×2 | Meer | Gastropoda |
| 20 | *Protoreaster nodosus* | 360 | 63 | native ×1 | Meer | Asteroidea |
| 21 | *Pteraeolidia semperi* | 353 | 89 | native ×1 | Meer | Gastropoda |
| 22 | *Culcita novaeguineae* | 349 | 163 | – | Meer | Asteroidea |
| 23 | *Entacmaea quadricolor* | 346 | 63 | native ×1 | Meer | Hexacorallia |
| 24 | *Cypraea tigris* | 342 | 202 | native ×3 | Meer | Gastropoda |
| 25 | *Holothuria edulis* | 322 | 277 | native ×3 | Meer | Holothuroidea |
| 26 | *Monetaria annulus* | 322 | 426 | native ×2 | Meer | Gastropoda |
| 27 | *Goniobranchus fidelis* | 304 | 48 | native ×1 | Meer | Gastropoda |
| 28 | *Hippopus hippopus* | 299 | 200 | native ×3 | Meer | Bivalvia |
| 29 | *Aplysia argus* | 285 | 1 | native ×2 | Meer | Gastropoda |
| 30 | *Lambis lambis* | 275 | 359 | native ×3 | Meer | Gastropoda |
| 31 | *Plakobranchus ocellatus* | 269 | 56 | native ×1 | Meer | Gastropoda |
| 32 | *Erronea errones* | 261 | 424 | native ×1 | Meer | Gastropoda |
| 33 | *Fromia indica* | 261 | 253 | native ×1 | Meer | Asteroidea |
| 34 | *Diadema setosum* | 259 | 40 | native ×1 | Meer | Echinoidea |
| 35 | *Stenopus hispidus* | 256 | 57 | native ×1 | Meer | Malacostraca |
| 36 | *Anneissia bennetti* | 248 | 25 | native ×1 | Meer | Crinoidea |
| 37 | *Chicoreus ramosus* | 245 | 36 | native ×2 | Meer | Gastropoda |
| 132 | *Charonia tritonis* (Highlight; 51 Beobachter) | 90 | 41 | native ×2 | Meer | Gastropoda |
| 229 | *Odontodactylus scyllarus* (Highlight; 31 Beobachter) | 51 | 18 | native ×2 | Meer | Malacostraca |
| 409 | *Hexabranchus sanguineus* (Highlight; 20 Beobachter) | 27 | 31 | native ×2 | Meer | Gastropoda |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 28 | *Hippopus hippopus* | 299 | 200 | native ×3 | Meer | Bivalvia | ja |
| 29 | *Aplysia argus* | 285 | 1 | native ×2 | Meer | Gastropoda | ja |
| 30 | *Lambis lambis* | 275 | 359 | native ×3 | Meer | Gastropoda | ja |
| 31 | *Plakobranchus ocellatus* | 269 | 56 | native ×1 | Meer | Gastropoda | ja |
| 32 | *Erronea errones* | 261 | 424 | native ×1 | Meer | Gastropoda | ja |
| 33 | *Fromia indica* | 261 | 253 | native ×1 | Meer | Asteroidea | ja |
| 34 | *Diadema setosum* | 259 | 40 | native ×1 | Meer | Echinoidea | ja |
| 35 | *Stenopus hispidus* | 256 | 57 | native ×1 | Meer | Malacostraca | ja |
| 36 | *Anneissia bennetti* | 248 | 25 | native ×1 | Meer | Crinoidea | ja |
| 37 | *Chicoreus ramosus* | 245 | 36 | native ×2 | Meer | Gastropoda | ja |
| | **Grenze** | | | | | | |
| 38 | *Dendrodoris nigra* | 242 | 46 | native ×1 | Meer | ? | nein |
| 39 | *Didemnum molle* | 242 | 99 | native ×1 | Meer | ? | nein |
| 40 | *Chromodoris lochi* | 240 | 81 | native ×1 | Meer | ? | nein |
| 41 | *Dardanus megistos* | 238 | 35 | native ×2 | Meer | ? | nein |
| 42 | *Holothuria fuscopunctata* | 237 | – | native ×2 | Meer | ? | nein |
| 43 | *Halgerda willeyi* | 236 | 9 | native ×2 | Meer | ? | nein |
| 44 | *Panulirus versicolor* | 235 | 27 | native ×2 | Meer | ? | nein |
| 45 | *Linckia multifora* | 230 | 291 | native ×2 | Meer | ? | nein |
| 46 | *Pearsonothuria graeffei* | 227 | 187 | native ×2 | Meer | ? | nein |
| 47 | *Chromodoris elisabethina* | 216 | 65 | native ×1 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>707 Namen</summary>

*Ancylocaris brevicarpalis* (373), *Samla bicolor* (298), *Radianthus magnifica* (193), *Goniobranchus leopardus* (190), *Gelasimus vomeris* (189), *Lissachatina fulica* (176), *Pelagella joubini* (171), *Rhyssoplax discolor* (137), *Bermudella brunneomaculata* (136), *Plocamopherus pecoso* (119), *Vayssierea felis* (108), *Pseudobiceros gloriosus* (103), *Tubuca dussumieri* (98), *Tambja victoriae* (93), *Austruca perplexa* (92), *Coryphellina exoptata* (91), *Fromia heffernani* (88), *Coenobita spinosus* (83), *Costasiella usagi* (80), *Radianthus crispa* (80), *Arakawania marginalba* (79), *Palmadusta clandestina* (76), *Paraleptuca crassipes* (71), *Facelina bourailli* (69), *Tenellia acinosa* (63), *Hermania orca* (60), *Herviella albida* (59), *Hexabranchus lacer* (59), *Tubuca coarctata* (57), *Radianthus doreensis* (53), *Verconia romeri* (52), *Rhachistia histrio* (50), *Thranita crenata* (49), *Tomoberthella martensi* (48), *Massinium albicans* (45), *Plesiastrea peroni* (45), *Venitus latreillii* (44), *Steorra bala* (43), *Zenopontonia soror* (43), *Pleurolidia juliae* (41), *Abronica turon* (40), *Phyllaplysia viridis* (40), *Littoraria filosa* (39), *Miamira flavicostata* (39), *Palmadusta humphreyii* (38), *Tenellia puti* (38), *Doxander campbellii* (36), *Herviella claror* (36), *Hypselodoris jacksoni* (35), *Nerita erythrostoma* (35), *Ardeadoris cruenta* (34), *Nassarius graphiterus* (34), *Pyrazus ebeninus* (34), *Conuber conicum* (33), *Produnga rubropunctata* (33), *Amplexidiscus fenestrafer* (32), *Pseudoceros meenae* (32), *Edwardsianthus pudicus* (31), *Halgerda aurantiomaculata* (31), *Janolus savinkini* (31), *Thranita danae* (31), *Ocypode urvillii* (30), *Breviturma dentata* (29), *Leptopoma perlucidum* (29), *Trapania mechineaui* (29), *Cronia aurantiaca* (27), *Macrophthalmus pacificus* (27), *Pseudoceros goslineri* (27), *Pseudoceros paralaticlavus* (27), *Arestorides argus* (26), *Cymbiola pulchra* (26), *Euryladra mattea* (26), *Sculpsitechinus tenuissimus* (26), *Pseudobiceros fulgor* (23), *Strepsichordaia lendenfeldi* (23), *Pleurehdera postrema* (22), *Tyrannodoris luteolineata* (22), *Amoria maculata* (21), *Dolomena vanikorensis* (21), *Maculastrombus mutabilis* (21), *Nerita balteata* (21), *Reishia bitubercularis* (21), *Baeolidia moebii* (20), *Bradybaena similaris* (20), *Conuber sordidum* (20), *Cymbastela coralliophila* (20), *Oliva westralis* (20), *Pseudoceros susanae* (20), *Aegires incusus* (19), *Ancylomenes sarasvati* (19), *Bistolida hirundo* (19), *Callioplana marginata* (19), *Clarkcomanthus mirabilis* (19), *Phyllodesmium lizardense* (19), *Trapania rollandi* (19), *Cyerce basi* (18), *Dendrodoris krusensternii* (18), *Lamarcka avellana* (18), *Pseudoceros scintillatus* (18), *Sclerophytum flexibilis* (18), *Siphonaria viridis* (18), *Sistrum ricinus* (18), *Thranita prymna* (18), *Pseudobiceros splendidus* (17), *Pseudoceros imitatus* (17), *Dardanus sanguinolentus* (16), *Gaillardiellus rueppellii* (16), *Gelasimus tetragonon* (16), *Pellasimnia annabelae* (16), *Pseudoceros dimidiatus* (16), *Tuerkayana hirtipes* (16), *Eclogavena quadrimaculata* (15), *Fastosarion helenkingae* (15), *Leucetta avocada* (15), *Oxynoe jordani* (15), *Pachyrhynchia cuppressina* (15), *Steorra mulgravensis* (15), *Amoria zebra* (14), *Bembicium auratum* (14), *Hypselodoris roo* (14), *Limenandra confusa* (14), *Placostylus fibratus* (14), *Placostylus porphyrostomus* (14), *Verconia catalai* (14), *Amphimedon queenslandica* (13), *Berthella caledonica* (13), *Caementabunda simplex* (13), *Cycloporus venetus* (13), *Glossodoris buko* (13), *Luidia sibogae* (13), *Ransoniella punctata* (13), *Ailsastra heteractis* (12), *Hypselodoris lacteola* (12), *Nymphozoon orsaki* (12), *Siphopteron nigromarginatum* (12), *Thranita coeruleipes* (12), *Hadra semicastanea* (11), *Nembrotha purpureolineata* (11), *Pellasimnia angasi* (11), *Pruvotfolia rhodopos* (11), *Ricordea yuma* (11), *Thuridilla multimarginata* (11), *Trapania rocherensis* (11), *Astralium stellare* (10), *Cliona caesia* (10), *Cyerce blackburnae* (10), *Doris immonda* (10), *Gymnodoris feyae* (10), *Idaliadoris maugeansis* (10), *Laevicaulis alte* (10), *Lamarcka ventricosa* (10), *Melicerona listeri* (10), *Palaemonella colemani* (10), *Pione hixoni* (10), *Polyfibrospongia delicata* (10), *Siphopteron ladrones* (10), *Tambja caeruleocirrus* (10), *Tergiposacca longicerata* (10), *Trichomya hirsuta* (10), *Aclyvolva coarctata* (9), *Amonovula piriei* (9), *Austruca triangularis* (9), *Bentosites macleayi* (9), *Cornu aspersum* (9), *Dermatobranchus fasciatus* (9), *Euglandina rosea* (9), *Gymnodoris amakusana* (9), *Hanah hanagasa* (9), *Hypselodoris sagamiensis* (9), *Limenandra fusiformis* (9), *Lysmata rauli* (9), *Montfortula variegata* (9), *Rhytisma fulvum* (9), *Trapania euryeia* (9), *Armina scotti* (8), *Ceratodoris stellata* (8), *Cerberilla annulata* (8), *Cerithidea anticipata* (8), *Conglomeratusclera coerulea* (8), *Crenavolva aureola* (8), *Edwardsianthus gilbertensis* (8), *Gourmya gourmyi* (8), *Gymnodoris boussionae* (8), *Gymnodoris suggens* (8), *Hypselodoris melanesica* (8), *Maritigrella eschara* (8), *Platyzoanthus mussoides* (8), *Pseudoceros monostichos* (8), *Reteterebella lirrf* (8), *Steorra bellaria* (8), *Tenellia poritophages* (8), *Thylacodes grandis* (8), *Ardeadoris pullata* (7), *Crenavolva marmorata* (7), *Dermatobranchus gonatophorus* (7), *Discodoris laminea* (7), *Discosoma nummiforme* (7), *Doto gaeli* (7), *Eucrassatella cumingii* (7), *Filifusus filamentosus* (7), *Ischnochiton acomphus* (7), *Lataxiena blosvillei* (7), *Latirolagena smaragdulus* (7), *Liolophura gaimardi* (7), *Lytocarpia nigra* (7), *Naria eburnea* (7), *Odontosyllis marombibooral* (7), *Ophiomastix pictum* (7), *Pelagella felis* (7), *Pleurehdera pellucida* (7), *Pseudoceros irretitus* (7), *Quasimitra variabilis* (7), *Roboastra tentaculata* (7), *Samla bilas* (7), *Syrinx aruana* (7), *Tambja blacki* (7), *Tambja tenuilineata* (7), *Trapania franae* (7), *Amphimedon sulcata* (6), *Austrocochlea porcata* (6), *Basilometra boschmai* (6), *Bulaceros porcellanus* (6), *Ceratodoris hallucigenia* (6), *Contradusta walkeri* (6), *Dermatobranchus tuberculatus* (6), *Fimbriaphyllia yaeyamensis* (6), *Gibberulus dekkersi* (6), *Hermania rubrata* (6), *Hicksonella expansa* (6), *Ilyella gigas* (6), *Lytocarpia phyteuma* (6), *Martadoris limaciformis* (6), *Physalia megalista* (6), *Physalia mikazuki* (6), *Pinnigorgia flava* (6), *Platydoris sabulosa* (6), *Pseudoceros lindae* (6), *Pseudoceros rubronanus* (6), *Rhodactis bryoides* (6), *Ruditapes aspera* (6), *Siphonaria namukaensis* (6), *Turbo artensis* (6), *Turrilatirus turritus* (6), *Acropora tersa* (5), *Asterophilia carlae* (5), *Calthalotia arruensis* (5), *Conuber incei* (5), *Cyclocoeloma tuberculatum* (5), *Cyerce whaapi* (5), *Dulcerana granularis* (5), *Echinolittorina austrotrochoides* (5), *Favites valenciennesi* (5), *Hadra bipartita* (5), *Hamopontonia fungicola* (5), *Hiatavolva depressa* (5), *Iciligorgia brunnea* (5), *Moira lethe* (5), *Naria cernica* (5), *Pelagella violacea* (5), *Petrolisthes haplodactylus* (5), *Pseudobiceros gratus* (5), *Pseudobiceros hymanae* (5), *Pteria heteroptera* (5), *Pteroeides argenteum* (5), *Ricinella rubusidaeus* (5), *Semperula wallacei* (5), *Sesarmops imperator* (5), *Talitroides topitotum* (5), *Trapania bourdili* (5), *Tuerkayana rotundum* (5), *Xestodillo zebricolor* (5), *Zoanthus kuroshio* (5), *Abronica payaso* (4), *Alpheus richardsoni* (4), *Asterophilia culcitae* (4), *Bentosites fortasse* (4), *Chitonopsis booyoolie* (4), *Ciboticola lunata* (4), *Circulium rotundatum* (4), *Clibanarius antennatus* (4), *Clithon oualaniense* (4), *Coneuplecta pampini* (4), *Contradusta bregeriana* (4), *Costacallista erycina* (4), *Cuspivolva queenslandica* (4), *Dendrotrochus eva* (4), *Elysia bennettae* (4), *Elysia thompsoni* (4), *Eubranchus ocellatus* (4), *Hydrozoanthus gracilis* (4), *Leptomenaeus dolichosternum* (4), *Liardetia scandens* (4), *Loimia tuberculata* (4), *Lysiosquilla sulcata* (4), *Massinium magnum* (4), *Myurellopsis undulata* (4), *Naria helvola* (4), *Naria labrolineata* (4), *Naviculavolva deflexa* (4), *Noumeaella rehderi* (4), *Phrikoceros fritillus* (4), *Phyllidia goslineri* (4), *Phyllodoce novaehollandiae* (4), *Pseudoceros agattiensis* (4), *Pseudoceros duplicinctus* (4), *Pseudoceros galatheensis* (4), *Pseudoceros jebborum* (4), *Pseudoceros laingensis* (4), *Pseudoceros leptostictus* (4), *Sagaminopteron pohnpei* (4), *Samla riwo* (4), *Sarasinula plebeia* (4), *Schizochiton incisus* (4), *Sclerodoris rubicunda* (4), *Septaria macrocephala* (4), *Strigatella scutulata* (4), *Thranita pelsarti* (4), *Thuridilla kathae* (4), *Tropidotropis trichocoma* (4), *Unedogemmula indica* (4), *Venezillo parvus* (4), *Vojmirophthalmus minabensis* (4), *Acanthozoon fuscobulbosum* (3), *Aliculastrum debile* (3), *Anteaeolidiella cacaotica* (3), *Avaldesia tamatoa* (3), *Batillaria australis* (3), *Bursatella ocelligera* (3), *Chama pulchella* (3), *Clibanarius harisi* (3), *Cribrarula melwardi* (3), *Cyerce kikutarobabai* (3), *Domiporta circula* (3), *Epitonium imperiale* (3), *Gelastocaris paronai* (3), *Gemmulimitra avenacea* (3), *Grapsodes notatus* (3), *Haliclona milnei* (3), *Haliclona nematifera* (3), *Isanda coronata* (3), *Isarachnanthus bandanensis* (3), *Jasminisis cavatica* (3), *Launsina rubropurpurata* (3), *Limenandra barnosii* (3), *Maritigrella virgulata* (3), *Nemocardium probatum* (3), *Odontozona arbur* (3), *Oliva brettinghami* (3), *Paguritta morgani* (3), *Panderevela* (3), *Paphia crassisulca* (3), *Paralemnalia clavata* (3), *Parasphaerasclera grayi* (3), *Phrikoceros katoi* (3), *Phyllidia haegeli* (3), *Pseudobiceros damawan* (3), *Pseudobiceros stellae* (3), *Pseudoceros contrarius* (3), *Pseudoceros gamblei* (3), *Pseudoceros prudhoei* (3), *Rhynchotrochus macgillivrayi* (3), *Solen vaginoides* (3), *Sturanya sublaevigata* (3), *Trapania joannotae* (3), *Vasticardium coralense* (3), *Xenia umbellata* (3), *Xenophora solarioides* (3), *Acrozoanthus australiae* (2), *Actinimenes inornatus* (2), *Aegires flores* (2), *Aegires malinus* (2), *Aequorea kurangai* (2), *Alpheus rubromaculatus* (2), *Anilocra nemipteri* (2), *Anthopleura buddemeieri* (2), *Ardeadoris averni* (2), *Ardeadoris rubroannulata* (2), *Armina occulta* (2), *Astralium tentoriiforme* (2), *Astropecten sumbawanus* (2), *Australoplax tridentata* (2), *Autolytinae* (2), *Baeolidia variabilis* (2), *Bornella pele* (2), *Briansmithia ptychomphala* (2), *Bunaster uniserialis* (2), *Callyspongia communis* (2), *Calthalotia fragum* (2), *Canarium elegans* (2), *Caridina brevidactyla* (2), *Caridina meridionalis* (2), *Carminodoris nodulosa* (2), *Cellana conciliata* (2), *Chloeia slapcinskyi* (2), *Chromodoris burni* (2), *Clarkcomanthus albinotus* (2), *Clathria mima* (2), *Clibanarius fonticola* (2), *Corticium niger* (2), *Coscinoderma nardorus* (2), *Cristimenes commensalis* (2), *Cucullaearca foliata* (2), *Cuspivolva ostheimerae* (2), *Cyerce katiae* (2), *Cymbiola intruderi* (2), *Dermatobranchus caeruleomaculatus* (2), *Diminovula coroniola* (2), *Diodora jukesii* (2), *Dolomena epidromis* (2), *Doriprismatica paladentata* (2), *Elysia nealae* (2), *Ercolania annelyleorum* (2), *Figuladra appendiculata* (2), *Fragum whitleyi* (2), *Gastrocopta servilis* (2), *Gelasimus jocelynae* (2), *Globovula cavanaghi* (2), *Goniobranchus splendidus* (2), *Goniodoridella geminae* (2), *Haloa constricta* (2), *Hiatodoris fellowsi* (2), *Holothuria roseomaculata* (2), *Jonas leuteanus* (2), *Limenandra rosanae* (2), *Mactra abbreviata* (2), *Marilynessa starena* (2), *Melampus granifer* (2), *Micromelo barbarae* (2), *Micromphalia abax* (2), *Mictyris livingstonei* (2), *Ministrombus athenius* (2), *Murphitella franklandiensis* (2), *Naria poraria* (2), *Nassarius optimus* (2), *Naticarius colliei* (2), *Nerita trifasciata* (2), *Nesodillo sarasini* (2), *Noumeaella isa* (2), *Ophiolepis nodosa* (2), *Ovachlamys fulgens* (2), *Pagurus decimbranchiae* (2), *Palaemonella smiti* (2), *Palola viridis* (2), *Paracorynactis hoplites* (2), *Pardalinops testudinarius* (2), *Patelloida cryptalirata* (2), *Pharaonella aurea* (2), *Phenacovolva schmidi* (2), *Phrikoceros diadaleos* (2), *Phyllidia scottjohnsoni* (2), *Phyllidiopsis gemmata* (2), *Pirenella cingulata* (2), *Plakobranchus papua* (2), *Plaxiphora obscurella* (2), *Primovula panthera* (2), *Pseudobiceros bajae* (2), *Pseudoceros bolool* (2), *Pseudoceros gravieri* (2), *Pseudoceros scriptus* (2), *Pseudonebularia chrysalis* (2), *Pyrgoniscus cinctutus* (2), *Reticunassa paupera* (2), *Scopalina hapalia* (2), *Scyllaea fulva* (2), *Siphonaria caledonica* (2), *Steorra mourilyani* (2), *Strigatella aurantia* (2), *Tambja pulcherrima* (2), *Tegulaplax hululensis* (2), *Tellinella cruciata* (2), *Tenellia nakapila* (2), *Terpios gelatinosus* (2), *Thranita spinimana* (2), *Tonna poppei* (2), *Trapania reticulata* (2), *Tubulophilinopsis lineolata* (2), *Turbo haynesi* (2), *Verconia alboannulata* (2), *Verconia laboutei* (2), *Vexillum taeniatum* (2), *Xanthomelon saginatum* (2), *Xestodillo politus* (2), *Acartia* (1), *Actinimenes ornatellus* (1), *Aeolidiopsis ransoni* (1), *Aldersladia magnificus* (1), *Allopeas clavulinum* (1), *Amoria jansae* (1), *Amoria praetexta* (1), *Amphimedon paraviridis* (1), *Anthenea polygnatha* (1), *Antigona laqueata* (1), *Antigona persimilis* (1), *Antonietta janthina* (1), *Arakawania granulata* (1), *Arcania echinata* (1), *Arcania foliolata* (1), *Arcania sagamiensis* (1), *Armandia* (1), *Asterospicularia randalli* (1), *Atopos australis* (1), *Aurelia vitiana* (1), *Austroharpa exquisita* (1), *Austromactra contraria* (1), *Austrominius modestus* (1), *Avaldesia tahala* (1), *Berndtia purpurea* (1), *Bresedium brevipes* (1), *Breviturma brevipes* (1), *Brissopsis micropetala* (1), *Caledomelanella mariei* (1), *Calthalotia strigata* (1), *Cancellaphera amasia* (1), *Casmaria boblehmani* (1), *Cassis nana* (1), *Ceratodoris atkinsonorum* (1), *Ceratodoris nakamotoensis* (1), *Coenobita carnescens* (1), *Coleusia magna* (1), *Columbarium harrisae* (1), *Columbarium hystriculum* (1), *Coneuplecta calculosa* (1), *Conus alexandrei* (1), *Corymorpha tropica* (1), *Coryphellina rubrolineata* (1), *Crella erecta* (1), *Crenavolva matsumiyai* (1), *Cryptoplax elioti* (1), *Cryptoplax oculata* (1), *Cubaris nigroflava* (1), *Cucullaearca multivillosa* (1), *Cunina* (1), *Cuspivolva howlandae* (1), *Cymbiola cracenta* (1), *Cymbiola perplicata* (1), *Cymbiola thatcheri* (1), *Dardanus longior* (1), *Dendronephthya hemprichi* (1), *Dendrotrochus layardi* (1), *Dermatobranchus phyllodes* (1), *Dermatobranchus rodmani* (1), *Diaphorodoris* (1), *Diarthrodes* (1), *Diodora lineata* (1), *Diodora sieboldii* (1), *Diogenes viridis* (1), *Discosoma dawydoffi* (1), *Dolomena succincta* (1), *Dolomena vittata* (1), *Doris poddubetskaiae* (1), *Echinoplana celerrima* (1), *Elysia asbecki* (1), *Enchiridium japonicum* (1), *Engina cronuchorda* (1), *Epitonium tenellum* (1), *Epulaega lethrina* (1), *Estellacar saga* (1), *Eudactylopus* (1), *Eumarcia fumigata* (1), *Eunice dharastii* (1), *Figuladra incei* (1), *Glaucilla bennettae* (1), *Glossodoris aureola* (1), *Glyptophysa novahollandica* (1), *Gnathia* (1), *Gomophia egeriae* (1), *Goniodoridella unidonta* (1), *Goniosupradens hawaiensis* (1), *Goniosupradens obtusifrons* (1), *Gymnodoris knutsonae* (1), *Gyrineum pulchellum* (1), *Gyroscala commutata* (1), *Hadra webbi* (1), *Haloa wallisii* (1), *Hamopontonia physogyra* (1), *Hancockia* (1), *Hemiliostraca ophiarachnicola* (1), *Hesione paulayi* (1), *Hesione uchidai* (1), *Heteronucia perlata* (1), *Hexabranchus giganteus* (1), *Hiatula connectens* (1), *Hippolyte commensalis* (1), *Hiraseadusta langfordi* (1), *Hypselodoris apolegma* (1), *Hypselodoris godeffroyana* (1), *Imbricaria hrdlickai* (1), *Imbricariopsis punctata* (1), *Indianastra sarasini* (1), *Isognomon californicus* (1), *Karstarma umbra* (1), *Knopia octocontacanalis* (1), *Laevistrombus guidoi* (1), *Laomenes pardus* (1), *Leporimetis contorta* (1), *Leptoplax noumeaensis* (1), *Lissocarcinus polybioides* (1), *Littoraria philippiana* (1), *Longchaeus acus* (1), *Longibranchus putnami* (1), *Lupocyclus rotundatus* (1), *Lynceus insularis* (1), *Lysidice* (1), *Lysmata lipkei* (1), *Macrophiothrix rhabdota* (1), *Mactra dissimilis* (1), *Mactra queenslandica* (1), *Mactra turgida* (1), *Maculastrombus microurceus* (1), *Marilynessa yulei* (1), *Marionia distincta* (1), *Mexichromis festiva* (1), *Mexichromis katalexis* (1), *Mictyris darwinensis* (1), *Mictyris platycheles* (1), *Monomia rubromarginata* (1), *Nannamoria inopinata* (1), *Naria miliaris* (1), *Nassarius algidus* (1), *Nassarius horridus* (1), *Nassarius particeps* (1), *Naticarius zonalis* (1), *Nebularia eremitarum* (1), *Neoernsta naturalis* (1), *Niparaya* (1), *Noctepuna mayana* (1), *Nodolatirus nodatus* (1), *Oliva rubrolabiata* (1), *Oxynoe jacksoni* (1), *Paguristes jalur* (1), *Pagurus pitagsaleei* (1), *Paphies elongata* (1), *Paracondylactis singaporensis* (1), *Paradusta hungerfordi* (1), *Paralemnalia digitiformis* (1), *Paraminabea arborea* (1), *Parasesarma lividum* (1), *Parasesarma longicristatum* (1), *Parmacochlea furca* (1), *Patelloida heteromorpha* (1), *Peasiella lutulenta* (1), *Pedinogyra effossa* (1), *Phanerophthalmus albotriangulatus* (1), *Phanogenia multibrachiata* (1), *Phanogenia typica* (1), *Pharaonella pharaonis* (1), *Phenacovolva rehderi* (1), *Philine caledonica* (1), *Phrikoceros baibaiye* (1), *Phycocaris simulans* (1), *Phyllamphion elegans* (1), *Phyllidia alyta* (1), *Phyllidiella hageni* (1), *Phyllodesmium undulatum* (1), *Pipestela occidentalis* (1), *Pipestela terpenensis* (1), *Placostylus scarabus* (1), *Pleurobranchus weberi* (1), *Polyodontes kuroshio* (1), *Pseudobiceros periculosus* (1), *Pseudobiceros sharroni* (1), *Pseudoceros atropurpureus* (1), *Pseudoceros cruentus* (1), *Pseudoceros felis* (1), *Pseudoceros heronensis* (1), *Pseudoceros lactolimbus* (1), *Pseudoceros zebra* (1), *Pseudonebularia cucumerina* (1), *Pseudonebularia kantori* (1), *Pseudonebularia proscissa* (1), *Pterynotus patagiatus* (1), *Pycnoclavella flava* (1), *Pylopaguropsis speciosa* (1), *Rhinoclavis brettinghami* (1), *Rhizophysa eysenhardtii* (1), *Rhodactis inchoata* (1), *Rhyssoplax ectypa* (1), *Richerius marqueti* (1), *Scabricola olivaeformis* (1), *Scalptia scalarina* (1), *Scandarma gracilipes* (1), *Siphonaria bourailensis* (1), *Siphonaria hienghenensis* (1), *Siphonaria jiigurruensis* (1), *Smaragdia patburkeae* (1), *Spondylus visayensis* (1), *Subulina octona* (1), *Sycon capricorn* (1), *Tegillarca addita* (1), *Tenagodus bernardii* (1), *Tenagodus ponderosus* (1), *Terebra tricolor* (1), *Tesseropora rosea* (1), *Thordisa villosa* (1), *Thuridilla ratna* (1), *Tonna tankervillii* (1), *Tudivasum amandacantamessae* (1), *Tudivasum annettae* (1), *Tudivasum barbaracollinsae* (1), *Tylothais aculeata* (1), *Tytthosoceros lizardensis* (1), *Urocaridella degravei* (1), *Verconia verconiforma* (1), *Vexillum intermedium* (1), *Volutoconus mcmichaeli* (1), *Xanthias joanneae* (1), *Xanthomelon pachystylum* (1)

</details>

## Nicht aufgelöste Namen der Reihenfolge-Quelle

Die Referenz-DB der App kennt diese Namen nicht; die App fände sie auch nicht.

| Name | iNat |
|---|---|
| *Stolephorus* | 3 |
| *Chrysophrys auratus* | 1 |
| *Hapalochlaena* | 1 |
| *Lampris* | 1 |
| *Paracheilinus amanda* | 1 |
| *Pegasus* | 1 |
