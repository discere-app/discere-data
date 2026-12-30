# Bericht: Karibik & tropischer Westatlantik (`recipes/caribbean.json`)

Erzeugt von `scripts/build_deck.py`. Daten bestimmen die Reihenfolge, Verbreitungsdaten und Führer bestätigen das Vorkommen, die Highlights sind von Hand gewählt.

- Referenz-DB: v3 (FishBase v26.06, SeaLifeBase v26.06)
- Salz/Süß: FishBase/SeaLifeBase v25.04 (species.parquet)
- iNaturalist: 1456 Taxa (Seiten: 3)
- OBIS: 2963 Arten mit Nachweisen außer iNaturalist
- Bild: https://upload.wikimedia.org/wikipedia/commons/thumb/d/d4/Snorkeling_Bari_Reef%2C_Bonaire_%2812840799335%29.jpg/330px-Snorkeling_Bari_Reef%2C_Bonaire_%2812840799335%29.jpg — SNORKELINGDIVES.COM, CC BY 2.0, https://commons.wikimedia.org/wiki/File:Snorkeling_Bari_Reef,_Bonaire_(12840799335).jpg

## Gebiete

- iNaturalist: Monroe County, US, FL (1828), Miami-Dade County, US, FL (2345), Broward County, FL, US (1798), Palm Beach County, FL, US (1754), Quintana Roo, MX (7426), Belize (6953), Izabal, GT (10674), Cortés, HN (10725), Atlántida, HN (10720), Colón, HN (10722), Gracias a Dios, HN (13033), Islas de la Bahía, HN (10730), Atlántico Norte, NI (13143), Atlántico Sur, NI (13144), Limón, CR (12776), Bocas del Toro, PA (11521), Colón, PA (13153), Kuna Yala, PA (11525), San Andrés y Providencia, CO (12741), La Guajira, CO (13365), Magdalena, CO (8170), Atlántico, CO (12747), Bolívar, CO (12748), Sucre, CO (12743), Córdoba, CO (12732), Venezuela (1303), Bahamas (7313), Turks and Caicos Islands (7315), Cuba (6944), Cayman Islands (7488), Jamaica (8748), Haiti (7526), Dominican Republic (6931), Puerto Rico (6848), United States Virgin Islands (10319), British Virgin Islands (10318), Anguilla (10281), Saint-Martin (51360), Sint Maarten (10411), Saint-Barthélemy (51356), Antigua and Barbuda (10283), Saint Kitts and Nevis (10297), Montserrat (10304), Guadeloupe (8177), Dominica (9184), Martinique (10305), Saint Lucia (10300), Saint Vincent and the Grenadines (10317), Grenada (9992), Barbados (10285), Trinidad and Tobago (7375), Aruba (8359), Curaçao (10408), Bonaire, Sint Eustatius and Saba (8360), Bermuda (8638)
- OBIS: Florida-Straße, Bahamas, Große Antillen und Yucatán, Karibisches Meer südlich 17,5° N, ohne Pazifikküste, Bermuda
- FishBase/SeaLifeBase-Verbreitung: 028, 044, 052, 084, 092, 136, 192, 212, 214, 308, 312, 332, 388, 474, 500, 531, 533, 534, 535, 630, 652, 659, 660, 662, 663, 670, 780, 796, 850, 862, 840:US-FL, 060

## Übersicht

- Arten der Reihenfolge-Quelle, aufgelöst: 1428; nicht aufgelöst: 21
- ausgeschlossen: 830
  - kein Meeresfisch: 460
  - zu wenige Nachweise: 317
  - zu klein: 39
  - nur tiefer als die Tauchgrenze: 11
  - von Hand ausgeschlossen: 3
- Kandidaten nach den Filtern: 598
- Deck: 157 Arten (Level 1: 47, Level 2: 60, Level 3: 50); Umfang laut Rezept 40/60/50 plus Highlights
- Highlights: 7 im Deck, 0 verworfen

## Zu entscheiden

Keine Warnungen.

## Verworfene Highlights

Keine.

## iNaturalist-Namen zugeordnet

Laut `recipes/inat_names.json`: iNaturalist nennt die Art anders als die Referenz-DB; die Zählung kommt zu der der Referenz-DB-Art.

| iNaturalist | Referenz-DB | iNat | Art | Beleg |
|---|---|---|---|---|
| *Neoniphon vexillarius* | *Neoniphon vexillarium* | 635 | Umbenennung | https://www.inaturalist.org/taxon_changes/161493 |
| *Neoniphon coruscus* | *Neoniphon coruscum* | 99 | Umbenennung | https://www.inaturalist.org/taxon_changes/161494 |
| *Pinnoctopus macropus* | *Callistoctopus macropus* | 29 | Umbenennung | https://www.inaturalist.org/taxon_changes/172613 |
| *Rhonciscus approximans* | *Rhonciscus pauco* | 7 | Umbenennung | https://www.inaturalist.org/taxon_changes/152389 |
| *Sphoeroides psittacus* | *Colomesus psittacus* | 6 | Umbenennung | https://www.inaturalist.org/taxon_changes/134193 |

## Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Poecilia latipinna* | 658 | Kärpfling der Kanäle, Mangroven und Brackwasserlagunen, keine Begegnung am Riff. |
| *Dajaus monticola* | 640 | Flussfisch, kommt nur zum Laichen in Flussmündungen. |
| *Lophogobius cyprinoides* | 356 | Grundel der Mangroven und Brackwasserlagunen, keine Begegnung am Riff. |

## Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Rhincodon typus* | Der Walhai, größter Fisch der Welt, zieht im Frühsommer vor Isla Mujeres und Utila vorbei. | 253 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Mobula yarae* | Der Atlantische Manta ist selten, aber eine der Begegnungen, auf die Taucher hoffen. | 352 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Sphyrna mokarran* | Der Große Hammerhai ist der Großhai, den Taucher auf den Bahamas (Bimini) gezielt suchen. | 244 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Hippocampus reidi* | Das Langschnauzen-Seepferdchen ist die Seepferdchen-Art, die man in der Karibik am ehesten findet. | 62 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Antennarius multiocellatus* | Der Langstachel-Anglerfisch ist ein Meister der Tarnung und ein Ziel jedes Makrotauchgangs. | 182 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Eques punctatus* (Rezept: *Equetus punctatus*) | Der Gefleckte Umberfisch mit seinen langen Flossen gehört zu den Ikonen des karibischen Riffs. | 74 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Opistognathus aurifrons* | Der Gelbkopf-Kieferfisch brütet die Eier im Maul aus und ist an jedem Sandgrund zu beobachten. | 129 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |

## Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 157/157 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 99/157 (63 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/157 (0 %)
- Familien ohne Volksnamen `de`: 9/62 (15 %): *Aetobatidae*, *Cheloniidae*, *Dermochelyidae*, *Epinephelidae*, *Grammistidae*, *Loliginidae*, *Mobulidae*, *Octopodidae*, *Urotrygonidae*
- Familien ohne Volksnamen `en`: 0/62 (0 %)

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „Frauenfisch“: *Megalops atlanticus*, *Albula vulpes*
- gleicher Volksname `de` „Schnapper“: *Lutjanus apodus*, *Lutjanus analis*, *Lutjanus mahogoni*, *Lutjanus synagris*, *Lutjanus jocu*

## Deck

Spalten: Rang unter den Kandidaten, Zählung der Reihenfolge-Quelle (iNat), OBIS-Nachweise ohne den iNaturalist-Datensatz, Einträge der FishBase/SeaLifeBase-Verbreitung in den Rezept-Regionen (~~durchgestrichen~~: Eintrag sagt „nicht vorhanden“), Wasser laut FishBase/SeaLifeBase, Nummer des Führers, der die Art listet.

### Level 1 (47)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 1 | *Abudefduf saxatilis* (4046 Beobachter) | 9598 | 20797 | native ×28 | Meer | 1 |
| 2 | *Acanthurus coeruleus* (2505 Beobachter) | 7879 | 71817 | native ×28 | Meer | 1 |
| 3 | *Thalassoma bifasciatum* (1952 Beobachter) | 6796 | 116888 | native ×28 | Meer | 1 |
| 4 | *Chelonia mydas* (3339 Beobachter) | 6768 | 22917 | native ×23 | Meer | – |
| 5 | *Sparisoma viride* (1998 Beobachter) | 6280 | 60235 | native ×28 | Meer | 1 |
| 6 | *Sphyraena barracuda* (3073 Beobachter) | 5884 | 7032 | native ×28 | Brack/Meer | 1 |
| 7 | *Haemulon flavolineatum* (1868 Beobachter) | 5568 | 37782 | native ×28 | Meer | 1 |
| 8 | *Lutjanus apodus* (2183 Beobachter) | 5425 | 16512 | native ×28 | Brack/Meer | 1 |
| 9 | *Halichoeres bivittatus* (1426 Beobachter) | 4332 | 71766 | native ×27 | Meer | 1 |
| 10 | *Pomacanthus paru* (1789 Beobachter) | 4317 | 6884 | native ×28, ~~not established ×1~~ | Meer | 1 |
| 11 | *Haemulon sciurus* (1803 Beobachter) | 4248 | 28071 | native ×28 | Meer | 1 |
| 12 | *Acanthurus tractus* (1391 Beobachter) | 4059 | 3789 | native ×28, stray ×1 | Meer | 1 |
| 13 | *Lutjanus griseus* (1747 Beobachter) | 4013 | 24687 | native ×28 | Süß/Brack/Meer | 1 |
| 14 | *Ginglymostoma cirratum* (2347 Beobachter) | 3854 | 1051 | native ×26 | Brack/Meer | 1 |
| 15 | *Hypanus americanus* (2084 Beobachter) | 3728 | 4293 | native ×21 | Brack/Meer | 1 |
| 16 | *Aulostomus maculatus* (1339 Beobachter) | 3550 | 5235 | native ×27 | Meer | 1 |
| 17 | *Scarus iseri* (1144 Beobachter) | 3505 | 107826 | native ×28 | Meer | 1 |
| 18 | *Pterois volitans* (1504 Beobachter) | 3434 | 2620 | introduced ×15 | Meer | 1 |
| 19 | *Chaetodon capistratus* (1364 Beobachter) | 3406 | 25488 | native ×16 | Meer | 1 |
| 20 | *Lactophrys triqueter* (1481 Beobachter) | 3379 | 3176 | native ×27 | Meer | 1 |
| 21 | *Caranx ruber* (1357 Beobachter) | 3313 | 26262 | native ×28 | Meer | 1 |
| 22 | *Megalops atlanticus* (2214 Beobachter) | 3251 | 56727 | native ×28 | Süß/Brack/Meer | 1 |
| 23 | *Ocyurus chrysurus* (1485 Beobachter) | 3150 | 71830 | native ×28 | Meer | 1 |
| 24 | *Microspathodon chrysurus* (1167 Beobachter) | 3040 | 14059 | native ×28 | Meer | 1 |
| 25 | *Sparisoma aurofrenatum* (907 Beobachter) | 2783 | 102645 | native ×28 | Meer | 1 |
| 26 | *Gerres cinereus* (1310 Beobachter) | 2671 | 1737 | native ×28 | Süß/Brack/Meer | 1 |
| 27 | *Diodon hystrix* (1255 Beobachter) | 2396 | 724 | native ×27 | Meer | 1 |
| 28 | *Urobatis jamaicensis* (1300 Beobachter) | 2395 | 1252 | native ×26 | Meer | 1 |
| 29 | *Holacanthus ciliaris* (Quelle: *Holacanthus ciliaris × bermudensis*; 993 Beobachter) | 2383 | 10113 | native ×28 | Meer | 1 |
| 30 | *Scarus vetula* (816 Beobachter) | 2304 | 7400 | native ×28 | Meer | 1 |
| 31 | *Halichoeres garnoti* (673 Beobachter) | 2249 | 72443 | native ×28 | Meer | 1 |
| 32 | *Chaetodon striatus* (966 Beobachter) | 2229 | 6055 | native ×28 | Meer | 1 |
| 33 | *Pomacanthus arcuatus* (1087 Beobachter) | 2205 | 19425 | introduced ×1, native ×25 | Meer | 1 |
| 34 | *Sparisoma rubripinne* (960 Beobachter) | 2188 | 12674 | native ×22 | Meer | 1 |
| 35 | *Anisotremus virginicus* (1062 Beobachter) | 2147 | 18218 | introduced ×1, native ×27 | Meer | 1 |
| 36 | *Gymnothorax moringa* (918 Beobachter) | 2145 | 1723 | native ×23 | Meer | 1 |
| 37 | *Canthigaster rostrata* (855 Beobachter) | 2114 | 20731 | native ×28 | Meer | 1 |
| 38 | *Aetobatus narinari* (1382 Beobachter) | 2111 | 7847 | native ×28 | Brack/Meer | 1 |
| 39 | *Haemulon plumierii* (864 Beobachter) | 2085 | 64915 | introduced ×1, native ×26 | Meer | 1 |
| 40 | *Holocentrus rufus* (922 Beobachter) | 2053 | 7794 | native ×26 | Meer | 1 |
| 253 | *Rhincodon typus* (Highlight; 78 Beobachter) | 104 | 748 | native ×28 | Meer | 1 |
| 352 | *Mobula yarae* (Highlight; 34 Beobachter) | 42 | 2 | native ×1 | ? | – |
| 244 | *Sphyrna mokarran* (Highlight; 78 Beobachter) | 112 | 2156 | native ×26 | Brack/Meer | 1 |
| 62 | *Hippocampus reidi* (Highlight; 424 Beobachter) | 1403 | 102 | native ×18 | Brack/Meer | 1 |
| 182 | *Antennarius multiocellatus* (Highlight; 100 Beobachter) | 249 | 145 | native ×27 | Meer | 1 |
| 74 | *Eques punctatus* (Highlight; 529 Beobachter) | 1231 | 777 | native ×27 | Meer | 1 |
| 129 | *Opistognathus aurifrons* (Highlight; 251 Beobachter) | 544 | 9773 | native ×27 | Meer | 1 |

### Level 2 (60)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 41 | *Cephalopholis cruentata* (744 Beobachter) | 2035 | 21465 | native ×28 | Meer | 1 |
| 42 | *Sepioteuthis sepioidea* (1087 Beobachter) | 2022 | 91 | native ×22 | Meer | – |
| 43 | *Scorpaena plumieri* (868 Beobachter) | 2014 | 848 | native ×22 | Meer | 1 |
| 44 | *Eretmochelys imbricata* (994 Beobachter) | 1956 | 4119 | native ×22 | Brack/Meer | – |
| 45 | *Synodus intermedius* (934 Beobachter) | 1944 | 1601 | native ×25 | Meer | 1 |
| 46 | *Sphoeroides testudineus* (1383 Beobachter) | 1929 | 733 | native ×27 | Brack/Meer | 1 |
| 47 | *Mulloidichthys martinicus* (692 Beobachter) | 1833 | 6727 | native ×28 | Meer | 1 |
| 48 | *Bodianus rufus* (780 Beobachter) | 1802 | 13752 | native ×28 | Meer | 1 |
| 49 | *Azurina cyanea* (729 Beobachter) | 1782 | 23191 | native ×28 | Meer | 1 |
| 50 | *Halichoeres radiatus* (738 Beobachter) | 1759 | 9553 | native ×28 | Brack/Meer | 1 |
| 51 | *Scarus guacamaia* (963 Beobachter) | 1661 | 3820 | native ×28 | Meer | 1 |
| 52 | *Stegastes planifrons* (579 Beobachter) | 1635 | 20052 | native ×28 | Meer | 1 |
| 53 | *Acanthurus chirurgus* (803 Beobachter) | 1626 | 30515 | native ×28 | Meer | 1 |
| 54 | *Bothus lunatus* (856 Beobachter) | 1545 | 446 | native ×28 | Meer | 1 |
| 55 | *Stegastes partitus* (542 Beobachter) | 1540 | 85186 | native ×28 | Meer | 1 |
| 56 | *Aluterus scriptus* (880 Beobachter) | 1519 | 1743 | native ×25 | Meer | 1 |
| 57 | *Stegastes leucostictus* (715 Beobachter) | 1480 | 13555 | native ×28 | Meer | 1 |
| 58 | *Gymnothorax funebris* (806 Beobachter) | 1478 | 583 | native ×22 | Meer | 1 |
| 59 | *Azurina multilineata* (457 Beobachter) | 1447 | 14305 | native ×28 | Meer | 1 |
| 60 | *Scarus taeniopterus* (497 Beobachter) | 1425 | 21944 | native ×28 | Meer | 1 |
| 61 | *Chaetodon ocellatus* (686 Beobachter) | 1410 | 14639 | native ×29 | Meer | 1 |
| 63 | *Brachygenys chrysargyrea* (557 Beobachter) | 1362 | 4897 | native ×28 | Meer | 1 |
| 64 | *Lutjanus analis* (744 Beobachter) | 1336 | 20652 | introduced ×1, native ×27 | Brack/Meer | 1 |
| 65 | *Haemulon aurolineatum* (479 Beobachter) | 1318 | 19783 | native ×28 | Meer | 1 |
| 66 | *Cephalopholis fulva* (436 Beobachter) | 1315 | 7104 | native ×28 | Meer | 1 |
| 67 | *Caranx latus* (677 Beobachter) | 1308 | 1039 | native ×29 | Süß/Brack/Meer | 1 |
| 68 | *Diodon holocanthus* (699 Beobachter) | 1294 | 911 | native ×12 | Meer | 1 |
| 69 | *Tylosurus crocodilus* (842 Beobachter) | 1277 | 450 | native ×27 | Meer | 1 |
| 70 | *Lutjanus mahogoni* (536 Beobachter) | 1267 | 4972 | native ×26 | Meer | 1 |
| 71 | *Haemulon parra* (550 Beobachter) | 1243 | 3014 | native ×27 | Meer | 1 |
| 72 | *Holacanthus tricolor* (549 Beobachter) | 1242 | 12747 | native ×29 | Meer | 1 |
| 73 | *Acanthostracion polygonium* (620 Beobachter) | 1232 | 616 | native ×26 | Meer | 1 |
| 75 | *Acanthostracion quadricornis* (748 Beobachter) | 1211 | 1349 | native ×22 | Meer | 1 |
| 76 | *Myripristis jacobus* (454 Beobachter) | 1196 | 2905 | native ×30 | Meer | 1 |
| 77 | *Cantherhines macrocerus* (563 Beobachter) | 1184 | 539 | native ×27 | Meer | 1 |
| 78 | *Epinephelus striatus* (501 Beobachter) | 1156 | 1011 | native ×28 | Meer | 1 |
| 79 | *Serranus tigrinus* (492 Beobachter) | 1148 | 12628 | native ×28 | Meer | 1 |
| 80 | *Lutjanus synagris* (570 Beobachter) | 1131 | 6101 | native ×27 | Meer | 1 |
| 81 | *Stegastes diencaeus* (432 Beobachter) | 1131 | 3745 | native ×27 | Meer | 1 |
| 82 | *Lactophrys bicaudalis* (615 Beobachter) | 1095 | 668 | native ×28 | Meer | 1 |
| 83 | *Sparisoma chrysopterum* (509 Beobachter) | 1082 | 11822 | native ×27 | Meer | 1 |
| 84 | *Bodianus parrae* (436 Beobachter) | 1079 | 13005 | native ×28 | Meer | 1 |
| 85 | *Lachnolaimus maximus* (577 Beobachter) | 1077 | 23624 | native ×27 | Meer | 1 |
| 86 | *Cantherhines pullus* (531 Beobachter) | 1072 | 1667 | native ×27 | Meer | 1 |
| 87 | *Pseudupeneus maculatus* (506 Beobachter) | 1071 | 18000 | native ×27 | Meer | 1 |
| 88 | *Holocentrus adscensionis* (573 Beobachter) | 1052 | 7395 | native ×26 | Meer | 1 |
| 89 | *Octopus insularis* (542 Beobachter) | 1037 | 87 | native ×5 | Meer | – |
| 90 | *Melichthys niger* (528 Beobachter) | 1014 | 3039 | native ×27 | Meer | 1 |
| 91 | *Ophioblennius macclurei* (360 Beobachter) | 1014 | 1117 | native ×7, questionable ×1 | Meer | 1 |
| 92 | *Stegastes adustus* (484 Beobachter) | 1002 | 12212 | native ×27, stray ×1 | Meer | 1 |
| 93 | *Caranx crysos* (548 Beobachter) | 1001 | 2951 | native ×28 | Brack/Meer | 1 |
| 94 | *Gymnothorax miliaris* (452 Beobachter) | 975 | 473 | native ×28 | Meer | 1 |
| 95 | *Styracura schmardae* (768 Beobachter) | 966 | 92 | native ×17 | Meer | 1 |
| 96 | *Echidna catenata* (659 Beobachter) | 950 | 351 | native ×28 | Meer | 1 |
| 97 | *Carcharhinus perezii* (422 Beobachter) | 936 | 415 | native ×27 | Meer | 1 |
| 98 | *Gramma loreto* (336 Beobachter) | 935 | 3127 | native ×27 | Meer | 1 |
| 99 | *Myrichthys breviceps* (550 Beobachter) | 915 | 287 | native ×13 | Meer | 1 |
| 100 | *Caranx bartholomaei* (493 Beobachter) | 910 | 4204 | native ×28 | Meer | 1 |
| 101 | *Sphoeroides spengleri* (482 Beobachter) | 907 | 1592 | native ×23 | Brack/Meer | 1 |
| 102 | *Haemulon carbonarium* (420 Beobachter) | 892 | 4429 | native ×28 | Meer | 1 |

### Level 3 (50)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 103 | *Hypoplectrus puella* | 886 | 5807 | native ×28 | Meer | 1 |
| 104 | *Kyphosus sectatrix* | 862 | 9672 | native ×28 | Meer | 1 |
| 105 | *Pareques acuminatus* | 821 | 2418 | native ×16, ~~error ×1~~ | Meer | 1 |
| 106 | *Trachinotus falcatus* | 804 | 465 | native ×27 | Brack/Meer | 1 |
| 107 | *Malacoctenus triangulatus* | 777 | 7793 | native ×27 | Meer | 1 |
| 108 | *Dermochelys coriacea* | 765 | 462 | native ×21 | Meer | – |
| 109 | *Caretta caretta* | 757 | 7810 | native ×21 | Meer | – |
| 110 | *Kyphosus vaigiensis* | 727 | 45 | – | Meer | 1 |
| 111 | *Trachinotus goodei* | 718 | 341 | native ×28 | Meer | 1 |
| 112 | *Balistes vetula* | 702 | 2364 | native ×27 | Meer | 1 |
| 113 | *Stegastes xanthurus* | 686 | 8 | native ×26 | Meer | 1 |
| 114 | *Canthidermis sufflamen* | 684 | 1353 | native ×26 | Meer | 1 |
| 115 | *Heteropriacanthus cruentatus* | 683 | 987 | native ×30 | Meer | 1 |
| 116 | *Epinephelus guttatus* | 655 | 3603 | native ×27 | Meer | 1 |
| 117 | *Neoniphon vexillarium* | 635 | 1080 | native ×26 | Meer | 1 |
| 118 | *Octopus briareus* | 628 | 101 | native ×19 | Meer | – |
| 119 | *Halichoeres maculipinna* | 624 | 43411 | native ×27 | Meer | 1 |
| 120 | *Caranx hippos* | 620 | 39512 | native ×18 | Brack/Meer | 1 |
| 121 | *Chaetodipterus faber* | 616 | 1311 | introduced ×1, native ×19 | Brack/Meer | 1 |
| 122 | *Abudefduf taurus* | 604 | 115 | native ×27 | Meer | 1 |
| 123 | *Negaprion brevirostris* | 604 | 653 | native ×27 | Brack/Meer | 1 |
| 124 | *Centropomus undecimalis* | 603 | 27027 | native ×27 | Süß/Brack/Meer | 1 |
| 125 | *Lutjanus jocu* | 602 | 1330 | introduced ×1, native ×26 | Süß/Brack/Meer | 1 |
| 126 | *Lactophrys trigonus* | 582 | 541 | native ×25, questionable ×1 | Meer | 1 |
| 127 | *Parablennius marmoreus* | 571 | 3099 | native ×27 | Meer | 1 |
| 128 | *Anisotremus surinamensis* | 569 | 1274 | native ×27 | Meer | 1 |
| 130 | *Hypoplectrus unicolor* | 530 | 15870 | native ×27 | Meer | 1 |
| 131 | *Rypticus saponaceus* | 528 | 674 | native ×28 | Meer | 1 |
| 132 | *Gnatholepis thompsoni* | 524 | 5375 | native ×28 | Meer | 1 |
| 133 | *Hemiramphus brasiliensis* | 509 | 620 | native ×21 | Meer | 1 |
| 134 | *Malacanthus plumieri* | 503 | 1878 | native ×19 | Meer | 1 |
| 135 | *Echeneis naucrates* | 489 | 616 | native ×27 | Brack/Meer | 1 |
| 136 | *Elacatinus evelynae* | 478 | 2119 | native ×25, questionable ×1 | Meer | 1 |
| 137 | *Holacanthus bermudensis* | 451 | 10703 | native ×6 | Meer | 1 |
| 138 | *Hypoplectrus indigo* | 440 | 344 | native ×10, questionable ×3 | Meer | 1 |
| 139 | *Pempheris schomburgkii* | 433 | 546 | native ×28 | Meer | 1 |
| 140 | *Balistes capriscus* | 432 | 1463 | native ×19 | Meer | 1 |
| 141 | *Malacoctenus macropus* | 419 | 2016 | native ×28 | Meer | 1 |
| 142 | *Scarus coeruleus* | 412 | 5002 | native ×27 | Meer | 1 |
| 143 | *Apogon maculatus* | 410 | 1321 | native ×27 | Meer | 1 |
| 144 | *Lagodon rhomboides* | 405 | 1589 | native ×4 | Süß/Brack/Meer | 1 |
| 145 | *Dactylopterus volitans* | 400 | 259 | native ×21 | Brack/Meer | 1 |
| 146 | *Monacanthus tuckeri* | 393 | 1150 | native ×26 | Meer | 1 |
| 147 | *Labrisomus nuchipinnis* | 390 | 750 | native ×28 | Meer | 1 |
| 148 | *Strongylura notata* | 390 | 869 | native ×7, questionable ×1 | Süß/Brack/Meer | 1 |
| 149 | *Albula vulpes* | 375 | 1216 | native ×29 | Brack/Meer | 1 |
| 150 | *Mycteroperca tigris* | 372 | 481 | native ×28 | Meer | 1 |
| 151 | *Acanthemblemaria aspera* | 356 | 452 | native ×26 | Meer | 1 |
| 152 | *Emblemaria pandionis* | 352 | 138 | native ×27 | Meer | 1 |
| 153 | *Scarus coelestinus* | 350 | 3187 | native ×27, questionable ×1 | Meer | 1 |

## Grenzfälle

Je 10 Arten vor und nach jeder Level-Grenze, in der Reihenfolge, in der die Levels sie nehmen (Highlights ab Level 2 übersprungen).

### Level 1/2

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 31 | *Halichoeres garnoti* (673 Beobachter) | 2249 | 72443 | native ×28 | Meer | 1 | 1 |
| 32 | *Chaetodon striatus* (966 Beobachter) | 2229 | 6055 | native ×28 | Meer | 1 | 1 |
| 33 | *Pomacanthus arcuatus* (1087 Beobachter) | 2205 | 19425 | introduced ×1, native ×25 | Meer | 1 | 1 |
| 34 | *Sparisoma rubripinne* (960 Beobachter) | 2188 | 12674 | native ×22 | Meer | 1 | 1 |
| 35 | *Anisotremus virginicus* (1062 Beobachter) | 2147 | 18218 | introduced ×1, native ×27 | Meer | 1 | 1 |
| 36 | *Gymnothorax moringa* (918 Beobachter) | 2145 | 1723 | native ×23 | Meer | 1 | 1 |
| 37 | *Canthigaster rostrata* (855 Beobachter) | 2114 | 20731 | native ×28 | Meer | 1 | 1 |
| 38 | *Aetobatus narinari* (1382 Beobachter) | 2111 | 7847 | native ×28 | Brack/Meer | 1 | 1 |
| 39 | *Haemulon plumierii* (864 Beobachter) | 2085 | 64915 | introduced ×1, native ×26 | Meer | 1 | 1 |
| 40 | *Holocentrus rufus* (922 Beobachter) | 2053 | 7794 | native ×26 | Meer | 1 | 1 |
| | **Grenze** | | | | | | |
| 41 | *Cephalopholis cruentata* (744 Beobachter) | 2035 | 21465 | native ×28 | Meer | 1 | 2 |
| 42 | *Sepioteuthis sepioidea* (1087 Beobachter) | 2022 | 91 | native ×22 | Meer | – | 2 |
| 43 | *Scorpaena plumieri* (868 Beobachter) | 2014 | 848 | native ×22 | Meer | 1 | 2 |
| 44 | *Eretmochelys imbricata* (994 Beobachter) | 1956 | 4119 | native ×22 | Brack/Meer | – | 2 |
| 45 | *Synodus intermedius* (934 Beobachter) | 1944 | 1601 | native ×25 | Meer | 1 | 2 |
| 46 | *Sphoeroides testudineus* (1383 Beobachter) | 1929 | 733 | native ×27 | Brack/Meer | 1 | 2 |
| 47 | *Mulloidichthys martinicus* (692 Beobachter) | 1833 | 6727 | native ×28 | Meer | 1 | 2 |
| 48 | *Bodianus rufus* (780 Beobachter) | 1802 | 13752 | native ×28 | Meer | 1 | 2 |
| 49 | *Azurina cyanea* (729 Beobachter) | 1782 | 23191 | native ×28 | Meer | 1 | 2 |
| 50 | *Halichoeres radiatus* (738 Beobachter) | 1759 | 9553 | native ×28 | Brack/Meer | 1 | 2 |

### Level 2/3

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 93 | *Caranx crysos* (548 Beobachter) | 1001 | 2951 | native ×28 | Brack/Meer | 1 | 2 |
| 94 | *Gymnothorax miliaris* (452 Beobachter) | 975 | 473 | native ×28 | Meer | 1 | 2 |
| 95 | *Styracura schmardae* (768 Beobachter) | 966 | 92 | native ×17 | Meer | 1 | 2 |
| 96 | *Echidna catenata* (659 Beobachter) | 950 | 351 | native ×28 | Meer | 1 | 2 |
| 97 | *Carcharhinus perezii* (422 Beobachter) | 936 | 415 | native ×27 | Meer | 1 | 2 |
| 98 | *Gramma loreto* (336 Beobachter) | 935 | 3127 | native ×27 | Meer | 1 | 2 |
| 99 | *Myrichthys breviceps* (550 Beobachter) | 915 | 287 | native ×13 | Meer | 1 | 2 |
| 100 | *Caranx bartholomaei* (493 Beobachter) | 910 | 4204 | native ×28 | Meer | 1 | 2 |
| 101 | *Sphoeroides spengleri* (482 Beobachter) | 907 | 1592 | native ×23 | Brack/Meer | 1 | 2 |
| 102 | *Haemulon carbonarium* (420 Beobachter) | 892 | 4429 | native ×28 | Meer | 1 | 2 |
| | **Grenze** | | | | | | |
| 103 | *Hypoplectrus puella* | 886 | 5807 | native ×28 | Meer | 1 | 3 |
| 104 | *Kyphosus sectatrix* | 862 | 9672 | native ×28 | Meer | 1 | 3 |
| 105 | *Pareques acuminatus* | 821 | 2418 | native ×16, ~~error ×1~~ | Meer | 1 | 3 |
| 106 | *Trachinotus falcatus* | 804 | 465 | native ×27 | Brack/Meer | 1 | 3 |
| 107 | *Malacoctenus triangulatus* | 777 | 7793 | native ×27 | Meer | 1 | 3 |
| 108 | *Dermochelys coriacea* | 765 | 462 | native ×21 | Meer | – | 3 |
| 109 | *Caretta caretta* | 757 | 7810 | native ×21 | Meer | – | 3 |
| 110 | *Kyphosus vaigiensis* | 727 | 45 | – | Meer | 1 | 3 |
| 111 | *Trachinotus goodei* | 718 | 341 | native ×28 | Meer | 1 | 3 |
| 112 | *Balistes vetula* | 702 | 2364 | native ×27 | Meer | 1 | 3 |

### Level 3/nicht im Deck

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 144 | *Lagodon rhomboides* | 405 | 1589 | native ×4 | Süß/Brack/Meer | 1 | 3 |
| 145 | *Dactylopterus volitans* | 400 | 259 | native ×21 | Brack/Meer | 1 | 3 |
| 146 | *Monacanthus tuckeri* | 393 | 1150 | native ×26 | Meer | 1 | 3 |
| 147 | *Labrisomus nuchipinnis* | 390 | 750 | native ×28 | Meer | 1 | 3 |
| 148 | *Strongylura notata* | 390 | 869 | native ×7, questionable ×1 | Süß/Brack/Meer | 1 | 3 |
| 149 | *Albula vulpes* | 375 | 1216 | native ×29 | Brack/Meer | 1 | 3 |
| 150 | *Mycteroperca tigris* | 372 | 481 | native ×28 | Meer | 1 | 3 |
| 151 | *Acanthemblemaria aspera* | 356 | 452 | native ×26 | Meer | 1 | 3 |
| 152 | *Emblemaria pandionis* | 352 | 138 | native ×27 | Meer | 1 | 3 |
| 153 | *Scarus coelestinus* | 350 | 3187 | native ×27, questionable ×1 | Meer | 1 | 3 |
| | **Grenze** | | | | | | |
| 154 | *Scomberomorus regalis* | 346 | 3989 | native ×27 | Meer | 1 | – |
| 155 | *Xyrichtys splendens* | 343 | 4796 | native ×9 | Meer | 1 | – |
| 156 | *Halichoeres poeyi* | 341 | 5930 | native ×27 | Meer | 1 | – |
| 157 | *Serranus tabacarius* | 338 | 3463 | native ×28 | Meer | 1 | – |
| 158 | *Archosargus probatocephalus* | 331 | 346 | native ×6 | Brack/Meer | 1 | – |
| 159 | *Strongylura marina* | 330 | 976 | native ×7 | Süß/Brack/Meer | 1 | – |
| 160 | *Labrisomus conditus* | 328 | – | – | Meer | 1 | – |
| 161 | *Harengula humeralis* | 319 | 990 | native ×28 | Meer | 1 | – |
| 162 | *Epinephelus itajara* | 317 | 325049 | native ×27, questionable ×1 | Brack/Meer | 1 | – |
| 163 | *Flammeo marianus* | 316 | 1061 | native ×24 | Meer | 1 | – |

## Abgleich mit Führern

### 1. Smithsonian: Shorefishes of the Greater Caribbean

- 1896 Namen, 1878 Arten aufgelöst, 15 Namen nicht aufgelöst
- Deck-Arten im Führer: 149/157
  - Level 1: 45/47
  - Level 2: 57/60
  - Level 3: 47/50
- Kandidaten im Führer, aber nicht im Deck: 424

**Im Deck, nicht im Führer** (Verdacht: Fehlbestimmung, falsch verortet oder Süßwasser):

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 4 | *Chelonia mydas* (3339 Beobachter) | 6768 | 22917 | native ×23 | Meer | – | 1 |
| 352 | *Mobula yarae* (Highlight; 34 Beobachter) | 42 | 2 | native ×1 | ? | – | 1 |
| 42 | *Sepioteuthis sepioidea* (1087 Beobachter) | 2022 | 91 | native ×22 | Meer | – | 2 |
| 44 | *Eretmochelys imbricata* (994 Beobachter) | 1956 | 4119 | native ×22 | Brack/Meer | – | 2 |
| 89 | *Octopus insularis* (542 Beobachter) | 1037 | 87 | native ×5 | Meer | – | 2 |
| 108 | *Dermochelys coriacea* | 765 | 462 | native ×21 | Meer | – | 3 |
| 109 | *Caretta caretta* | 757 | 7810 | native ×21 | Meer | – | 3 |
| 118 | *Octopus briareus* | 628 | 101 | native ×19 | Meer | – | 3 |

**Im Führer und häufig, aber nicht im Deck** (Kandidaten; die 30 häufigsten):

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 154 | *Scomberomorus regalis* | 346 | 3989 | native ×27 | Meer | 1 |
| 155 | *Xyrichtys splendens* | 343 | 4796 | native ×9 | Meer | 1 |
| 156 | *Halichoeres poeyi* | 341 | 5930 | native ×27 | Meer | 1 |
| 157 | *Serranus tabacarius* | 338 | 3463 | native ×28 | Meer | 1 |
| 158 | *Archosargus probatocephalus* | 331 | 346 | native ×6 | Brack/Meer | 1 |
| 159 | *Strongylura marina* | 330 | 976 | native ×7 | Süß/Brack/Meer | 1 |
| 160 | *Labrisomus conditus* | 328 | – | – | Meer | 1 |
| 161 | *Harengula humeralis* | 319 | 990 | native ×28 | Meer | 1 |
| 162 | *Epinephelus itajara* | 317 | 325049 | native ×27, questionable ×1 | Brack/Meer | 1 |
| 163 | *Flammeo marianus* | 316 | 1061 | native ×24 | Meer | 1 |
| 164 | *Carcharhinus leucas* | 314 | 2473 | native ×27 | Süß/Brack/Meer | 1 |
| 165 | *Heteroconger longissimus* | 312 | 200 | native ×25 | Meer | 1 |
| 166 | *Atherinomorus stipes* | 306 | 717 | native ×12 | Süß/Brack/Meer | 1 |
| 167 | *Scartella cristata* | 296 | 463 | native ×28 | Meer | 1 |
| 168 | *Narcine bancroftii* | 294 | 27 | native ×3 | Meer | 1 |
| 169 | *Amblycirrhitus pinos* | 287 | 925 | native ×27 | Meer | 1 |
| 170 | *Coryphopterus glaucofraenum* | 281 | 29910 | native ×27 | Meer | 1 |
| 171 | *Hippocampus erectus* | 280 | 495 | native ×28 | Meer | 1 |
| 172 | *Stephanolepis hispida* | 280 | 808 | native ×27 | Meer | 1 |
| 173 | *Lutjanus cyanopterus* | 271 | 377 | native ×26 | Brack/Meer | 1 |
| 174 | *Bothus ocellatus* | 270 | 661 | native ×27 | Meer | 1 |
| 175 | *Haemulon album* | 270 | 1073 | native ×28 | Meer | 1 |
| 176 | *Xyrichtys martinicensis* | 267 | 1406 | native ×10 | Meer | 1 |
| 177 | *Myrichthys ocellatus* | 264 | 183 | native ×26 | Meer | 1 |
| 178 | *Bothus maculiferus* | 262 | 72 | native ×8 | Meer | 1 |
| 179 | *Haemulon macrostoma* | 260 | 2493 | native ×27, ~~misidentification ×1~~ | Meer | 1 |
| 180 | *Hypoplectrus chlorurus* | 256 | 1333 | native ×13 | Meer | 1 |
| 181 | *Mugil cephalus* | 251 | 356 | native ×2, questionable ×12 | Süß/Brack/Meer | 1 |
| 183 | *Coryphopterus dicrus* | 248 | 2292 | native ×28 | Meer | 1 |
| 184 | *Coryphopterus venezuelae* | 244 | 53 | native ×7 | Meer | 1 |

<details><summary>Nicht aufgelöste Namen des Führers</summary>

*Polymixia hollisterae*, *Pteraclis carolinum*, *Syngnathus texanus*, *Psilotris vantasselli*, *Varicus benthonis*, *Varicus vespa*, *Hiatirhaphis cascajalensis*, *Acyrtus nudus*, *Omobranchus sewalli*, *Anthias hensleyi*, *Bathyanthias atlanticus*, *Hyporthodus drummondhayi*, *Serranus fuscula*, *Orthopristis scapularis*, *Menticirrhus cuiaranensis*

</details>

## Änderungen gegenüber dem bestehenden Deck

- neu: 40: *Acropora prolifera*, *Agaricia humilis*, *Agaricia lamarcki*, *Agaricia tenuifolia*, *Anamobaea orstedii*, *Aplysina cauliformis*, *Bartholomea annulata*, *Bispira brunnea*, *Cassiopea andromeda*, *Cerithium litteratum*, *Dendrogyra cylindrus*, *Dichocoenia stokesii*, *Eucidaris tribuloides*, *Eusmilia fastigiata*, *Fasciolaria tulipa*, *Favia fragum*, *Helioseris cucullata*, *Holothuria mexicana*, *Ircinia felix*, *Isophyllia rigida*, *Isophyllia sinuosa*, *Isostichopus badionotus*, *Madracis auretenra*, *Madracis decactis*, *Manicina areolata*, *Meandrina meandrites*, *Mussa angulosa*, *Mycetophyllia aliciae*, *Mycetophyllia lamarckiana*, *Niphates digitalis*, *Orbicella franksi*, *Petrochirus diogenes*, *Porites divaricata*, *Pseudodiploria clivosa*, *Scolymia cubensis*, *Siderastrea radians*, *Solenastrea bournoni*, *Stephanocoenia intersepta*, *Stichodactyla helianthus*, *Tubastraea coccinea*
- entfallen: 0

## Subdeck `corals` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 70 Taxa (Seiten: 1)
- OBIS: 276 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 18
  - zu wenige Nachweise: 18

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Acropora cervicornis* | Die Hirschgeweihkoralle baute einst die Flachriffe der Karibik und ist heute vom Aussterben bedroht; sie wird in Riffgärten nachgezüchtet. | 15 | Reihenfolge-Quelle, OBIS, Verbreitung | corals |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 40/40 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 40/40 (100 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/40 (0 %)
- Familien ohne Volksnamen `de`: 11/11 (100 %): *Acroporidae*, *Agariciidae*, *Astrocoeniidae*, *Dendrophylliidae*, *Faviidae*, *Meandrinidae*, *Merulinidae*, *Milleporidae*, *Pocilloporidae*, *Poritidae*, *Rhizangiidae*
- Familien ohne Volksnamen `en`: 10/11 (91 %): *Acroporidae*, *Agariciidae*, *Astrocoeniidae*, *Dendrophylliidae*, *Faviidae*, *Meandrinidae*, *Merulinidae*, *Pocilloporidae*, *Poritidae*, *Rhizangiidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `en` „Lettuce coral“: *Agaricia agaricites*, *Agaricia tenuifolia*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Porites astreoides* | 2571 | 32603 | native ×5 | Meer | Hexacorallia |
| 2 | *Acropora palmata* | 2528 | 9319 | native ×28 | Meer | Hexacorallia |
| 3 | *Pseudodiploria strigosa* | 2432 | 18901 | native ×7 | Meer | Hexacorallia |
| 4 | *Montastraea cavernosa* | 2086 | 22791 | native ×7 | Meer | Hexacorallia |
| 5 | *Diploria labyrinthiformis* | 1653 | 7712 | native ×5 | Meer | Hexacorallia |
| 6 | *Siderastrea siderea* | 1584 | 28060 | native ×26 | Meer | Hexacorallia |
| 7 | *Orbicella faveolata* | 1537 | 29530 | native ×3 | Meer | Hexacorallia |
| 8 | *Orbicella annularis* | 1461 | 26956 | native ×7 | Meer | Hexacorallia |
| 9 | *Agaricia agaricites* | 1299 | 19334 | native ×22 | Meer | Hexacorallia |
| 10 | *Millepora alcicornis* | 1231 | 9704 | native ×4 | Brack/Meer | Hydrozoa |
| 11 | *Porites porites* | 1220 | 13329 | native ×20 | Meer | Hexacorallia |
| 12 | *Colpophyllia natans* | 1031 | 11954 | native ×5 | Meer | Hexacorallia |
| 13 | *Millepora complanata* | 1004 | 7559 | native ×3 | Brack/Meer | Hydrozoa |
| 14 | *Pseudodiploria clivosa* | 919 | 2786 | native ×6 | Meer | Hexacorallia |
| 15 | *Acropora cervicornis* (Highlight; 382 Beobachter) | 914 | 2503 | native ×28 | Meer | Hexacorallia |
| 16 | *Eusmilia fastigiata* | 682 | 2953 | native ×20 | Meer | Hexacorallia |
| 17 | *Siderastrea radians* | 669 | 4388 | native ×26 | Meer | Hexacorallia |
| 18 | *Manicina areolata* | 608 | 870 | native ×27 | Meer | Hexacorallia |
| 19 | *Meandrina meandrites* | 601 | 5643 | native ×9 | Meer | Hexacorallia |
| 20 | *Agaricia lamarcki* | 520 | 3359 | native ×15 | Meer | Hexacorallia |
| 21 | *Madracis auretenra* | 510 | 614 | native ×24 | Meer | Hexacorallia |
| 22 | *Dendrogyra cylindrus* | 504 | 537 | native ×4 | Meer | Hexacorallia |
| 23 | *Tubastraea coccinea* | 406 | 771 | native ×3 | Meer | Hexacorallia |
| 24 | *Agaricia tenuifolia* | 366 | 11112 | native ×5 | Meer | Hexacorallia |
| 25 | *Scolymia cubensis* | 351 | 219 | native ×27 | Meer | Hexacorallia |
| 26 | *Madracis decactis* | 345 | 3828 | native ×12 | Meer | Hexacorallia |
| 27 | *Dichocoenia stokesii* | 308 | 3455 | native ×10 | Meer | Hexacorallia |
| 28 | *Favia fragum* | 281 | 1727 | native ×28 | Meer | Hexacorallia |
| 29 | *Stephanocoenia intersepta* | 208 | 8618 | native ×20 | Meer | Hexacorallia |
| 30 | *Mussa angulosa* | 188 | 426 | native ×27 | Meer | Hexacorallia |
| 31 | *Acropora prolifera* | 139 | 129 | native ×16 | Meer | Hexacorallia |
| 32 | *Mycetophyllia aliciae* | 135 | 711 | native ×26 | Meer | Hexacorallia |
| 33 | *Solenastrea bournoni* | 122 | 868 | native ×3 | Meer | Hexacorallia |
| 34 | *Agaricia humilis* | 120 | 1453 | native ×11 | Meer | Hexacorallia |
| 35 | *Helioseris cucullata* | 118 | 1582 | native ×15 | Meer | Hexacorallia |
| 36 | *Isophyllia sinuosa* | 94 | 337 | native ×28 | Meer | Hexacorallia |
| 37 | *Isophyllia rigida* | 90 | 524 | native ×27 | Meer | Hexacorallia |
| 38 | *Mycetophyllia lamarckiana* | 63 | 828 | native ×27 | Meer | Hexacorallia |
| 39 | *Orbicella franksi* | 60 | 15532 | native ×3 | Meer | Hexacorallia |
| 40 | *Porites divaricata* | 53 | 1367 | native ×10 | Meer | Hexacorallia |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 31 | *Acropora prolifera* | 139 | 129 | native ×16 | Meer | Hexacorallia | ja |
| 32 | *Mycetophyllia aliciae* | 135 | 711 | native ×26 | Meer | Hexacorallia | ja |
| 33 | *Solenastrea bournoni* | 122 | 868 | native ×3 | Meer | Hexacorallia | ja |
| 34 | *Agaricia humilis* | 120 | 1453 | native ×11 | Meer | Hexacorallia | ja |
| 35 | *Helioseris cucullata* | 118 | 1582 | native ×15 | Meer | Hexacorallia | ja |
| 36 | *Isophyllia sinuosa* | 94 | 337 | native ×28 | Meer | Hexacorallia | ja |
| 37 | *Isophyllia rigida* | 90 | 524 | native ×27 | Meer | Hexacorallia | ja |
| 38 | *Mycetophyllia lamarckiana* | 63 | 828 | native ×27 | Meer | Hexacorallia | ja |
| 39 | *Orbicella franksi* | 60 | 15532 | native ×3 | Meer | Hexacorallia | ja |
| 40 | *Porites divaricata* | 53 | 1367 | native ×10 | Meer | Hexacorallia | ja |
| | **Grenze** | | | | | | |
| 41 | *Porites furcata* | 42 | 1532 | native ×8 | Meer | ? | nein |
| 42 | *Meandrina jacksoni* | 41 | 84 | native ×1 | Meer | ? | nein |
| 43 | *Cladocora arbuscula* | 39 | 306 | native ×27 | Meer | ? | nein |
| 44 | *Scolymia lacera* | 35 | 125 | native ×3 | Meer | ? | nein |
| 45 | *Phyllangia americana* | 34 | 208 | native ×1 | Meer | ? | nein |
| 46 | *Solenastrea hyades* | 33 | 165 | native ×1 | Meer | ? | nein |
| 47 | *Meandrina danae* | 27 | 36 | native ×20 | Meer | ? | nein |
| 48 | *Mycetophyllia ferox* | 23 | 809 | native ×27 | Meer | ? | nein |
| 49 | *Porites branneri* | 23 | 88 | native ×3 | Meer | ? | nein |
| 50 | *Mycetophyllia danaana* | 22 | 176 | native ×1 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>1 Namen</summary>

*Pseudomadrepora carolina* (1)

</details>

## Subdeck `invertebrates` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 2648 Taxa (Seiten: 6)
- OBIS: 13198 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 727
  - zu wenige Nachweise: 630
  - schon in einem anderen Subdeck: 40
  - kein Meeresfisch: 29
  - von Hand ausgeschlossen: 19
  - nur tiefer als die Tauchgrenze: 9

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Coenobita clypeatus* | 11468 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Cardisoma guanhumi* | 6658 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Grapsus grapsus* | 4823 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Ocypode quadrata* | 4500 | Geisterkrabbe, lebt am trockenen Sandstrand. |
| *Acanthopleura granulata* | 3708 | Käferschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Nerita versicolor* | 2363 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Cenchritis muricatus* | 2150 | Strandschnecke der Spritzwasserzone, sitzt über dem Wasser auf den Uferfelsen. |
| *Nerita tessellata* | 1987 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Cittarium pica* | 1921 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Aratus pisonii* | 1703 | Mangrovenbaumkrabbe, klettert über dem Wasser in den Mangroven. |
| *Glycymeris spectralis* | 1443 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 358 von 358 Beobachtungen mit Angabe „tot“). |
| *Nerita peloronta* | 1045 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Arca zebra* | 939 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 314 von 320 Beobachtungen mit Angabe „tot“). |
| *Chione elevata* | 824 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 438 von 442 Beobachtungen mit Angabe „tot“). |
| *Bulla occidentalis* | 807 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 179 von 191 Beobachtungen mit Angabe „tot“). |
| *Gecarcinus ruricola* | 804 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Codakia orbicularis* | 776 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 262 von 266 Beobachtungen mit Angabe „tot“). |
| *Columbella mercatoria* | 751 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 137 von 144 Beobachtungen mit Angabe „tot“). |
| *Barbatia cancellaria* | 666 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 261 von 261 Beobachtungen mit Angabe „tot“). |

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Ancylomenes pedersoni* | Die Pederson-Putzergarnele betreibt in Anemonen Putzerstationen, an denen Fische Schlange stehen. | 24 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |
| *Astrophyton muricatum* | Das Gorgonenhaupt entfaltet nachts seine verzweigten Arme auf Gorgonien, ein Höhepunkt jedes Nachttauchgangs. | 59 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 40/40 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 32/40 (80 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/40 (0 %)
- Familien ohne Volksnamen `de`: 34/34 (100 %): *Actiniidae*, *Aiptasiidae*, *Amphinomidae*, *Aplysiidae*, *Aplysinidae*, *Callyspongiidae*, *Cassiopeidae*, *Cerithiidae*, *Cidaridae*, *Diadematidae*, *Diogenidae*, *Echinometridae*, *Fasciolariidae*, *Gorgoniidae*, *Gorgonocephalidae*, *Holothuriidae*, *Inachidae*, *Irciniidae*, *Niphatidae*, *Oreasteridae*, *Ovulidae*, *Palaemonidae*, *Palinuridae*, *Petrosiidae*, *Physaliidae*, *Plakobranchidae*, *Sabellidae*, *Serpulidae*, *Stenopodidae*, *Stichodactylidae*, *Stichopodidae*, *Strombidae*, *Toxopneustidae*, *Zoanthidae*
- Familien ohne Volksnamen `en`: 23/34 (68 %): *Actiniidae*, *Aiptasiidae*, *Amphinomidae*, *Aplysinidae*, *Callyspongiidae*, *Cassiopeidae*, *Cidaridae*, *Diadematidae*, *Echinometridae*, *Gorgoniidae*, *Gorgonocephalidae*, *Inachidae*, *Irciniidae*, *Niphatidae*, *Oreasteridae*, *Petrosiidae*, *Physaliidae*, *Plakobranchidae*, *Serpulidae*, *Stichodactylidae*, *Stichopodidae*, *Toxopneustidae*, *Zoanthidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

Keine.

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Gorgonia ventalina* | 4534 | 1253 | native ×1 | Meer | Octocorallia |
| 2 | *Aliger gigas* | 3859 | 1266 | native ×29 | Meer | Gastropoda |
| 3 | *Panulirus argus* | 3857 | 634 | native ×22 | Meer | Malacostraca |
| 4 | *Oreaster reticulatus* | 3651 | 172 | native ×3 | Meer | Asteroidea |
| 5 | *Physalia physalis* (Quelle: *Physalia utriculus*) | 3596 | 40 | – | Meer | Hydrozoa |
| 6 | *Condylactis gigantea* | 3152 | 87 | native ×2 | Meer | Hexacorallia |
| 7 | *Diadema antillarum* | 3100 | 1944 | native ×8 | Meer | Echinoidea |
| 8 | *Echinometra lucunter* | 2826 | 815 | native ×5 | Meer | Echinoidea |
| 9 | *Cyphoma gibbosum* | 2442 | 580 | native ×6 | Meer | Gastropoda |
| 10 | *Spirobranchus giganteus* | 2326 | 72 | native ×2 | Meer | Polychaeta |
| 11 | *Elysia crispata* | 2286 | 197 | native ×5 | Meer | Gastropoda |
| 12 | *Hermodice carunculata* | 2244 | 232 | native ×3 | Meer | Polychaeta |
| 13 | *Stenorhynchus seticornis* | 1903 | 620 | native ×26 | Meer | Malacostraca |
| 14 | *Xestospongia muta* | 1760 | 966 | native ×5 | Brack/Meer | Demospongiae |
| 15 | *Tripneustes ventricosus* | 1681 | 622 | native ×3 | Meer | Echinoidea |
| 16 | *Stenopus hispidus* | 1565 | 248 | native ×4 | Meer | Malacostraca |
| 17 | *Sabellastarte magnifica* | 1359 | 51 | native ×3 | Meer | Polychaeta |
| 18 | *Aplysina fistularis* | 1280 | 140 | native ×6 | Brack/Meer | Demospongiae |
| 19 | *Palythoa caribaeorum* | 1270 | 1523 | native ×1 | Meer | Hexacorallia |
| 20 | *Aplysia dactylomela* | 1239 | 68 | native ×5 | Meer | Gastropoda |
| 21 | *Aiolochroia crassa* | 1068 | 114 | native ×6 | Brack/Meer | Demospongiae |
| 22 | *Clibanarius tricolor* | 990 | 87 | native ×4 | Meer | Malacostraca |
| 23 | *Callyspongia plicifera* | 965 | – | native ×4 | Meer | Demospongiae |
| 24 | *Ancylomenes pedersoni* (Highlight; 335 Beobachter) | 914 | 136 | native ×2 | Meer | Malacostraca |
| 25 | *Aplysina archeri* | 906 | 72 | native ×2 | Brack/Meer | Demospongiae |
| 26 | *Isostichopus badionotus* | 887 | 188 | native ×8 | Meer | Holothuroidea |
| 27 | *Cassiopea andromeda* | 861 | 1 | – | Meer | Scyphozoa |
| 28 | *Ircinia felix* | 850 | 196 | native ×7 | Brack/Meer | Demospongiae |
| 29 | *Fasciolaria tulipa* | 831 | 721 | native ×21 | Meer | Gastropoda |
| 30 | *Bartholomea annulata* | 826 | 118 | native ×2 | Meer | Hexacorallia |
| 31 | *Niphates digitalis* | 807 | 55 | native ×4 | Brack/Meer | Demospongiae |
| 32 | *Petrochirus diogenes* | 794 | 185 | native ×1 | Meer | Malacostraca |
| 33 | *Anamobaea orstedii* | 791 | 4 | native ×2 | Meer | Polychaeta |
| 34 | *Stichodactyla helianthus* | 783 | 52 | native ×2 | Meer | Hexacorallia |
| 35 | *Cerithium litteratum* | 757 | 889 | native ×2 | Meer | Gastropoda |
| 36 | *Eucidaris tribuloides* | 725 | 1073 | native ×2 | Meer | Echinoidea |
| 37 | *Aplysina cauliformis* | 723 | 173 | native ×3 | Meer | Demospongiae |
| 38 | *Holothuria mexicana* | 718 | – | native ×4 | Meer | Holothuroidea |
| 39 | *Bispira brunnea* | 694 | 6 | native ×1 | Meer | Polychaeta |
| 59 | *Astrophyton muricatum* (Highlight; 187 Beobachter) | 497 | 260 | native ×2 | Meer | Ophiuroidea |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 30 | *Bartholomea annulata* | 826 | 118 | native ×2 | Meer | Hexacorallia | ja |
| 31 | *Niphates digitalis* | 807 | 55 | native ×4 | Brack/Meer | Demospongiae | ja |
| 32 | *Petrochirus diogenes* | 794 | 185 | native ×1 | Meer | Malacostraca | ja |
| 33 | *Anamobaea orstedii* | 791 | 4 | native ×2 | Meer | Polychaeta | ja |
| 34 | *Stichodactyla helianthus* | 783 | 52 | native ×2 | Meer | Hexacorallia | ja |
| 35 | *Cerithium litteratum* | 757 | 889 | native ×2 | Meer | Gastropoda | ja |
| 36 | *Eucidaris tribuloides* | 725 | 1073 | native ×2 | Meer | Echinoidea | ja |
| 37 | *Aplysina cauliformis* | 723 | 173 | native ×3 | Meer | Demospongiae | ja |
| 38 | *Holothuria mexicana* | 718 | – | native ×4 | Meer | Holothuroidea | ja |
| 39 | *Bispira brunnea* | 694 | 6 | native ×1 | Meer | Polychaeta | ja |
| | **Grenze** | | | | | | |
| 40 | *Goniopsis cruentata* | 677 | 13 | native ×16 | Brack/Meer | ? | nein |
| 41 | *Chiton tuberculatus* | 631 | 60 | native ×4 | Meer | ? | nein |
| 42 | *Maguimithrax spinosissimus* | 631 | 105 | native ×1 | Meer | ? | nein |
| 43 | *Verongula rigida* | 611 | 59 | native ×4 | Brack/Meer | ? | nein |
| 44 | *Nerita fulgurans* | 610 | 421 | native ×3 | Meer | ? | nein |
| 45 | *Lytechinus variegatus* | 603 | 679 | native ×4 | Brack/Meer | ? | nein |
| 46 | *Strombus pugilis* | 579 | 891 | native ×21 | Meer | ? | nein |
| 47 | *Littoraria angulifera* | 575 | 542 | native ×3 | Brack/Meer | ? | nein |
| 48 | *Panulirus guttatus* | 575 | 49 | native ×21 | Meer | ? | nein |
| 49 | *Crassostrea virginica* | 572 | 114 | native ×3 | Brack/Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>868 Namen</summary>

*Zachrysia provisoria* (3790), *Liguus fasciatus* (3005), *Caracolus caracolla* (2757), *Bulimulus guadalupensis* (2588), *Hartnollius lateralis* (2099), *Lissachatina fulica* (1796), *Caracolus marginella* (1593), *Mesembrinus multilineatus* (1209), *Amphimedon nodosa* (1036), *Granodomus lima* (1033), *Leidyula floridana* (856), *Callyspongia aculeata* (847), *Orthalicus floridensis* (744), *Chionopsis intapurpurea* (620), *Parthena acutangula* (614), *Pomacea maculata* (571), *Lamarcka imbricata* (505), *Cerion incanum* (488), *Gaeotis nigrolineata* (479), *Naria turdus* (447), *Nenia tridens* (440), *Cliothosa delitrix* (429), *Cubaris murina* (414), *Volutella muricata* (372), *Minuca rapax* (356), *Siphonaria naufragum* (355), *Neopupina crocea* (339), *Subulina octona* (335), *Cerion uva* (324), *Polygyra cereolus* (322), *Dallocardia muricata* (305), *Bradybaena similaris* (301), *Megalobulimus oblongus* (276), *Bulimulus bonariensis* (275), *Otala lactea* (263), *Venezillo parvus* (255), *Stylocheilus polyomma* (251), *Neoterebra dislocata* (249), *Mesembrinus dominicus* (248), *Orthalicus undatus* (245), *Agathistoma fasciatum* (242), *Edmundsella dushia* (220), *Mesembrinus elongatus* (218), *Johnsonella fausta* (200), *Cerion striatellum* (187), *Hysteroconcha dione* (170), *Armadillidium vulgare* (166), *Hemitrochus varians* (152), *Plekocheilus glaber* (149), *Veronicella sloanii* (147), *Epilobocera sinuatifrons* (143), *Euglandina rosea* (143), *Liguus virgineus* (136), *Omalacantha bicornuta* (131), *Navanax gemmatus* (130), *Leptuca pugilator* (129), *Cinctura hunteria* (119), *Nereina punctulata* (117), *Parachondria dentata* (116), *Armases americanum* (111), *Orthalicus princeps* (109), *Calcinus verrillii* (102), *Alcadia alta* (100), *Beckianum beckianum* (98), *Mexorchestia carpenteri* (97), *Polymita picta* (96), *Felimare zebra* (93), *Creaseria morleyi* (92), *Palythoa grandiflora* (91), *Sarasinula plebeia* (91), *Orthalicus reses* (89), *Thelidomus aspera* (89), *Caracolus excellens* (88), *Prostheceraeus crozieri* (88), *Vermicularia lumbricalis* (86), *Mesembrinus liliaceus* (85), *Felimida clenchi* (83), *Helicina dysoni* (83), *Caviturritella variegata* (81), *Camachoaglaja berolina* (80), *Cerithideopsis scalariformis* (78), *Chromolaichma hemera* (78), *Caracolus sagemon* (76), *Orienthella verta* (76), *Epilobocera haytensis* (73), *Neptunazurea kempfi* (72), *Dentellaria formosa* (69), *Microceramus pontificus* (69), *Rumina decollata* (69), *Antidrymaeus sulphureus* (68), *Dondice arianeae* (67), *Elysia ellenae* (67), *Elysia jibacoaensis* (65), *Elysia pratensis* (65), *Fulguropsis pyruloides* (61), *Learchis evelinae* (61), *Camachoaglaja mariagordae* (60), *Tanychlamys indica* (60), *Helicina striata* (59), *Leptinaria unilamellata* (58), *Coelocarteria bartschi* (57), *Globivasum capitellum* (57), *Poppiana dentata* (56), *Claremontiella nodulosa* (55), *Agelas schmidtii* (54), *Kalolophus speciosus* (54), *Felimare juliae* (53), *Helicina orbiculata* (53), *Dondice freddiemercuryi* (52), *Drymonema larsoni* (52), *Helicina fasciata* (52), *Lirophora varicosa* (52), *Procambarus alleni* (52), *Actinopyga agassizii* (51), *Dondice juansanchezi* (51), *Ovachlamys fulgens* (51), *Pomacea flagellata* (51), *Cornu aspersum* (50), *Polymita muscarum* (50), *Anadara hemidesmos* (49), *Cerion tridentatum* (49), *Pleurodonte orbiculata* (49), *Dolabrifera ascifera* (48), *Pugilina tupiniquim* (48), *Pleurodonte isabella* (47), *Helicina nemoralis* (46), *Allopeas gracile* (45), *Gyroscala commutata* (45), *Neotiara nodulosa* (44), *Parachondria riisei* (44), *Bergia puertoricense* (43), *Doto curere* (42), *Cyphoma cassidyae* (40), *Nanuca leali* (40), *Callinina georgiana* (39), *Gulella bicolor* (39), *Paguristes karenae* (39), *Phallusia fragilis* (39), *Pseudochama cristella* (39), *Platysuccinea portoricensis* (37), *Poecilozonites bermudensis* (37), *Polydontes luquillensis* (37), *Pseudobiceros pardalis* (36), *Ranularia cynocephala* (36), *Tudora megacheilos* (36), *Clathria opalina* (35), *Dondice jupiteriensis* (35), *Neocyclotus dysoni* (35), *Anamobaea phyllisae* (34), *Bulbaeolidia oasis* (34), *Tayuva branneri* (34), *Antromysis cenotensis* (33), *Pomacea urceus* (33), *Fulguropsis keysensis* (32), *Haliclona zeae* (32), *Prostheceraeus floridanus* (32), *Thylacodes bermudensis* (32), *Hispaniolana crispata* (31), *Ischnoplax pectinata* (31), *Leidyula moreleti* (31), *Leptuca thayeri* (31), *Polymesoda floridana* (31), *Amphithrax verrucosus* (30), *Atya scabra* (30), *Bellactis caeruleus* (30), *Biemna trisigmata* (30), *Coryda ovumreguli* (30), *Leptuca leptodactyla* (30), *Ophiomastix wendtii* (30), *Vitta usnea* (30), *Macroceramus microdon* (29), *Mesembrinus mossi* (29), *Archachatina marginata* (28), *Elysia zemi* (28), *Conus dominicanus* (27), *Helicina platychila* (27), *Pomacea glauca* (27), *Agelas repens* (26), *Amphithrax aculeatus* (26), *Chelonaplysilla americana* (26), *Elysia pawliki* (26), *Helicina amoena* (26), *Americhiton zebra* (25), *Amphimedon caribica* (25), *Boriquena playa* (25), *Chioneryx pygmaea* (25), *Pleurehdera vialactea* (25), *Pseudoceros rawlinsonae* (25), *Villosa amygdalum* (25), *Atya lanipes* (24), *Coryda alauda* (24), *Montfortia emarginata* (24), *Plekocheilus coloratus* (24), *Minuca burgersi* (23), *Tytthosoceros mopsus* (23), *Vansoestia caribensis* (23), *Xibalbanus tulumensis* (23), *Eurycratera jamaicensis* (22), *Hydrozoanthus tunicans* (22), *Orthalicus maracaibensis* (22), *Praticolella mexicana* (22), *Tudora aurantia* (22), *Agathistoma viridulum* (21), *Diplosolenodes occidentalis* (21), *Mesembrinus emeus* (21), *Panderevela* (21), *Viana regina* (21), *Choanopomops largillierti* (20), *Dulcerana cubaniana* (20), *Ligia simoni* (20), *Phyllamphion gundlachi* (20), *Cepolella definita* (19), *Dercitus luteus* (19), *Euconulus fulvus* (19), *Halotudora kuesteri* (19), *Hyrtios caracasensis* (19), *Lamelliconcha circinata* (19), *Neocyclotus rugatus* (19), *Praticolella griseola* (19), *Echinolittorina jamaicensis* (18), *Forcepia colonensis* (18), *Macroceramus signatus* (18), *Mesembrinus vincentinus* (18), *Omalonyx unguis* (18), *Pseudoceros bicolor* (18), *Teleophrys ruber* (18), *Thuridilla malaquita* (18), *Cochlicella barbara* (17), *Dragmacidon lunaecharta* (17), *Hydrozoanthus antumbrosus* (17), *Palaemonella americana* (17), *Pleurodonte incerta* (17), *Polybranchia schmekelae* (17), *Polymita venusta* (17), *Antillogorgia americana* (16), *Helicina convexa* (16), *Helicina phasianella* (16), *Lucidella vinosa* (16), *Metopaulias depressus* (16), *Pellicula depressa* (16), *Pleurodonte josephinae* (16), *Polygyra plana* (16), *Porcellio lamellatus* (16), *Procambarus fallax* (16), *Prosuberites carriebowensis* (16), *Amphibulima patula* (15), *Antidrymaeus stramineus* (15), *Antillipecten antillarum* (15), *Haplosyllis gula* (15), *Laevicaulis alte* (15), *Melibe arianeae* (15), *Pleurodonte parilis* (15), *Taenioraphe leucorhaphe* (15), *Antidrymaeus multifasciatus* (14), *Cerberilla potiguara* (14), *Clathrolucina costata* (14), *Lithopoma brevispina* (14), *Phrontis alba* (14), *Plekocheilus aurissileni* (14), *Rhodonyx rubescens* (14), *Voluta bonay* (14), *Zophos concolor* (14), *Antillogorgia bipinnata* (13), *Cepolis squamosa* (13), *Diplopoma crenulatum* (13), *Diplopoma decussatum* (13), *Doto fluctifraga* (13), *Helicina viridis* (13), *Hoplometopus antillensis* (13), *Limicolaria aurora* (13), *Palaemon paludosus* (13), *Rudmania grahami* (13), *Spinoaglaja petra* (13), *Unomia stolonifera* (13), *Agathistoma lividomaculatum* (12), *Americardia guppyi* (12), *Aperostoma translucidum* (12), *Armases roberti* (12), *Atya innocous* (12), *Brachypodella riisei* (12), *Crella brasiliensis* (12), *Dentellaria sloaneana* (12), *Filellum bouvetensis* (12), *Helicina rhodostoma* (12), *Isostichopus maculatus* (12), *Jasypitar fulminatus* (12), *Marsupina bufo* (12), *Pleurodonte discolor* (12), *Pyura torpida* (12), *Streptartemon glaber* (12), *Venezillo culebrae* (12), *Xestospongia caminata* (12), *Fulguropsis spirata* (11), *Halotudora aripensis* (11), *Levicepolis nemoralina* (11), *Notaulax nudicollis* (11), *Typhlatya pearsei* (11), *Anilocra brillae* (10), *Bulimulus unicolor* (10), *Coloniconcha prima* (10), *Conasprella bermudensis* (10), *Deroceras laeve* (10), *Discosoma neglecta* (10), *Felimare alaini* (10), *Hispaniolana dominicensis* (10), *Neoernsta rocasensis* (10), *Oxynoe ilani* (10), *Stenoniscus nestori* (10), *Zachrysia guanensis* (10), *Acanthochitona lata* (9), *Aegires corrugatus* (9), *Axinella digitiformis* (9), *Clathrina lutea* (9), *Mesembrinus sallei* (9), *Microceramus concisus* (9), *Plakortis symbiotica* (9), *Pusia dermestina* (9), *Veronicella tenax* (9), *Zachrysia auricoma* (9), *Bergia catenularis* (8), *Brachypodella portoricensis* (8), *Brachypodella speluncae* (8), *Clathria bulbotoxa* (8), *Clibanarius symmetricus* (8), *Forcepia trilabis* (8), *Helicina foveata* (8), *Iridonida pusilla* (8), *Lacteoluna selenina* (8), *Lucerna mora* (8), *Mcleania darlingtoni* (8), *Mesembrinus aureolus* (8), *Minuca vocator* (8), *Notocomplana ferruginea* (8), *Parmarion martensi* (8), *Patera appressa* (8), *Potamocarcinus roatensis* (8), *Pseudopapyridea semisulcata* (8), *Sinanodonta pacifica* (8), *Achelous anceps* (7), *Antillogorgia acerosa* (7), *Austromacoma constricta* (7), *Bulimulus lherminieri* (7), *Carminodoris hansrosaorum* (7), *Cerion pannosum* (7), *Daedalochila uvulifera* (7), *Doto cangas* (7), *Echinaster paucispinus* (7), *Glyphepithema floridana* (7), *Laevaricella glabra* (7), *Leptuca speciosa* (7), *Leukoma pectorina* (7), *Moreiradromia antillensis* (7), *Odontodactylus havanensis* (7), *Oscarella minka* (7), *Plagioptycha musicola* (7), *Pleurehdera nebula* (7), *Polymita versicolor* (7), *Reductoniscus costulatus* (7), *Succinea bermudensis* (7), *Telmatactis vernonia* (7), *Teralatirus festivus* (7), *Typhlatya mitchelli* (7), *Angustassiminea succinea* (6), *Armadilloniscus luisi* (6), *Aspiculortis garifuna* (6), *Cepolis boriquenae* (6), *Ctenorillo tuberosus* (6), *Delphinonaias largillierti* (6), *Diplopoma candeanum* (6), *Drymaeus serperastrum* (6), *Epilobocera wetherbeei* (6), *Guppya gundlachii* (6), *Isocheles sawayai* (6), *Labyrinthus otis* (6), *Lucerna lamarckii* (6), *Mesembrinus broadwayi* (6), *Mesochaetopterus stinapa* (6), *Naticarius cayennensis* (6), *Pegophysema schrammi* (6), *Plakina nathaliae* (6), *Pleurodonte pachygastra* (6), *Tudora rupis* (6), *Venezillo clausus* (6), *Venezillo pisum* (6), *Zophos alticola* (6), *Acanthoniscus richardsonae* (5), *Aplysia ghanimii* (5), *Averellia coactiliata* (5), *Belocaulus angustipes* (5), *Brachypodella dubia* (5), *Brachypodella subtilis* (5), *Cerion watlingense* (5), *Chondropoma schaliei* (5), *Decoradrillia pulchella* (5), *Dentimargo eburneola* (5), *Epilobocera cubensis* (5), *Euglandina ghiesbreghti* (5), *Helicina flavida* (5), *Helicina oweniana* (5), *Helicina umbonata* (5), *Laevaricella interrupta* (5), *Mastoniaeforis turristhomae* (5), *Mayaweckelia cenoticola* (5), *Monoplex krebsii* (5), *Parhippolyte antiguensis* (5), *Pomacea diffusa* (5), *Pseudobiceros caribbensis* (5), *Rudmania fentoni* (5), *Stenogyra terebraster* (5), *Stramonita brasiliensis* (5), *Succinea floridana* (5), *Tamayoa decolorata* (5), *Trichodiscina hinkleyi* (5), *Tudorisca rosenbergiana* (5), *Vagavarix portoricensis* (5), *Voluta caquetio* (5), *Areopaguristes hummi* (4), *Atlantilux puella* (4), *Autocoptis argpihrix* (4), *Brachypodella trinitaria* (4), *Caracolus carinatus* (4), *Cerion casablancae* (4), *Chrysaora chesapeakei* (4), *Cochlodinella poeyana* (4), *Conus maya* (4), *Doris acerico* (4), *Elumoides* (4), *Ercolania selva* (4), *Hermaea cubana* (4), *Hispaniolana obliterata* (4), *Jeanneretia bicincta* (4), *Limacus flavus* (4), *Lucerna lucerna* (4), *Lygdamis wirtzi* (4), *Nanuca alboviridis* (4), *Parachondria lineolata* (4), *Parachondria trachyderma* (4), *Pleurodonte dentiens* (4), *Pseudobalea dominicensis* (4), *Pusia histrio* (4), *Sagittalia pulcherrima* (4), *Stygiomysis cokei* (4), *Tayloria kibweziensis* (4), *Trichodactylus quinquedentatus* (4), *Typhlopseudothelphusa acanthochela* (4), *Utterbackiana couperiana* (4), *Venezillo ramsdeni* (4), *Vokesula limatula* (4), *Abbottella moreletiana* (3), *Achelous forceps* (3), *Agathistoma hotessierianum* (3), *Alcadia hjalmarsoni* (3), *Allopeas micra* (3), *Amphicyclotulus beauianus* (3), *Anthopleura pallida* (3), *Antillogorgia rigida* (3), *Arenabbottella urbana* (3), *Armatoplana divae* (3), *Caracolus insititia* (3), *Carminodoris madibenthos* (3), *Cerion pillsburyi* (3), *Chioneryx grus* (3), *Chondropoma pictum* (3), *Coelotrochus viridis* (3), *Copidaster cavernicola* (3), *Costasiella arenaria* (3), *Costasiella patricki* (3), *Cubaris flavobrunnea* (3), *Dentellaria peracutissima* (3), *Dentellaria perplexa* (3), *Deroceras reticulatum* (3), *Dryptus moritzianus* (3), *Dulcerana granularis* (3), *Elysia corinneae* (3), *Elysia orientalis* (3), *Emoda sagraiana* (3), *Epilobocera gilmanii* (3), *Euglandina fosteri* (3), *Eulimnadia cylindrova* (3), *Felimare fortunensis* (3), *Gibberula dosmosquises* (3), *Haliclona plakophila* (3), *Helicina adspersa* (3), *Helicina rostrata* (3), *Hemitrochus graminicola* (3), *Hyalella cenotensis* (3), *Hyalella maya* (3), *Hyalella wakulla* (3), *Hydra viridissima* (3), *Idioplana atlantica* (3), *Lepidochitona pseudoliozonis* (3), *Leptarionta trigonostoma* (3), *Lucerna chemnitziana* (3), *Lucidella caldwelli* (3), *Lysmata jundalini* (3), *Macrobrachium lucifugum* (3), *Macroceramus parallelus* (3), *Melaniella gracillima* (3), *Mellita tenuis* (3), *Mieniplotia scabra* (3), *Myrianida pachycera* (3), *Neopupina curta* (3), *Niphates arenata* (3), *Oithona* (3), *Olivella esther* (3), *Petricolaria serrata* (3), *Plakinastrella microspiculifera* (3), *Poecilozonites circumfirmatus* (3), *Polygyra septemvolva* (3), *Polymita brocheri* (3), *Proceraea janetae* (3), *Psammotella cruenta* (3), *Sertularella speciosa* (3), *Stenogyra salleanus* (3), *Strengeriana taironae* (3), *Streptostyla* (3), *Succinea campestris* (3), *Triops longicaudatus* (3), *Venezillo pearsei* (3), *Venezillo venustus* (3), *Volvarina beyerleana* (3), *Zachrysia bayamensis* (3), *Zachrysia trinitaria* (3), *Zoanthus solanderi* (3), *Alcadia aurantia* (2), *Alcadia schrammi* (2), *Amphiatlantica sulensoni* (2), *Amphicyclotus* (2), *Anodontites leotaudi* (2), *Antidrymaeus immaculatus* (2), *Archierato maugeriae* (2), *Arenabbottella sosuaensis* (2), *Bivetopsia rugosa* (2), *Boninia antillarum* (2), *Brachypodella dominicensis* (2), *Brachypodella pallida* (2), *Cerion glans* (2), *Cerion martinianum* (2), *Cerithideopsis costata* (2), *Chatziplana grubei* (2), *Chondropomella magnifica* (2), *Circulus angulatus* (2), *Clypeaster luetkeni* (2), *Colobostylus albus* (2), *Colobostylus bronnii* (2), *Conasprella allamandi* (2), *Conus alainallaryi* (2), *Conus guanahacabibensis* (2), *Conus tranthami* (2), *Cuboleacina solidula* (2), *Darwinella muelleri* (2), *Dentellaria valida* (2), *Diplopoma rigidulum* (2), *Distorsio mcgintyi* (2), *Enchiridium periommatum* (2), *Epilobocera gertraudae* (2), *Euthyonidiella occidentalis* (2), *Eutrochatella costata* (2), *Gastrocopta pellucida* (2), *Gastrocopta servilis* (2), *Glyptemoda torrei* (2), *Helicina funcki* (2), *Helicina gabbi* (2), *Helicina neritella* (2), *Hemisinus lineolatus* (2), *Hemitrochus constatior* (2), *Hemitrochus riveroi* (2), *Hojeda inaguensis* (2), *Hypolobocera bouvieri* (2), *Hysteroconcha lupanaria* (2), *Labyrinthus uncigerus* (2), *Leidyula portoricensis* (2), *Leptotrichus panzerii* (2), *Lucidella ignicoma* (2), *Lucidella striatula* (2), *Marseniotta perspicua* (2), *Mastigias* (2), *Microceramus bonairensis* (2), *Microceramus guanicanus* (2), *Microthelphusa odaelkae* (2), *Milax gagates* (2), *Neopupina hjalmarsoni* (2), *Neoterebra glossema* (2), *Nephronaias ravistella* (2), *Notobryon caribbaeum* (2), *Notopygos caribea* (2), *Octomarginula ostheimerae* (2), *Olea hensoni* (2), *Opisthosiphon simpsoni* (2), *Pachychilus lacustris* (2), *Pallifera fosteri* (2), *Parachondria blauneri* (2), *Parachondria columna* (2), *Phrontis polygonata* (2), *Phyllognathopus* (2), *Plekocheilus aurissciuri* (2), *Pleurodonte guadeloupensis* (2), *Pleurodonte hippocastanum* (2), *Pleurodonte lychnuchus* (2), *Plexaurella rastrera* (2), *Procambarus niveus* (2), *Procambarus pilosimanus* (2), *Proserpina depressa* (2), *Pseudarmadillo vansicklei* (2), *Pseudoceros bolool* (2), *Pupoides modicus* (2), *Pyrgodomus microdinus* (2), *Rectoleacina cubaniana* (2), *Septa occidentalis* (2), *Simpulopsis corrugata* (2), *Succinea guatemalensis* (2), *Talitroides alluaudi* (2), *Tellinella mexicana* (2), *Thelidomus cognata* (2), *Thysanozoon raphaeli* (2), *Trochomodulus carchedonius* (2), *Tulumella unidens* (2), *Typhlatya dzilamensis* (2), *Varicella burringtonbakeri* (2), *Varicella leucozonias* (2), *Venezillo booneae* (2), *Vertigo bermudensis* (2), *Xenopoma aguayoi* (2), *Alanbeuella corrugata* (1), *Alcadia hollandi* (1), *Alcadia nitida* (1), *Alcadia spectabilis* (1), *Allopeas clavulinum* (1), *Alpheus richardsoni* (1), *Ambigolimax valentianus* (1), *Americardia columbella* (1), *Ameritella versicolor* (1), *Amphiatlantica marcuzzi* (1), *Amphibulima pardalina* (1), *Amphicyclotulus amethystinus* (1), *Amphicyclotulus martinicensis* (1), *Amphicyclotulus rufescens* (1), *Amphithrax hemphilli* (1), *Anamathia hystrix* (1), *Annularia fimbriatula* (1), *Annularia lincina* (1), *Anodontites tortilis* (1), *Anoma levis* (1), *Antidrymaeus inusitatus* (1), *Antidrymaeus pinchoti* (1), *Apoma chemnitzianum* (1), *Arenabbottella rosaliae* (1), *Armadillidium nasatum* (1), *Armases angustipes* (1), *Atlantilux albocincta* (1), *Atlantilux sykesi* (1), *Babelomurex scalariformis* (1), *Bathynomus yucatanensis* (1), *Brachypodella costata* (1), *Buchnerillo neotropicalis* (1), *Bulimulus dysoni* (1), *Bulimulus fraterculus* (1), *Bulimulus tenuissimus* (1), *Busycoarctum coarctatum* (1), *Canthocamptinae* (1), *Caracolus lowei* (1), *Caribodillo martinicensis* (1), *Caviturritella leucostoma* (1), *Cepaea nemoralis* (1), *Cepolis chocolata* (1), *Cerion nana* (1), *Chaceus guajiraensis* (1), *Cheilea americana* (1), *Chloeia amphora* (1), *Chondropoma rufilabre* (1), *Chondropometes vignalense* (1), *Chondropomium sardonyx* (1), *Chondropomium weinlandi* (1), *Chondrothyra pudica* (1), *Clathrina aphrodita* (1), *Clydonopoma pumilum* (1), *Clypeolum latissimum* (1), *Coelocentrum fistulare* (1), *Coenobita compressus* (1), *Colobostylus humphreysianus* (1), *Conasprella arawak* (1), *Conasprella verrucosa* (1), *Conasprella wendrosi* (1), *Conus belizeanus* (1), *Conus colombi* (1), *Corbicula largillierti* (1), *Crocidopoma orbellum* (1), *Cuzcodinella oryx* (1), *Cyclestheria hislopi* (1), *Cysticopsis pemphigodes* (1), *Dendrodoris karukeraensis* (1), *Dentellaria bronni* (1), *Dentellaria obesa* (1), *Deroceras invadens* (1), *Diploexochus echinatus* (1), *Diplopoma aguadillense* (1), *Diplopoma sulculosum* (1), *Drepanotrema surinamense* (1), *Dryptus marmoratus* (1), *Echinaster guyanensis* (1), *Edenttellina caribbea* (1), *Endoxocrinus parrae* (1), *Epialtus elongatus* (1), *Euglandina cylindracea* (1), *Euglandina striata* (1), *Eunice* (1), *Eutrochatella nobilis* (1), *Eutrochatella tankervillii* (1), *Excorallana antillensis* (1), *Farcimen guanense* (1), *Felimare samueli* (1), *Ferrissia californica* (1), *Fulguropsis plagosa* (1), *Gastrocopta rupicola* (1), *Geodia tylastra* (1), *Glyptograpsus jamaicensis* (1), *Goniodoridella picoensis* (1), *Gyraxis sericata* (1), *Gyroscala rupicola* (1), *Halotudora gruneri* (1), *Harpacticus* (1), *Helicina antillarum* (1), *Helicina gemma* (1), *Helicina prasinata* (1), *Hemiliostraca auricincta* (1), *Hemitrochus gallopavonis* (1), *Hemitrochus hendersoni* (1), *Hesione praetexta* (1), *Hispaniolana angustata* (1), *Hojeda boothiana* (1), *Insularorchestia monodi* (1), *Ischioscia variegata* (1), *Isoaulactinia hespervolita* (1), *Janolus costacubensis* (1), *Jeanneretia parraiana* (1), *Jorunna davidbowieii* (1), *Kankelibranchus alhenae* (1), *Latirus* (1), *Leidyula trichroma* (1), *Lepidopa dexterae* (1), *Leptuca cumulanta* (1), *Leptuca panacea* (1), *Leucozonia cerata* (1), *Leukoma grata* (1), *Levicepolis dermatina* (1), *Lipkemenes lanipes* (1), *Lissembryon dilatatus* (1), *Lucerna bainbridgii* (1), *Lucidella lirata* (1), *Luidia lawrencei* (1), *Marevalvata tricarinata* (1), *Megalomastoma antillarum* (1), *Megalomastoma verruculosum* (1), *Melanella amblytera* (1), *Mesembrinus binominis* (1), *Microeuraphia rhizophorae* (1), *Microprosthema dimitrisorum* (1), *Minuca mordax* (1), *Minyorhyncha crassa* (1), *Modulus honkerorum* (1), *Monoplex tranquebaricus* (1), *Mycetopoda siliquosa* (1), *Mytella strigata* (1), *Nenisca bartschi* (1), *Neosubulina harterti* (1), *Neoterebra concava* (1), *Neoterebra protexta* (1), *Neoterebra vinosa* (1), *Novodinia antillensis* (1), *Oleacina cyanozoaria* (1), *Oleacina subulata* (1), *Opalia moerchiana* (1), *Oudardia iris* (1), *Pachychilus glaphyrus* (1), *Pachychilus indiorum* (1), *Pachychilus largillierti* (1), *Palaemon pandaliformis* (1), *Pallifera dorsalis* (1), *Parachondria gnota* (1), *Parachondria graminosa* (1), *Parachondria maritima* (1), *Parachondria santacruzensis* (1), *Parhippolyte sterreri* (1), *Petromica ciocalyptoides* (1), *Pfeiffericoptis sinistra* (1), *Phaenocelis peleca* (1), *Phylliroe lichtensteinii* (1), *Plagioptycha strumosa* (1), *Plakina cyanorosea* (1), *Planorbarius corneus* (1), *Plekocheilus argenteus* (1), *Plekocheilus aulacostylus* (1), *Plekocheilus distortus* (1), *Plekocheilus euryomphalus* (1), *Plekocheilus quadricolor* (1), *Plekocheilus sinuatus* (1), *Polymita sulphurosa* (1), *Pomacea cumingii* (1), *Potamocarcinus hartmanni* (1), *Potamocarcinus lobulatus* (1), *Potamocarcinus richmondi* (1), *Procambarus cubensis* (1), *Procaris mexicana* (1), *Prosthiostomum utarum* (1), *Protiaropsis anonyma* (1), *Protoglyptus luciae* (1), *Prunum succineum* (1), *Pseudarmadillo bidentatus* (1), *Pseudarmadillo maiteae* (1), *Pseudobiceros splendidus* (1), *Pseudomadrepora carolina* (1), *Pseudopusula antillarum* (1), *Ptychopatula dioscoricola* (1), *Pupisoma macneilli* (1), *Pusia epiphanea* (1), *Pusia exigua* (1), *Pusia monilifera* (1), *Pusia variata* (1), *Pylopaguridium markhami* (1), *Racekiela andina* (1), *Raillietiella orientalis* (1), *Retusa* (1), *Rhizophysa eysenhardtii* (1), *Rolleia oberi* (1), *Saccella acuta* (1), *Sagda grandis* (1), *Sagittalia catenata* (1), *Scolanthus curacaoensis* (1), *Serratina aequistriata* (1), *Sesarma bidentatum* (1), *Sesarma cookei* (1), *Sheldonella bisulcata* (1), *Sinistrofulgur perversum* (1), *Speleonectes gironensis* (1), *Sphaerium incurvum* (1), *Spinoaglaja aeci* (1), *Spongia anclotea* (1), *Streptartemon deformis* (1), *Strophina laterradii* (1), *Stylochoplana sisalensis* (1), *Succinea approximans* (1), *Succinea unicolor* (1), *Sylviocarcinus piriformis* (1), *Synarmadillo ruthveni* (1), *Tampaella mera* (1), *Teinostoma brankovitsi* (1), *Teralatirus roboreus* (1), *Tetrentodon philippianus* (1), *Tomostele musaecola* (1), *Trichorhina biocellata* (1), *Trochomodulus calusa* (1), *Tudora fossor* (1), *Tuluweckelia cernua* (1), *Turbo sazae* (1), *Turritella attenuata* (1), *Ustronia acuminata* (1), *Venezillo brevispinis* (1), *Venezillo grenadensis* (1), *Venezillo soyatlanensis* (1), *Ventrilia tenera* (1), *Vermetus irregularis* (1), *Vitta clenchi* (1), *Vitta meleagris* (1), *Volvidens tichostoma* (1), *Yagerocaris cozumel* (1), *Zachrysia microstoma* (1), *Zancleopsis cabela* (1), *Zophos baudoni* (1)

</details>

## Nicht aufgelöste Namen der Reihenfolge-Quelle

Die Referenz-DB der App kennt diese Namen nicht; die App fände sie auch nicht.

| Name | iNat |
|---|---|
| *Parachromis multifasciatus* | 21 |
| *Saxatilia frenata* | 20 |
| *Micropterus nigricans* | 16 |
| *Hiatirhaphis cascajalensis* | 13 |
| *Saxatilia saxatilis* | 11 |
| *Eretmobrycon scleroparius* | 7 |
| *Poecilia zonata* | 5 |
| *Acyrtus nudus* | 4 |
| *Eretmobrycon emperador* | 4 |
| *Brevidens striatus* | 3 |
| *Poecilia dominicensis* | 3 |
| *Cynodonichthys pivijay* | 2 |
| *Lophiosilurus apurensis* | 2 |
| *Arapaima* | 1 |
| *Hiatirhaphis parismina* | 1 |
| *Lasiancistrus wiwa* | 1 |
| *Octopus taganga* | 1 |
| *Paroctopus mercatoris* | 1 |
| *Pimelodus yuma* | 1 |
| *Saxatilia alta* | 1 |
| *Squatina* | 1 |
