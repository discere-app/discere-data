# Bericht: Südpazifik (`recipes/south_pacific.json`)

Erzeugt von `scripts/build_deck.py`. Daten bestimmen die Reihenfolge, Verbreitungsdaten und Führer bestätigen das Vorkommen, die Highlights sind von Hand gewählt.

- Referenz-DB: v3 (FishBase v26.06, SeaLifeBase v26.06)
- Salz/Süß: FishBase/SeaLifeBase v25.04 (species.parquet)
- iNaturalist: 1142 Taxa (Seiten: 3)
- OBIS: 2683 Arten mit Nachweisen außer iNaturalist
- Bild: https://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/Blacktip_reef_sharks_at_Moorea_2025.jpg/330px-Blacktip_reef_sharks_at_Moorea_2025.jpg — Borut Furlan, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Blacktip_reef_sharks_at_Moorea_2025.jpg

## Gebiete

- iNaturalist: Fiji (7332), French Polynesia (6748), Cook Islands (10288), Samoa (8504), American Samoa (8548), Tonga (7841)
- OBIS: Fidschi westlich 180°, Lau-Inseln, Tonga und Samoa (schließt Wallis und Futuna ein), Cookinseln, Französisch-Polynesien
- FishBase/SeaLifeBase-Verbreitung: 242, 258, 258:PF-AU, 258:PF-GA, 258:PF-MA, 258:PF-SO, 258:PF-TU, 184, 882, 016, 776

## Übersicht

- Arten der Reihenfolge-Quelle, aufgelöst: 1134; nicht aufgelöst: 7
- ausgeschlossen: 396
  - zu wenige Nachweise: 342
  - zu klein: 33
  - kein Meeresfisch: 16
  - nur tiefer als die Tauchgrenze: 3
  - von Hand ausgeschlossen: 2
- Kandidaten nach den Filtern: 738
- Deck: 158 Arten (Level 1: 48, Level 2: 60, Level 3: 50); Umfang laut Rezept 40/60/50 plus Highlights
- Highlights: 8 im Deck, 0 verworfen

## Zu entscheiden

Keine Warnungen.

## Hinweise: Namen

Diese Arten führt das Deck nicht unter dem bevorzugten Namen der Referenz-DB, sondern unter dem der Quelle, bei iNaturalist unter dem, unter dem sie in der Region zählt. Nichts zu entscheiden: Die App löst jeden davon über die Synonyme der Referenz-DB zur selben Art auf.

| Name im Deck | Subdeck | Referenz-DB |
|---|---|---|
| *Chrysiptera leucopoma* | level-2 | *Chrysiptera brownriggii* |
| *Acanthaster solaris* | invertebrates | *Acanthaster planci* |
| *Pteraeolidia semperi* | invertebrates | *Pteraeolidia ianthina* |

## Verworfene Highlights

Keine.

## iNaturalist-Namen zugeordnet

Laut `recipes/inat_names.json`: iNaturalist nennt die Art anders als die Referenz-DB; die Zählung kommt zu der der Referenz-DB-Art.

| iNaturalist | Referenz-DB | iNat | Art | Beleg |
|---|---|---|---|---|
| *Pseudanthias cheirospilos* | *Pseudanthias squamipinnis* | 405 | Abspaltung | https://www.inaturalist.org/taxon_changes/147467 |
| *Coris schroederii* | *Coris batuensis* | 71 | Abspaltung | https://www.inaturalist.org/taxon_changes/157302 |
| *Eviotops sebreei* | *Eviota sebreei* | 50 | Umbenennung | https://www.inaturalist.org/taxon_changes/178922 |
| *Eviotops oculineatus* | *Eviota oculineata* | 33 | Umbenennung | https://www.inaturalist.org/taxon_changes/178909 |
| *Eviotops prasites* | *Eviota prasites* | 22 | Umbenennung | https://www.inaturalist.org/taxon_changes/178916 |
| *Eviotops sigillatus* | *Eviota sigillata* | 22 | Umbenennung | https://www.inaturalist.org/taxon_changes/178924 |
| *Eviotops cometa* | *Eviota cometa* | 16 | Umbenennung | https://www.inaturalist.org/taxon_changes/178892 |
| *Pinnoctopus aspilosomatis* | *Callistoctopus aspilosomatis* | 10 | Umbenennung | https://www.inaturalist.org/taxon_changes/172611 |
| *Eviotops dorsogilvus* | *Eviota dorsogilva* | 7 | Umbenennung | https://www.inaturalist.org/taxon_changes/178893 |
| *Filistriatus sexfilis* | *Polydactylus sexfilis* | 3 | Umbenennung | https://www.inaturalist.org/taxon_changes/165559 |
| *Pinnoctopus ornatus* | *Callistoctopus ornatus* | 2 | Umbenennung | https://www.inaturalist.org/taxon_changes/172615 |

## Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Terapon jarbua* | 210 | Küstenfisch über Sand, in Flussmündungen und Lagunen, keine Begegnung am Riff. |
| *Anguilla marmorata* | 174 | Süßwasseraal der Flüsse, keine Begegnung am Riff. |

## Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Carcharhinus amblyrhynchos* | Hunderte Graue Riffhaie stehen im Südpass von Fakarava, die bekannte Haiwand. | 79 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Sphyrna mokarran* | Der Große Hammerhai erscheint im Tiputa-Pass von Rangiroa und vor Bora Bora. | 583 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Negaprion acutidens* | Der Sichelflossen-Zitronenhai ist in den Lagunen von Moorea und Bora Bora eine sichere Begegnung. | 180 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Carcharhinus leucas* | Der Bullenhai ist das Ziel des bekannten Haitauchgangs in der Beqa-Lagune auf Fidschi. | 153 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Mobula alfredi* | Der Riffmanta besucht Putzerstationen in Bora Bora, Tikehau und an Fidschis Manta Reef. | 106 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Epinephelus polyphekadion* | Tausende Tarnfleck-Zackenbarsche laichen jedes Jahr gemeinsam im Südpass von Fakarava. | 156 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Cheilinus undulatus* | Der Napoleon ist an vielen Pässen zutraulich und gehört zu den größten Riffbewohnern. | 91 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Megaptera novaeangliae* | Buckelwale kalben von Juli bis Oktober vor Tonga und Rurutu, wo man mit ihnen schnorcheln darf. | – | Verbreitung | Level 1 |

## Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 157/158 (99 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 74/158 (47 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 3/158 (2 %)
- Familien ohne Volksnamen `de`: 7/40 (18 %): *Aetobatidae*, *Anthiadidae*, *Balaenopteridae*, *Cheloniidae*, *Epinephelidae*, *Mobulidae*, *Octopodidae*
- Familien ohne Volksnamen `en`: 0/40 (0 %)

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Megaptera novaeangliae*: Verbreitung

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „Meerbarbe“: *Mulloidichthys flavolineatus*, *Mulloidichthys vanicolensis*

## Deck

Spalten: Rang unter den Kandidaten, Zählung der Reihenfolge-Quelle (iNat), OBIS-Nachweise ohne den iNaturalist-Datensatz, Einträge der FishBase/SeaLifeBase-Verbreitung in den Rezept-Regionen (~~durchgestrichen~~: Eintrag sagt „nicht vorhanden“), Wasser laut FishBase/SeaLifeBase.

### Level 1 (48)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 1 | *Thalassoma hardwicke* (320 Beobachter) | 1082 | 3515 | native ×9 | Meer |
| 2 | *Acanthurus triostegus* (340 Beobachter) | 1033 | 1279 | native ×11 | Meer |
| 3 | *Rhinecanthus aculeatus* (401 Beobachter) | 999 | 445 | native ×11 | Meer |
| 4 | *Carcharhinus melanopterus* (469 Beobachter) | 966 | 159 | native ×11 | Brack/Meer |
| 5 | *Chaetodon lunulatus* (321 Beobachter) | 960 | 1603 | native ×7 | Meer |
| 6 | *Abudefduf sexfasciatus* (357 Beobachter) | 917 | 552 | native ×11 | Meer |
| 7 | *Zanclus cornutus* (383 Beobachter) | 916 | 2104 | native ×10 | Meer |
| 8 | *Halichoeres trimaculatus* (233 Beobachter) | 822 | 1089 | native ×9 | Meer |
| 9 | *Chlorurus spilurus* (207 Beobachter) | 805 | 2696 | native ×8 | Meer |
| 10 | *Chaetodon citrinellus* (276 Beobachter) | 799 | 2153 | native ×10 | Meer |
| 11 | *Centropyge flavissima* (265 Beobachter) | 743 | 5247 | native ×10 | Meer |
| 12 | *Chaetodon auriga* (Quelle: *Chaetodon auriga × lunula*; 320 Beobachter) | 735 | 1279 | native ×11 | Meer |
| 13 | *Balistapus undulatus* (278 Beobachter) | 734 | 4194 | native ×10 | Meer |
| 14 | *Gomphosus varius* (263 Beobachter) | 715 | 4802 | native ×10 | Meer |
| 15 | *Amphiprion barberi* (223 Beobachter) | 710 | 11 | native ×3 | Meer |
| 16 | *Chaetodon vagabundus* (247 Beobachter) | 707 | 1569 | native ×9 | Meer |
| 17 | *Chaetodon ulietensis* (263 Beobachter) | 678 | 1028 | native ×9 | Meer |
| 18 | *Dascyllus trimaculatus* (221 Beobachter) | 637 | 649 | native ×8 | Meer |
| 19 | *Chromis viridis* (258 Beobachter) | 636 | 726 | native ×9 | Meer |
| 20 | *Halichoeres hortulanus* (215 Beobachter) | 635 | 3695 | native ×9 | Meer |
| 21 | *Heniochus chrysostomus* (260 Beobachter) | 622 | 997 | native ×9 | Meer |
| 22 | *Ctenochaetus striatus* (190 Beobachter) | 583 | 14083 | native ×10 | Meer |
| 23 | *Cheilinus chlorourus* (185 Beobachter) | 566 | 1291 | native ×10 | Meer |
| 24 | *Amphiprion chrysopterus* (186 Beobachter) | 555 | 335 | native ×6 | Meer |
| 25 | *Chaetodon ephippium* (253 Beobachter) | 555 | 1334 | native ×11 | Meer |
| 26 | *Dascyllus aruanus* (199 Beobachter) | 538 | 1233 | native ×9 | Meer |
| 27 | *Epinephelus merra* (212 Beobachter) | 523 | 996 | native ×10 | Meer |
| 28 | *Zebrasoma velifer* (199 Beobachter) | 519 | 1688 | native ×10 | Meer |
| 29 | *Chrysiptera taupou* (176 Beobachter) | 516 | 4303 | native ×3 | Meer |
| 30 | *Canthigaster solandri* (204 Beobachter) | 509 | 384 | native ×9 | Meer |
| 31 | *Zebrasoma scopas* (181 Beobachter) | 506 | 4380 | native ×10 | Meer |
| 32 | *Labroides dimidiatus* (206 Beobachter) | 494 | 3167 | native ×10 | Meer |
| 33 | *Acanthurus lineatus* (192 Beobachter) | 485 | 2610 | native ×11 | Meer |
| 34 | *Mulloidichthys flavolineatus* (185 Beobachter) | 479 | 605 | native ×11 | Meer |
| 35 | *Pateobatis fai* (289 Beobachter) | 478 | 14 | native ×8 | Meer |
| 36 | *Chaetodon lunula* (207 Beobachter) | 476 | 1235 | native ×11 | Meer |
| 37 | *Stegastes nigricans* (165 Beobachter) | 457 | 739 | native ×9 | Meer |
| 38 | *Abudefduf septemfasciatus* (206 Beobachter) | 456 | 35 | native ×7 | Meer |
| 39 | *Pomacentrus pavo* (180 Beobachter) | 454 | 176 | native ×9 | Meer |
| 40 | *Pygoplites diacanthus* (185 Beobachter) | 454 | 1792 | native ×9 | Meer |
| 79 | *Carcharhinus amblyrhynchos* (Highlight; 86 Beobachter) | 290 | 104 | native ×11 | Meer |
| 583 | *Sphyrna mokarran* (Highlight; 9 Beobachter) | 13 | 11 | native ×3 | Brack/Meer |
| 180 | *Negaprion acutidens* (Highlight; 94 Beobachter) | 136 | 19 | native ×10 | Brack/Meer |
| 153 | *Carcharhinus leucas* (Highlight; 71 Beobachter) | 163 | 15 | native ×6 | Süß/Brack/Meer |
| 106 | *Mobula alfredi* (Highlight; 138 Beobachter) | 228 | 18 | native ×2 | Süß/Meer |
| 156 | *Epinephelus polyphekadion* (Highlight; 76 Beobachter) | 162 | 251 | native ×10 | Meer |
| 91 | *Cheilinus undulatus* (Highlight; 107 Beobachter) | 251 | 431 | native ×11 | Meer |
| – | *Megaptera novaeangliae* (Highlight) | – | – | native ×10 | Meer |

### Level 2 (60)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 41 | *Fistularia commersonii* (214 Beobachter) | 444 | 128 | native ×10 | Meer |
| 42 | *Gymnothorax javanicus* (227 Beobachter) | 443 | 96 | native ×10 | Meer |
| 43 | *Parupeneus multifasciatus* (187 Beobachter) | 434 | 4893 | native ×11 | Meer |
| 44 | *Chelonia mydas* (256 Beobachter) | 433 | 12 | native ×9 | Meer |
| 45 | *Epibulus insidiator* (158 Beobachter) | 424 | 1373 | native ×10 | Meer |
| 46 | *Ellochelon vaigiensis* (250 Beobachter) | 416 | 59 | native ×10 | Süß/Brack/Meer |
| 47 | *Caranx melampygus* (205 Beobachter) | 415 | 1028 | native ×10 | Brack/Meer |
| 48 | *Pseudanthias squamipinnis* (95 Beobachter) | 405 | 97 | native ×2 | Meer |
| 49 | *Chaetodon ornatissimus* (160 Beobachter) | 403 | 983 | native ×10 | Meer |
| 50 | *Paracirrhites arcatus* (155 Beobachter) | 391 | 3940 | native ×10 | Meer |
| 51 | *Lutjanus fulvus* (159 Beobachter) | 385 | 1142 | native ×11 | Süß/Brack/Meer |
| 52 | *Paracirrhites forsteri* (142 Beobachter) | 385 | 1396 | native ×10 | Meer |
| 53 | *Triaenodon obesus* (167 Beobachter) | 378 | 304 | native ×11 | Meer |
| 54 | *Chaetodon unimaculatus* (175 Beobachter) | 377 | 1039 | native ×11 | Meer |
| 55 | *Thalassoma lutescens* (111 Beobachter) | 375 | 3350 | native ×10 | Meer |
| 56 | *Aulostomus chinensis* (185 Beobachter) | 367 | 520 | native ×11 | Meer |
| 57 | *Monotaxis grandoculis* (140 Beobachter) | 367 | 2203 | native ×11 | Meer |
| 58 | *Chaetodon trifascialis* (147 Beobachter) | 361 | 1142 | native ×10 | Meer |
| 59 | *Gnathodentex aureolineatus* (117 Beobachter) | 361 | 827 | native ×11 | Meer |
| 60 | *Balistoides viridescens* (189 Beobachter) | 357 | 293 | native ×11 | Meer |
| 61 | *Chaetodon reticulatus* (144 Beobachter) | 346 | 3365 | native ×10 | Meer |
| 62 | *Oxymonacanthus longirostris* (130 Beobachter) | 345 | 332 | native ×2 | Meer |
| 63 | *Coris aygula* (128 Beobachter) | 329 | 906 | native ×10 | Meer |
| 64 | *Dascyllus reticulatus* (94 Beobachter) | 327 | 1139 | native ×4 | Meer |
| 65 | *Scarus schlegeli* (105 Beobachter) | 319 | 2838 | native ×10 | Meer |
| 66 | *Neoniphon sammara* (147 Beobachter) | 318 | 837 | native ×10 | Meer |
| 67 | *Cephalopholis argus* (144 Beobachter) | 310 | 3893 | native ×11 | Meer |
| 68 | *Naso lituratus* (134 Beobachter) | 309 | 3374 | native ×11 | Meer |
| 69 | *Chaetodon pelewensis* (121 Beobachter) | 308 | 3807 | native ×10 | Meer |
| 70 | *Stethojulis bandanensis* (106 Beobachter) | 307 | 1103 | native ×10 | Meer |
| 71 | *Chaetodon baronessa* (119 Beobachter) | 306 | 535 | native ×2 | Meer |
| 72 | *Parupeneus barberinus* (147 Beobachter) | 305 | 696 | native ×11 | Meer |
| 73 | *Arothron meleagris* (169 Beobachter) | 302 | 158 | native ×10 | Meer |
| 74 | *Scolopsis bilineata* (105 Beobachter) | 302 | 874 | native ×2 | Meer |
| 75 | *Arothron nigropunctatus* (136 Beobachter) | 298 | 237 | native ×4 | Meer |
| 76 | *Centropyge bicolor* (108 Beobachter) | 295 | 610 | native ×4 | Meer |
| 77 | *Aetobatus ocellatus* (177 Beobachter) | 294 | 15 | native ×7 | Brack/Meer |
| 78 | *Chlorurus bleekeri* (79 Beobachter) | 291 | 613 | native ×3 | Meer |
| 80 | *Ostracion cubicum* (151 Beobachter) | 290 | 127 | native ×10 | Meer |
| 81 | *Scarus psittacus* (119 Beobachter) | 285 | 1921 | native ×10 | Meer |
| 82 | *Forcipiger flavissimus* (145 Beobachter) | 284 | 1108 | native ×10 | Meer |
| 83 | *Pomacentrus vaiuli* (86 Beobachter) | 282 | 8977 | native ×3 | Meer |
| 84 | *Chaetodon rafflesii* (106 Beobachter) | 272 | 504 | native ×6 | Brack/Meer |
| 85 | *Siganus spinus* (126 Beobachter) | 270 | 776 | native ×8 | Meer |
| 86 | *Amphiprion perideraion* (94 Beobachter) | 268 | 58 | native ×4 | Brack/Meer |
| 87 | *Chrysiptera leucopoma* (110 Beobachter) | 266 | 1304 | native ×9 | Meer |
| 88 | *Amphiprion maohiensis* (127 Beobachter) | 261 | 3 | native ×1 | ? |
| 89 | *Coris gaimard* (113 Beobachter) | 260 | 856 | native ×9, questionable ×1 | Meer |
| 90 | *Myripristis violacea* (115 Beobachter) | 255 | 274 | native ×11 | Meer |
| 92 | *Sargocentron spiniferum* (139 Beobachter) | 251 | 922 | native ×11 | Meer |
| 93 | *Centropyge bispinosa* (87 Beobachter) | 248 | 3016 | native ×8 | Meer |
| 94 | *Cheilinus trilobatus* (100 Beobachter) | 248 | 1214 | native ×10 | Brack/Meer |
| 95 | *Monotaxis heterodon* (108 Beobachter) | 248 | 309 | – | Meer |
| 96 | *Acanthurus pyroferus* (83 Beobachter) | 242 | 1035 | native ×11 | Meer |
| 97 | *Dascyllus flavicaudus* (91 Beobachter) | 242 | 151 | native ×6 | Meer |
| 98 | *Lutjanus gibbus* (124 Beobachter) | 241 | 1203 | native ×10 | Meer |
| 99 | *Eretmochelys imbricata* (160 Beobachter) | 240 | 11 | native ×7 | Brack/Meer |
| 100 | *Melichthys vidua* (116 Beobachter) | 240 | 3930 | native ×10 | Meer |
| 101 | *Scarus oviceps* (94 Beobachter) | 238 | 1521 | native ×8 | Meer |
| 102 | *Diodon hystrix* (127 Beobachter) | 233 | 109 | native ×11 | Meer |

### Level 3 (50)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 103 | *Valenciennea strigata* | 233 | 468 | native ×9 | Meer |
| 104 | *Chromis atripectoralis* | 230 | 266 | native ×9 | Meer |
| 105 | *Abudefduf sordidus* | 228 | 88 | native ×10 | Brack/Meer |
| 107 | *Heniochus varius* | 225 | 675 | native ×5 | Meer |
| 108 | *Nemateleotris magnifica* | 223 | 652 | native ×11 | Meer |
| 109 | *Cirrhilabrus punctatus* | 219 | 699 | native ×2 | Meer |
| 110 | *Mulloidichthys vanicolensis* | 214 | 823 | native ×11 | Meer |
| 111 | *Amblyglyphidodon curacao* | 212 | 38 | native ×3 | Meer |
| 112 | *Parapercis xanthogramma* | 212 | 7 | native ×3 | Meer |
| 113 | *Thalassoma amblycephalum* | 212 | 1110 | native ×10 | Meer |
| 114 | *Oxycheilinus digramma* | 209 | 1703 | native ×5 | Brack/Meer |
| 115 | *Octopus cyanea* | 206 | 60 | native ×9 | Meer |
| 116 | *Acanthurus nigricans* | 205 | 6572 | native ×9 | Meer |
| 117 | *Acanthurus olivaceus* | 205 | 1168 | native ×8, ~~misidentification ×1~~ | Meer |
| 118 | *Synodus variegatus* | 205 | 331 | native ×9 | Meer |
| 119 | *Ostracion meleagris* | 204 | 390 | native ×10 | Meer |
| 120 | *Stegastes lacrymatus* | 204 | 3371 | native ×9, questionable ×1 | Meer |
| 121 | *Amblyglyphidodon aureus* | 203 | 52 | native ×3 | Meer |
| 122 | *Pomacentrus callainus* | 196 | 2312 | native ×2 | Meer |
| 123 | *Heniochus monoceros* | 195 | 371 | native ×10 | Meer |
| 124 | *Pomacanthus imperator* | 194 | 373 | native ×9 | Meer |
| 125 | *Lutjanus bohar* | 190 | 2500 | native ×11 | Süß/Brack/Meer |
| 126 | *Amblygobius phalaena* | 189 | 362 | native ×8 | Meer |
| 127 | *Hemigymnus melapterus* | 189 | 1007 | native ×4 | Meer |
| 128 | *Novaculichthys taeniourus* | 189 | 187 | native ×8 | Meer |
| 129 | *Pteropterus antennatus* | 188 | 169 | native ×9 | Meer |
| 130 | *Caesio caerulaurea* | 186 | 249 | native ×4 | Meer |
| 131 | *Chaetodon plebeius* | 186 | 393 | native ×2 | Meer |
| 132 | *Plectroglyphidodon dickii* | 186 | 3435 | native ×9 | Meer |
| 133 | *Naso brevirostris* | 185 | 407 | native ×11 | Meer |
| 134 | *Sufflamen bursa* | 185 | 1479 | native ×11 | Meer |
| 135 | *Siganus doliatus* | 181 | 362 | native ×2 | Meer |
| 136 | *Cheilio inermis* | 178 | 108 | native ×7 | Meer |
| 137 | *Halichoeres margaritaceus* | 178 | 883 | native ×10 | Meer |
| 138 | *Thalassoma lunare* | 177 | 750 | native ×2 | Meer |
| 139 | *Gymnothorax pictus* | 175 | 133 | native ×11 | Brack/Meer |
| 140 | *Pterois volitans* | 172 | 46 | native ×10 | Meer |
| 141 | *Acanthurus nigrofuscus* | 171 | 7297 | native ×10 | Meer |
| 142 | *Pycnochromis margaritifer* | 171 | 4215 | native ×8 | Meer |
| 143 | *Acanthurus nigricauda* | 170 | 549 | native ×10 | Brack/Meer |
| 144 | *Amblyglyphidodon orbicularis* | 167 | 24 | native ×3 | Meer |
| 145 | *Nebrius ferrugineus* | 167 | 13 | native ×11 | Meer |
| 146 | *Arothron hispidus* | 166 | 76 | native ×10 | Brack/Meer |
| 147 | *Chlorurus microrhinos* | 166 | 2039 | native ×11 | Meer |
| 148 | *Scolopsis trilineata* | 166 | 121 | native ×3 | Meer |
| 149 | *Echeneis naucrates* | 165 | 39 | native ×10 | Brack/Meer |
| 150 | *Lutjanus kasmira* | 165 | 1369 | native ×11 | Meer |
| 151 | *Parupeneus cyclostomus* | 165 | 1863 | native ×11 | Meer |
| 152 | *Cetoscarus ocellatus* | 164 | 331 | native ×10 | Meer |
| 154 | *Echidna nebulosa* | 163 | 96 | native ×10 | Meer |

## Grenzfälle

Je 10 Arten vor und nach jeder Level-Grenze, in der Reihenfolge, in der die Levels sie nehmen (Highlights ab Level 2 übersprungen).

### Level 1/2

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 31 | *Zebrasoma scopas* (181 Beobachter) | 506 | 4380 | native ×10 | Meer | 1 |
| 32 | *Labroides dimidiatus* (206 Beobachter) | 494 | 3167 | native ×10 | Meer | 1 |
| 33 | *Acanthurus lineatus* (192 Beobachter) | 485 | 2610 | native ×11 | Meer | 1 |
| 34 | *Mulloidichthys flavolineatus* (185 Beobachter) | 479 | 605 | native ×11 | Meer | 1 |
| 35 | *Pateobatis fai* (289 Beobachter) | 478 | 14 | native ×8 | Meer | 1 |
| 36 | *Chaetodon lunula* (207 Beobachter) | 476 | 1235 | native ×11 | Meer | 1 |
| 37 | *Stegastes nigricans* (165 Beobachter) | 457 | 739 | native ×9 | Meer | 1 |
| 38 | *Abudefduf septemfasciatus* (206 Beobachter) | 456 | 35 | native ×7 | Meer | 1 |
| 39 | *Pomacentrus pavo* (180 Beobachter) | 454 | 176 | native ×9 | Meer | 1 |
| 40 | *Pygoplites diacanthus* (185 Beobachter) | 454 | 1792 | native ×9 | Meer | 1 |
| | **Grenze** | | | | | |
| 41 | *Fistularia commersonii* (214 Beobachter) | 444 | 128 | native ×10 | Meer | 2 |
| 42 | *Gymnothorax javanicus* (227 Beobachter) | 443 | 96 | native ×10 | Meer | 2 |
| 43 | *Parupeneus multifasciatus* (187 Beobachter) | 434 | 4893 | native ×11 | Meer | 2 |
| 44 | *Chelonia mydas* (256 Beobachter) | 433 | 12 | native ×9 | Meer | 2 |
| 45 | *Epibulus insidiator* (158 Beobachter) | 424 | 1373 | native ×10 | Meer | 2 |
| 46 | *Ellochelon vaigiensis* (250 Beobachter) | 416 | 59 | native ×10 | Süß/Brack/Meer | 2 |
| 47 | *Caranx melampygus* (205 Beobachter) | 415 | 1028 | native ×10 | Brack/Meer | 2 |
| 48 | *Pseudanthias squamipinnis* (95 Beobachter) | 405 | 97 | native ×2 | Meer | 2 |
| 49 | *Chaetodon ornatissimus* (160 Beobachter) | 403 | 983 | native ×10 | Meer | 2 |
| 50 | *Paracirrhites arcatus* (155 Beobachter) | 391 | 3940 | native ×10 | Meer | 2 |

### Level 2/3

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 93 | *Centropyge bispinosa* (87 Beobachter) | 248 | 3016 | native ×8 | Meer | 2 |
| 94 | *Cheilinus trilobatus* (100 Beobachter) | 248 | 1214 | native ×10 | Brack/Meer | 2 |
| 95 | *Monotaxis heterodon* (108 Beobachter) | 248 | 309 | – | Meer | 2 |
| 96 | *Acanthurus pyroferus* (83 Beobachter) | 242 | 1035 | native ×11 | Meer | 2 |
| 97 | *Dascyllus flavicaudus* (91 Beobachter) | 242 | 151 | native ×6 | Meer | 2 |
| 98 | *Lutjanus gibbus* (124 Beobachter) | 241 | 1203 | native ×10 | Meer | 2 |
| 99 | *Eretmochelys imbricata* (160 Beobachter) | 240 | 11 | native ×7 | Brack/Meer | 2 |
| 100 | *Melichthys vidua* (116 Beobachter) | 240 | 3930 | native ×10 | Meer | 2 |
| 101 | *Scarus oviceps* (94 Beobachter) | 238 | 1521 | native ×8 | Meer | 2 |
| 102 | *Diodon hystrix* (127 Beobachter) | 233 | 109 | native ×11 | Meer | 2 |
| | **Grenze** | | | | | |
| 103 | *Valenciennea strigata* | 233 | 468 | native ×9 | Meer | 3 |
| 104 | *Chromis atripectoralis* | 230 | 266 | native ×9 | Meer | 3 |
| 105 | *Abudefduf sordidus* | 228 | 88 | native ×10 | Brack/Meer | 3 |
| 107 | *Heniochus varius* | 225 | 675 | native ×5 | Meer | 3 |
| 108 | *Nemateleotris magnifica* | 223 | 652 | native ×11 | Meer | 3 |
| 109 | *Cirrhilabrus punctatus* | 219 | 699 | native ×2 | Meer | 3 |
| 110 | *Mulloidichthys vanicolensis* | 214 | 823 | native ×11 | Meer | 3 |
| 111 | *Amblyglyphidodon curacao* | 212 | 38 | native ×3 | Meer | 3 |
| 112 | *Parapercis xanthogramma* | 212 | 7 | native ×3 | Meer | 3 |
| 113 | *Thalassoma amblycephalum* | 212 | 1110 | native ×10 | Meer | 3 |

### Level 3/nicht im Deck

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 144 | *Amblyglyphidodon orbicularis* | 167 | 24 | native ×3 | Meer | 3 |
| 145 | *Nebrius ferrugineus* | 167 | 13 | native ×11 | Meer | 3 |
| 146 | *Arothron hispidus* | 166 | 76 | native ×10 | Brack/Meer | 3 |
| 147 | *Chlorurus microrhinos* | 166 | 2039 | native ×11 | Meer | 3 |
| 148 | *Scolopsis trilineata* | 166 | 121 | native ×3 | Meer | 3 |
| 149 | *Echeneis naucrates* | 165 | 39 | native ×10 | Brack/Meer | 3 |
| 150 | *Lutjanus kasmira* | 165 | 1369 | native ×11 | Meer | 3 |
| 151 | *Parupeneus cyclostomus* | 165 | 1863 | native ×11 | Meer | 3 |
| 152 | *Cetoscarus ocellatus* | 164 | 331 | native ×10 | Meer | 3 |
| 154 | *Echidna nebulosa* | 163 | 96 | native ×10 | Meer | 3 |
| | **Grenze** | | | | | |
| 155 | *Odonus niger* | 163 | 252 | native ×9 | Meer | – |
| 157 | *Plectorhinchus vittatus* | 162 | 166 | native ×3 | Meer | – |
| 158 | *Chaetodon mertensii* | 158 | 1037 | native ×10 | Meer | – |
| 159 | *Thalassoma quinquevittatum* | 157 | 5620 | native ×8 | Meer | – |
| 160 | *Sufflamen chrysopterum* | 154 | 976 | native ×4 | Meer | – |
| 161 | *Naso vlamingii* | 153 | 468 | native ×10 | Meer | – |
| 162 | *Acanthurus xanthopterus* | 152 | 209 | native ×11 | Meer | – |
| 163 | *Chaetodon melannotus* | 149 | 558 | native ×4 | Meer | – |
| 164 | *Labroides bicolor* | 149 | 933 | native ×9 | Meer | – |
| 165 | *Naso unicornis* | 149 | 725 | native ×10 | Meer | – |

## Abgleich mit Führern

Das Rezept nennt keinen Führer.
## Änderungen gegenüber dem bestehenden Deck

- neu: 40: *Acropora gemmifera*, *Acropora millepora*, *Archaster typicus*, *Astrea curta*, *Cantharellus jebbi*, *Caulastraea furcata*, *Ctenactis albitentaculata*, *Dardanus lagopodes*, *Duncanopsammia peltata*, *Echinomorpha nishihirai*, *Echinophyllia aspera*, *Echinopora lamellosa*, *Echinothrix calamaris*, *Euphyllia cristata*, *Fromia indica*, *Fungia fungites*, *Galaxea fascicularis*, *Gardineroseris planulata*, *Hydnophora exesa*, *Hydnophora rigida*, *Leptoria phrygia*, *Lobactis scutaria*, *Merulina ampliata*, *Merulina scabricula*, *Monetaria annulus*, *Mycedium elephantotus*, *Oxypora lacera*, *Pachyseris speciosa*, *Pavona cactus*, *Pavona varians*, *Pectinia paeonia*, *Plerogyra sinuosa*, *Pocillopora acuta*, *Pocillopora damicornis*, *Pocillopora meandrina*, *Polyphyllia talpina*, *Porites cylindrica*, *Porites lobata*, *Tubastraea micranthus*, *Turbinaria reniformis*
- entfallen: 0

## Subdeck `corals` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 179 Taxa (Seiten: 1)
- OBIS: 504 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 134
  - zu wenige Nachweise: 134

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
- Arten ohne Volksnamen `de` in der Referenz-DB: 34/40 (85 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 3/40 (8 %)
- Familien ohne Volksnamen `de`: 13/13 (100 %): *Acroporidae*, *Agariciidae*, *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Merulinidae*, *Oculinidae*, *Pectiniidae*, *Plerogyridae*, *Pocilloporidae*, *Poritidae*
- Familien ohne Volksnamen `en`: 13/13 (100 %): *Acroporidae*, *Agariciidae*, *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Merulinidae*, *Oculinidae*, *Pectiniidae*, *Plerogyridae*, *Pocilloporidae*, *Poritidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „Großpolypige Steinkoralle“: *Mycedium elephantotus*, *Hydnophora rigida*
- gleicher Volksname `en` „Spine coral“: *Hydnophora rigida*, *Hydnophora exesa*
- gleicher Volksname `en` „Stony coral“: *Leptoria phrygia*, *Astrea curta*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Diploastrea heliopora* | 172 | 100 | – | Meer | Hexacorallia |
| 2 | *Pocillopora grandis* | 165 | 1035 | native ×4 | Meer | Hexacorallia |
| 3 | *Herpolitha limax* | 158 | 33 | native ×2 | Meer | Hexacorallia |
| 4 | *Porites rus* | 123 | 2642 | native ×6 | Meer | Hexacorallia |
| 5 | *Pocillopora verrucosa* | 101 | 328 | native ×5 | Meer | Hexacorallia |
| 6 | *Leptoria phrygia* | 94 | 42 | – | Meer | Hexacorallia |
| 7 | *Tubastraea micranthus* | 77 | 2 | – | Meer | Hexacorallia |
| 8 | *Pocillopora damicornis* | 74 | 87 | native ×3 | Meer | Hexacorallia |
| 9 | *Fungia fungites* | 68 | 35 | native ×4 | Meer | Hexacorallia |
| 10 | *Plerogyra sinuosa* | 68 | – | native ×4 | Meer | Hexacorallia |
| 11 | *Astrea curta* | 67 | 2025 | native ×5 | Meer | Hexacorallia |
| 12 | *Galaxea fascicularis* | 65 | 1553 | native ×3 | Meer | Hexacorallia |
| 13 | *Pocillopora meandrina* | 59 | 2105 | native ×3 | Meer | Hexacorallia |
| 14 | *Echinomorpha nishihirai* | 57 | 8 | native ×1 | Meer | Hexacorallia |
| 15 | *Pavona varians* | 56 | 1599 | native ×6 | Meer | Hexacorallia |
| 16 | *Acropora gemmifera* | 52 | 142 | native ×7 | Meer | Hexacorallia |
| 17 | *Porites cylindrica* | 49 | 73 | – | Meer | Hexacorallia |
| 18 | *Merulina scabricula* | 48 | 15 | native ×1 | Meer | Hexacorallia |
| 19 | *Pavona cactus* | 48 | 18 | native ×4 | Meer | Hexacorallia |
| 20 | *Cantharellus jebbi* | 47 | 1 | – | Meer | Hexacorallia |
| 21 | *Duncanopsammia peltata* | 46 | 15 | – | Meer | Hexacorallia |
| 22 | *Lobactis scutaria* | 45 | 251 | native ×2 | Meer | Hexacorallia |
| 23 | *Caulastraea furcata* | 41 | 8 | native ×4 | Meer | Hexacorallia |
| 24 | *Mycedium elephantotus* | 40 | 22 | – | Meer | Hexacorallia |
| 25 | *Hydnophora rigida* | 35 | 15 | native ×1 | Meer | Hexacorallia |
| 26 | *Merulina ampliata* | 35 | 59 | native ×3 | Meer | Hexacorallia |
| 27 | *Euphyllia cristata* | 33 | 1 | native ×2 | Meer | Hexacorallia |
| 28 | *Polyphyllia talpina* | 33 | 9 | native ×2 | Meer | Hexacorallia |
| 29 | *Oxypora lacera* | 32 | 11 | – | Meer | Hexacorallia |
| 30 | *Echinopora lamellosa* | 29 | 244 | – | Meer | Hexacorallia |
| 31 | *Ctenactis albitentaculata* | 28 | 6 | – | Meer | Hexacorallia |
| 32 | *Turbinaria reniformis* | 26 | 51 | – | Meer | Hexacorallia |
| 33 | *Pocillopora acuta* | 25 | 32 | – | Meer | Hexacorallia |
| 34 | *Pectinia paeonia* | 24 | 3 | – | Meer | Hexacorallia |
| 35 | *Hydnophora exesa* | 22 | 130 | – | Meer | Hexacorallia |
| 36 | *Acropora millepora* | 21 | 85 | native ×4 | Meer | Hexacorallia |
| 37 | *Echinophyllia aspera* | 21 | 14 | – | Meer | Hexacorallia |
| 38 | *Gardineroseris planulata* | 21 | 15 | native ×5 | Meer | Hexacorallia |
| 39 | *Pachyseris speciosa* | 21 | 14 | native ×6 | Meer | Hexacorallia |
| 40 | *Porites lobata* | 21 | 466 | native ×4 | Meer | Hexacorallia |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 31 | *Ctenactis albitentaculata* | 28 | 6 | – | Meer | Hexacorallia | ja |
| 32 | *Turbinaria reniformis* | 26 | 51 | – | Meer | Hexacorallia | ja |
| 33 | *Pocillopora acuta* | 25 | 32 | – | Meer | Hexacorallia | ja |
| 34 | *Pectinia paeonia* | 24 | 3 | – | Meer | Hexacorallia | ja |
| 35 | *Hydnophora exesa* | 22 | 130 | – | Meer | Hexacorallia | ja |
| 36 | *Acropora millepora* | 21 | 85 | native ×4 | Meer | Hexacorallia | ja |
| 37 | *Echinophyllia aspera* | 21 | 14 | – | Meer | Hexacorallia | ja |
| 38 | *Gardineroseris planulata* | 21 | 15 | native ×5 | Meer | Hexacorallia | ja |
| 39 | *Pachyseris speciosa* | 21 | 14 | native ×6 | Meer | Hexacorallia | ja |
| 40 | *Porites lobata* | 21 | 466 | native ×4 | Meer | Hexacorallia | ja |
| | **Grenze** | | | | | | |
| 41 | *Leptastrea purpurea* | 20 | 1060 | – | Meer | ? | nein |
| 42 | *Millepora tenera* | 20 | 2 | – | Meer | ? | nein |
| 43 | *Pavona maldivensis* | 20 | 84 | native ×5 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>2 Namen</summary>

*Plesiastrea peroni* (8), *Acropora uogi* (3)

</details>

## Subdeck `invertebrates` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 1494 Taxa (Seiten: 3)
- OBIS: 6894 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 731
  - zu wenige Nachweise: 659
  - schon in einem anderen Subdeck: 40
  - kein Meeresfisch: 19
  - von Hand ausgeschlossen: 12
  - nur tiefer als die Tauchgrenze: 1

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Coenobita rugosus* | 643 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Cardisoma carnifex* | 545 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Grapsus tenuicrustatus* | 416 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Coenobita perlatus* | 316 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Nerita plicata* | 180 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Grapsus albolineatus* | 160 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Birgus latro* | 153 | Der Palmendieb ist ein Landkrebs und geht nur zur Eiablage ans Meer. |
| *Coenobita brevimanus* | 121 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Geograpsus crinipes* | 118 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Austruca citrus* | 115 | Winkerkrabbe des Schlickwatts, lebt bei Ebbe an Land. |
| *Eriphia sebana* | 90 | Felsenkrabbe der Gezeitenzone, sitzt bei Ebbe in Felsspalten über dem Wasser. |
| *Monetaria caputserpentis* | 76 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 10 von 11 Beobachtungen mit Angabe „tot“). |

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Odontodactylus scyllarus* | Der Pfauenfangschreckenkrebs schlägt mit seinen Keulen so schnell zu, dass Wasser verdampft; Taucher suchen ihn gezielt. | 124 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |
| *Charonia tritonis* | Das Tritonshorn frisst Dornenkronen-Seesterne und ist selten geworden, weil seine Schale begehrt ist. | 158 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |
| *Hexabranchus sanguineus* | Die Spanische Tänzerin ist die größte Nacktschnecke des Riffs und schwimmt bei Nacht mit wehendem Mantel. | 277 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 40/40 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 19/40 (48 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 2/40 (5 %)
- Familien ohne Volksnamen `de`: 28/28 (100 %): *Acanthasteridae*, *Actiniidae*, *Archasteridae*, *Cardiidae*, *Chromodorididae*, *Comatulidae*, *Conidae*, *Cypraeidae*, *Diadematidae*, *Diogenidae*, *Echinometridae*, *Facelinidae*, *Goniasteridae*, *Hexabranchidae*, *Holothuriidae*, *Odontodactylidae*, *Ophidiasteridae*, *Ophiocomidae*, *Oreasteridae*, *Palinuridae*, *Phyllidiidae*, *Ranellidae*, *Stenopodidae*, *Stichopodidae*, *Strombidae*, *Synaptidae*, *Tegulidae*, *Toxopneustidae*
- Familien ohne Volksnamen `en`: 17/28 (61 %): *Actiniidae*, *Archasteridae*, *Chromodorididae*, *Comatulidae*, *Diadematidae*, *Echinometridae*, *Facelinidae*, *Goniasteridae*, *Hexabranchidae*, *Ophidiasteridae*, *Ophiocomidae*, *Oreasteridae*, *Phyllidiidae*, *Stichopodidae*, *Synaptidae*, *Tegulidae*, *Toxopneustidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

Keine.

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Tridacna maxima* | 1076 | 1741 | native ×10 | Brack/Meer | Bivalvia |
| 2 | *Linckia laevigata* | 830 | 958 | native ×6 | Meer | Asteroidea |
| 3 | *Bohadschia argus* | 533 | 537 | native ×9 | Meer | Holothuroidea |
| 4 | *Echinometra mathaei* | 429 | 1949 | native ×4 | Meer | Echinoidea |
| 5 | *Culcita novaeguineae* | 399 | 374 | native ×1 | Meer | Asteroidea |
| 6 | *Acanthaster solaris* | 380 | 119 | native ×6 | Meer | Asteroidea |
| 7 | *Chromodoris lochi* | 349 | 33 | native ×4 | Meer | Gastropoda |
| 8 | *Holothuria atra* | 339 | 1817 | native ×9 | Meer | Holothuroidea |
| 9 | *Synapta maculata* | 298 | 20 | – | Meer | Holothuroidea |
| 10 | *Tridacna squamosa* | 269 | 96 | native ×10 | Meer | Bivalvia |
| 11 | *Pearsonothuria graeffei* | 213 | 51 | native ×2 | Meer | Holothuroidea |
| 12 | *Stichopus chloronotus* | 197 | 924 | native ×7 | Meer | Holothuroidea |
| 13 | *Holothuria leucospilota* | 196 | 292 | native ×8 | Meer | Holothuroidea |
| 14 | *Cypraea tigris* | 172 | 264 | native ×7 | Meer | Gastropoda |
| 15 | *Linckia multifora* | 161 | 201 | native ×5 | Meer | Asteroidea |
| 16 | *Tripneustes gratilla* | 144 | 291 | native ×8 | Meer | Echinoidea |
| 17 | *Rochia nilotica* | 138 | 863 | introduced ×10 | Meer | Gastropoda |
| 18 | *Thelenota ananas* | 135 | 169 | native ×8 | Meer | Holothuroidea |
| 19 | *Monetaria moneta* | 129 | 258 | native ×5 | Meer | Gastropoda |
| 20 | *Stenopus hispidus* | 125 | 48 | native ×3 | Meer | Malacostraca |
| 21 | *Pteraeolidia semperi* | 123 | 19 | native ×2 | Meer | Gastropoda |
| 22 | *Ophiocoma scolopendrina* | 116 | 76 | native ×1 | Meer | Ophiuroidea |
| 23 | *Phyllidia ocellata* | 115 | 18 | native ×1 | Meer | Gastropoda |
| 24 | *Panulirus versicolor* | 114 | 11 | native ×5 | Meer | Malacostraca |
| 25 | *Tridacna noae* | 111 | – | native ×3 | Meer | Bivalvia |
| 26 | *Entacmaea quadricolor* | 109 | 19 | – | Meer | Hexacorallia |
| 27 | *Lambis truncata* | 107 | 86 | native ×10 | Meer | Gastropoda |
| 28 | *Conus ebraeus* | 105 | 167 | native ×9 | Meer | Gastropoda |
| 29 | *Anneissia bennetti* | 101 | 4 | native ×1 | Meer | Crinoidea |
| 30 | *Dardanus megistos* | 100 | 20 | native ×5 | Meer | Malacostraca |
| 31 | *Monetaria obvelata* | 100 | 59 | – | Meer | Gastropoda |
| 32 | *Calcinus latens* | 98 | 47 | native ×4 | Meer | Malacostraca |
| 33 | *Echinothrix calamaris* | 89 | 204 | native ×3 | Meer | Echinoidea |
| 34 | *Dardanus lagopodes* | 88 | 116 | native ×4 | Meer | Malacostraca |
| 35 | *Archaster typicus* | 87 | 98 | native ×2 | Meer | Asteroidea |
| 36 | *Monetaria annulus* | 86 | 264 | native ×5 | Meer | Gastropoda |
| 37 | *Fromia indica* | 85 | 20 | native ×1 | Meer | Asteroidea |
| 124 | *Odontodactylus scyllarus* (Highlight; 25 Beobachter) | 26 | 1 | native ×2 | Meer | Malacostraca |
| 158 | *Charonia tritonis* (Highlight; 20 Beobachter) | 20 | 23 | native ×4 | Meer | Gastropoda |
| 277 | *Hexabranchus sanguineus* (Highlight; 8 Beobachter) | 10 | 14 | native ×5 | Meer | Gastropoda |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 28 | *Conus ebraeus* | 105 | 167 | native ×9 | Meer | Gastropoda | ja |
| 29 | *Anneissia bennetti* | 101 | 4 | native ×1 | Meer | Crinoidea | ja |
| 30 | *Dardanus megistos* | 100 | 20 | native ×5 | Meer | Malacostraca | ja |
| 31 | *Monetaria obvelata* | 100 | 59 | – | Meer | Gastropoda | ja |
| 32 | *Calcinus latens* | 98 | 47 | native ×4 | Meer | Malacostraca | ja |
| 33 | *Echinothrix calamaris* | 89 | 204 | native ×3 | Meer | Echinoidea | ja |
| 34 | *Dardanus lagopodes* | 88 | 116 | native ×4 | Meer | Malacostraca | ja |
| 35 | *Archaster typicus* | 87 | 98 | native ×2 | Meer | Asteroidea | ja |
| 36 | *Monetaria annulus* | 86 | 264 | native ×5 | Meer | Gastropoda | ja |
| 37 | *Fromia indica* | 85 | 20 | native ×1 | Meer | Asteroidea | ja |
| | **Grenze** | | | | | | |
| 38 | *Pedum spondyloideum* | 85 | 2 | native ×3 | Meer | ? | nein |
| 39 | *Conus pulicarius* | 81 | 144 | native ×3 | Meer | ? | nein |
| 40 | *Holothuria edulis* | 80 | 189 | native ×8 | Meer | ? | nein |
| 41 | *Calcinus laevimanus* | 77 | 33 | native ×4 | Meer | ? | nein |
| 42 | *Dardanus scutellatus* | 77 | 9 | native ×5 | Meer | ? | nein |
| 43 | *Holothuria hilla* | 75 | – | – | Meer | ? | nein |
| 44 | *Actinopyga varians* | 69 | 26 | native ×3 | Meer | ? | nein |
| 45 | *Thelenota anax* | 67 | 15 | native ×6 | Meer | ? | nein |
| 46 | *Leucetta chagosensis* | 66 | 19 | native ×6 | Meer | ? | nein |
| 47 | *Trapezia rufopunctata* | 66 | 37 | native ×3 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>252 Namen</summary>

*Lissachatina fulica* (214), *Radianthus magnifica* (208), *Coenobita carnescens* (177), *Paraleptuca crassipes* (138), *Coenobita spinosus* (123), *Ancylocaris brevicarpalis* (79), *Quantula striata* (68), *Gelasimus tetragonon* (57), *Ocypode urvillii* (51), *Discosoma nummiforme* (46), *Zenopontonia soror* (43), *Maculastrombus mutabilis* (38), *Gelasimus excisa* (34), *Bradybaena similaris* (30), *Coryphellina exoptata* (30), *Laevicaulis alte* (28), *Euglandina rosea* (27), *Radianthus crispa* (27), *Ricordea yuma* (26), *Sesarmops atrorubens* (26), *Ovachlamys fulgens* (24), *Doriprismatica sibogae* (23), *Stephanogorgia wainwrighti* (23), *Pseudobiceros gloriosus* (21), *Crella erecta* (20), *Cubaris murina* (19), *Shinobium trapezoideum* (19), *Amphimedon paraviridis* (17), *Dardanus sanguinolentus* (15), *Elasmias apertum* (15), *Hexabranchus lacer* (15), *Partula taeniata* (15), *Platyzoanthus mussoides* (15), *Thranita coeruleipes* (15), *Atyoida tahitensis* (14), *Lysiosquilla sulcata* (14), *Samla bicolor* (14), *Subulina octona* (14), *Parmella planata* (13), *Lamarcka ventricosa* (12), *Tuerkayana hirtipes* (12), *Amplexidiscus fenestrafer* (11), *Arestorides argus* (11), *Circulium rotundatum* (11), *Samla bilas* (11), *Toxopneustes maculatus* (11), *Tuerkayana latens* (11), *Paracorynactis hoplites* (10), *Sistrum ricinus* (10), *Semperula wallacei* (9), *Caridina tupaia* (8), *Clithon spinosum* (8), *Eua zebrina* (8), *Goniosupradens erythrodactylus* (8), *Plesiastrea peroni* (8), *Arakawania granulata* (7), *Cliona caesia* (7), *Floriprotis sabiuraensis* (7), *Tuerkayana rotundum* (7), *Conus boutetorum* (6), *Naria helvola* (6), *Naria labrolineata* (6), *Nymphozoon orsaki* (6), *Partula hyalina* (6), *Pseudobiceros splendidus* (6), *Thranita crenata* (6), *Tubuca coarctata* (6), *Turrilatirus turritus* (6), *Conus vitilevuensis* (5), *Filifusus filamentosus* (5), *Oliva lecoquiana* (5), *Partula clara* (5), *Physalia megalista* (5), *Pseudoceros paralaticlavus* (5), *Septaria tahitiana* (5), *Amphimedon queenslandica* (4), *Aurelia vitiana* (4), *Batissa tenebrosa* (4), *Galathea aequata* (4), *Isarachnanthus bandanensis* (4), *Maritigrella eschara* (4), *Meridiastra rapa* (4), *Radianthus doreensis* (4), *Samoana attenuata* (4), *Sarasinula plebeia* (4), *Terestrombus fragilis* (4), *Thranita prymna* (4), *Acropora uogi* (3), *Amphimedon sulcata* (3), *Bistolida hirundo* (3), *Clathria mima* (3), *Coneuplecta calculosa* (3), *Conus conco* (3), *Cornu aspersum* (3), *Edwardsianthus pudicus* (3), *Elysia stylifera* (3), *Gafrarium harteae* (3), *Lysiosquilla lisa* (3), *Pseudobiceros hymanae* (3), *Pseudoceros imitatus* (3), *Ricinella rubusidaeus* (3), *Scandarma gracilipes* (3), *Sesarmops angustifrons* (3), *Siphonaria plicata* (3), *Tetralia brengelae* (3), *Thranita pseudopelsarti* (3), *Zoanthus kuroshio* (3), *Alpheus rubromaculatus* (2), *Aphanoconia fulgora* (2), *Arakawania marginalba* (2), *Carupa ohashii* (2), *Cellana orientalis* (2), *Cerberilla annulata* (2), *Conus taitensis* (2), *Diastole conula* (2), *Dulcerana granularis* (2), *Edwardsianthus gilbertensis* (2), *Elasmias peaseanum* (2), *Goniosupradens obtusifrons* (2), *Latona bicolor* (2), *Launsina rubropurpurata* (2), *Liardetia normalis* (2), *Limenandra rosanae* (2), *Maritigrella virgulata* (2), *Naria poraria* (2), *Nebularia acuminata* (2), *Nerita ocellata* (2), *Nodolatirus nodatus* (2), *Ochetoclava gemmata* (2), *Oliva efasciata* (2), *Oxynoe jordani* (2), *Pacificella variabilis* (2), *Paropeas achatinaceum* (2), *Partula tohiveana* (2), *Phyllidiella hageni* (2), *Pleurolidia juliae* (2), *Portunus hawaiiensis* (2), *Ptilocaulis spiculifer* (2), *Ransoniella punctata* (2), *Samoana conica* (2), *Septaria livida* (2), *Taxella longicornis* (2), *Venezillo parvus* (2), *Acanthozoon fuscobulbosum* (1), *Allopeas gracile* (1), *Angustassiminea nitida* (1), *Anteaeolidiella cacaotica* (1), *Anthopleura buddemeieri* (1), *Ardeadoris carlsoni* (1), *Assiminea parvula* (1), *Asterophilia culcitae* (1), *Atagema scabriuscula* (1), *Baeolidia moebii* (1), *Breviturma dentata* (1), *Bulaceros porcellanus* (1), *Caecopilumnus loculatus* (1), *Callistocharis fulguratus* (1), *Caridina marquesensis* (1), *Cellana vitiensis* (1), *Cheilea* (1), *Cherusius triunguiculatus* (1), *Clithon recluzianum* (1), *Corticium niger* (1), *Coryphellina delicata* (1), *Costasiella usagi* (1), *Crambe crambe* (1), *Cyclomorpha flava* (1), *Cyerce blackburnae* (1), *Diloma samoaense* (1), *Eupatagus rubellus* (1), *Euplacostylus koroensis* (1), *Furtipodia gemma* (1), *Gaillardiellus rueppellii* (1), *Gastrocopta servilis* (1), *Gelastocaris paronai* (1), *Goniosupradens hawaiensis* (1), *Gulella bicolor* (1), *Haliclona acoroides* (1), *Haliclona osiris* (1), *Hiatodoris fellowsi* (1), *Hypselodoris melanesica* (1), *Lamellidea peponum* (1), *Leporicypraea geographica* (1), *Leptinaria unilamellata* (1), *Leucosia tetraodon* (1), *Libystes villosus* (1), *Ligia* (1), *Limenandra fusiformis* (1), *Lucilina nigropunctata* (1), *Macromedaeus demani* (1), *Martadoris amakusana* (1), *Melicerona listeri* (1), *Merguia oligodon* (1), *Ministrombus minimus* (1), *Mycale humilis* (1), *Mytilaster solisianus* (1), *Naria miliaris* (1), *Nebularia fastigium* (1), *Nebularia ferruginea* (1), *Nebularia incompta* (1), *Nebularia nebulosa* (1), *Neosabellaria vitiensis* (1), *Nerita erythrostoma* (1), *Neritina canalis* (1), *Oliva fijiana* (1), *Orobophana pacifica* (1), *Palaemonella colemani* (1), *Palmadusta humphreyii* (1), *Paradoris liturata* (1), *Parasesarma lividum* (1), *Parasphaerasclera grayi* (1), *Partula cytherea* (1), *Partula otaheitana* (1), *Partula suturalis* (1), *Patelloida garrettii* (1), *Phanerophthalmus albotriangulatus* (1), *Phyllodesmium undulatum* (1), *Physalia mikazuki* (1), *Prosuberites conulosus* (1), *Pseudobiceros damawan* (1), *Pseudoceros confusus* (1), *Pseudoceros goslineri* (1), *Pseudoceros imperatus* (1), *Pseudoceros scintillatus* (1), *Pseudonebularia cucumerina* (1), *Pseudonebularia rubritincta* (1), *Pylopaguropsis speciosa* (1), *Quasimitra cardinalis* (1), *Quasimitra nubila* (1), *Rhodactis bryoides* (1), *Sagaminopteron pohnpei* (1), *Samla riwo* (1), *Samoana abbreviata* (1), *Samoana diaphana* (1), *Sclerophytum flexibilis* (1), *Scopalina hapalia* (1), *Septaria sanguisuga* (1), *Siphonaria namukaensis* (1), *Siphonaria tagaqaensis* (1), *Siphonaria vudaensis* (1), *Spherillo marquesarum* (1), *Strigatella colombelliformis* (1), *Strigatella imperialis* (1), *Terebra grimwoodi* (1), *Thranita cerasma* (1), *Tomoberthella martensi* (1), *Tomostele musaecola* (1), *Trapezia cheni* (1), *Trapezionida olivarae* (1), *Trichopagurus macrochela* (1), *Xeroplexa intersecta* (1), *Zachrysia provisoria* (1)

</details>

## Nicht aufgelöste Namen der Reihenfolge-Quelle

Die Referenz-DB der App kennt diese Namen nicht; die App fände sie auch nicht.

| Name | iNat |
|---|---|
| *Dascyllus emamo* | 409 |
| *Pomacentrus maafu* | 361 |
| *Priacanthus starnesi* | 2 |
| *Cylix* | 1 |
| *Eviota atrinasa* | 1 |
| *Eviotops bilunulus* | 1 |
| *Eviotops pseudozebrinus* | 1 |
