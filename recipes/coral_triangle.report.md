# Bericht: Korallendreieck (`recipes/coral_triangle.json`)

Erzeugt von `scripts/build_deck.py`. Daten bestimmen die Reihenfolge, Verbreitungsdaten und Führer bestätigen das Vorkommen, die Highlights sind von Hand gewählt.

- Referenz-DB: v3 (FishBase v26.06, SeaLifeBase v26.06)
- Salz/Süß: FishBase/SeaLifeBase v25.04 (species.parquet)
- iNaturalist: 3082 Taxa (Seiten: 7)
- OBIS: 6028 Arten mit Nachweisen außer iNaturalist
- Bild: https://upload.wikimedia.org/wikipedia/commons/thumb/d/d3/Coral_in_Raja_Ampat.jpg/330px-Coral_in_Raja_Ampat.jpg — Akbar raf, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Coral_in_Raja_Ampat.jpg

## Gebiete

- iNaturalist: Indonesia (6966), Philippines (6873), Sabah, MY (13134), Papua New Guinea (7013), East Timor (10314), Solomon Islands (7081)
- OBIS: Indonesien und Osttimor (Rechteck; schließt Malakkastraße und Nordborneo ein), Philippinen und Sabah nördlich 6° N, Papua-Neuguinea und Salomonen (Rechteck; schließt die Torres-Straße ein)
- FishBase/SeaLifeBase-Verbreitung: 360, 608, 458, 598, 598A, 626, 090

## Übersicht

- Arten der Reihenfolge-Quelle, aufgelöst: 3021; nicht aufgelöst: 41
- ausgeschlossen: 1486
  - zu wenige Nachweise: 841
  - kein Meeresfisch: 516
  - zu klein: 121
  - nur tiefer als die Tauchgrenze: 8
- Kandidaten nach den Filtern: 1535
- Deck: 158 Arten (Level 1: 48, Level 2: 60, Level 3: 50); Umfang laut Rezept 40/60/50 plus Highlights
- Highlights: 8 im Deck, 0 verworfen

## Zu entscheiden

Keine Warnungen.

## Hinweise: Namen

Diese Arten führt das Deck nicht unter dem bevorzugten Namen der Referenz-DB, sondern unter dem der Quelle, bei iNaturalist unter dem, unter dem sie in der Region zählt. Nichts zu entscheiden: Die App löst jeden davon über die Synonyme der Referenz-DB zur selben Art auf.

| Name im Deck | Subdeck | Referenz-DB |
|---|---|---|
| *Concholabrus fasciatus* | level-2 | *Cheilinus fasciatus* |
| *Pteraeolidia semperi* | invertebrates | *Pteraeolidia ianthina* |
| *Acanthaster solaris* | invertebrates | *Acanthaster planci* |

## Verworfene Highlights

Keine.

## iNaturalist-Namen zugeordnet

Laut `recipes/inat_names.json`: iNaturalist nennt die Art anders als die Referenz-DB; die Zählung kommt zu der der Referenz-DB-Art.

| iNaturalist | Referenz-DB | iNat | Art | Beleg |
|---|---|---|---|---|
| *Ascarosepion pfefferi* | *Metasepia pfefferi* | 638 | Umbenennung | https://www.inaturalist.org/taxon_changes/131489 |
| *Pseudanthias cheirospilos* | *Pseudanthias squamipinnis* | 564 | Abspaltung | https://www.inaturalist.org/taxon_changes/147467 |
| *Coris schroederii* | *Coris batuensis* | 375 | Abspaltung | https://www.inaturalist.org/taxon_changes/157302 |
| *Eviotops atriventris* | *Eviota atriventris* | 328 | Umbenennung | https://www.inaturalist.org/taxon_changes/178886 |
| *Ascarosepion bandense* | *Sepia bandensis* | 253 | Umbenennung | https://www.inaturalist.org/taxon_changes/131481 |
| *Eviotops sebreei* | *Eviota sebreei* | 227 | Umbenennung | https://www.inaturalist.org/taxon_changes/178922 |
| *Ascarosepion papuense* | *Sepia papuensis* | 187 | Umbenennung | https://www.inaturalist.org/taxon_changes/131455 |
| *Eviotops bifasciatus* | *Eviota bifasciata* | 96 | Umbenennung | https://www.inaturalist.org/taxon_changes/178889 |
| *Pinnoctopus luteus* | *Callistoctopus luteus* | 69 | Umbenennung | https://www.inaturalist.org/taxon_changes/172616 |
| *Eviotops prasites* | *Eviota prasites* | 63 | Umbenennung | https://www.inaturalist.org/taxon_changes/178916 |
| *Eviotops ancora* | *Eviota ancora* | 51 | Umbenennung | https://www.inaturalist.org/taxon_changes/178883 |
| *Eviotops nigriventris* | *Eviota nigriventris* | 49 | Umbenennung | https://www.inaturalist.org/taxon_changes/178908 |
| *Eviotops sigillatus* | *Eviota sigillata* | 44 | Umbenennung | https://www.inaturalist.org/taxon_changes/178924 |
| *Eviotops longirostris* | *Eviota longirostris* | 16 | Umbenennung | https://www.inaturalist.org/taxon_changes/178903 |
| *Pinnoctopus aspilosomatis* | *Callistoctopus aspilosomatis* | 12 | Umbenennung | https://www.inaturalist.org/taxon_changes/172611 |
| *Eviotops raja* | *Eviota raja* | 12 | Umbenennung | https://www.inaturalist.org/taxon_changes/178919 |
| *Eviota bryozophila* | *Sueviota bryozophila* | 12 | Umbenennung | https://www.inaturalist.org/taxon_changes/178948 |
| *Eviotops shimadai* | *Eviota shimadai* | 11 | Umbenennung | https://www.inaturalist.org/taxon_changes/178923 |
| *Eviotops brahmi* | *Eviota brahmi* | 8 | Umbenennung | https://www.inaturalist.org/taxon_changes/178891 |
| *Eviotops rubriceps* | *Eviota rubriceps* | 8 | Umbenennung | https://www.inaturalist.org/taxon_changes/178920 |
| *Eviota lachneri* | *Sueviota lachneri* | 7 | Umbenennung | https://www.inaturalist.org/taxon_changes/178945 |
| *Acanthosepion recurvirostrum* | *Sepia recurvirostra* | 6 | Umbenennung | https://www.inaturalist.org/taxon_changes/131450 |
| *Eviotops bellus* | *Eviota bella* | 6 | Umbenennung | https://www.inaturalist.org/taxon_changes/178888 |
| *Eviotops imitatus* | *Eviota imitata* | 5 | Umbenennung | https://www.inaturalist.org/taxon_changes/178898 |
| *Eviotops punyit* | *Eviota punyit* | 4 | Umbenennung | https://www.inaturalist.org/taxon_changes/178918 |
| *Eviotops oculineatus* | *Eviota oculineata* | 2 | Umbenennung | https://www.inaturalist.org/taxon_changes/178909 |
| *Pinnoctopus ornatus* | *Callistoctopus ornatus* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/172615 |
| *Eviotops spilotus* | *Eviota spilota* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/178925 |

## Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Rhincodon typus* | Der Walhai, größter Fisch der Welt, lässt sich in der Cenderawasih-Bucht und vor Oslob verlässlich beobachten. | 220 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Mobula birostris* | Der Riesenmanta ist in Raja Ampat und Komodo eine der Begegnungen, für die Taucher anreisen. | 681 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Mola alexandrini* | Der Mondfisch steigt vor Nusa Penida aus der Tiefe zu den Putzerstationen auf, ein Grund für viele Bali-Reisen. | 611 | Reihenfolge-Quelle, OBIS | Level 1 |
| *Hippocampus bargibanti* | Das Zwergseepferdchen lebt getarnt auf Gorgonien und ist das Sinnbild des Makrotauchens in der Region. | – | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Synchiropus splendidus* | Der Mandarinfisch balzt in der Dämmerung, ein Pflichttauchgang in Lembeh und Anilao. | 218 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Hemiscyllium freycineti* | Der Raja-Ampat-Epaulettenhai läuft nachts mit den Flossen über den Riffboden und kommt nur in Westpapua vor. | 420 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Metasepia pfefferi* | Die Prachtsepia wandert in Warnfarben über den Sand und ist ein Ziel jedes Muck-Dive. | 95 | Reihenfolge-Quelle, Verbreitung | Level 1 |
| *Wunderpus photogenicus* | Der Wunderpus ist der gestreifte Krake, wegen dem viele Taucher nach Lembeh kommen. | 253 | Reihenfolge-Quelle, Verbreitung | Level 1 |

## Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 158/158 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 85/158 (54 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/158 (0 %)
- Familien ohne Volksnamen `de`: 7/46 (15 %): *Anthiadidae*, *Cheloniidae*, *Epinephelidae*, *Loliginidae*, *Mobulidae*, *Octopodidae*, *Sepiidae*
- Familien ohne Volksnamen `en`: 0/46 (0 %)

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „krake“: *Octopus cyanea*, *Amphioctopus marginatus*
- gleicher Volksname `de` „Lippfisch“: *Coris gaimard*, *Choerodon anchorago*
- gleicher Volksname `de` „Schnapper“: *Macolor macularis*, *Lutjanus decussatus*

## Deck

Spalten: Rang unter den Kandidaten, Zählung der Reihenfolge-Quelle (iNat), OBIS-Nachweise ohne den iNaturalist-Datensatz, Einträge der FishBase/SeaLifeBase-Verbreitung in den Rezept-Regionen (~~durchgestrichen~~: Eintrag sagt „nicht vorhanden“), Wasser laut FishBase/SeaLifeBase.

### Level 1 (48)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 1 | *Amphiprion clarkii* (835 Beobachter) | 2925 | 398 | native ×6 | Meer |
| 2 | *Chelonia mydas* (1223 Beobachter) | 2830 | 2972 | native ×6 | Meer |
| 3 | *Amphiprion ocellaris* (920 Beobachter) | 2358 | 153 | native ×6 | Meer |
| 4 | *Arothron nigropunctatus* (766 Beobachter) | 2244 | 227 | native ×4 | Meer |
| 5 | *Zanclus cornutus* (850 Beobachter) | 2148 | 737 | native ×4 | Meer |
| 6 | *Eretmochelys imbricata* (918 Beobachter) | 1896 | 598 | native ×6 | Brack/Meer |
| 7 | *Pteropterus antennatus* (509 Beobachter) | 1599 | 353 | native ×4 | Meer |
| 8 | *Solenostomus paradoxus* (415 Beobachter) | 1595 | 39 | native ×6 | Meer |
| 9 | *Aulostomus chinensis* (626 Beobachter) | 1593 | 115 | native ×4 | Meer |
| 10 | *Pterois volitans* (570 Beobachter) | 1564 | 277 | native ×5 | Meer |
| 11 | *Dascyllus trimaculatus* (573 Beobachter) | 1538 | 634 | native ×6 | Meer |
| 12 | *Chaetodon kleinii* (532 Beobachter) | 1502 | 826 | native ×6 | Meer |
| 13 | *Ascarosepion latimanus* (509 Beobachter) | 1446 | 19 | native ×5 | Meer |
| 14 | *Canthigaster valentini* (466 Beobachter) | 1403 | 288 | native ×4 | Meer |
| 15 | *Amphiprion perideraion* (477 Beobachter) | 1349 | 264 | native ×6 | Brack/Meer |
| 16 | *Amphiprion biaculeatus* (506 Beobachter) | 1344 | 81 | native ×6 | Meer |
| 17 | *Thalassoma lunare* (449 Beobachter) | 1270 | 1004 | native ×5 | Meer |
| 18 | *Abudefduf vaigiensis* (Quelle: *Abudefduf caudobimaculatus*; 614 Beobachter) | 1239 | 368 | native ×6 | Meer |
| 19 | *Balistapus undulatus* (507 Beobachter) | 1236 | 1596 | native ×5 | Meer |
| 20 | *Pygoplites diacanthus* (473 Beobachter) | 1201 | 567 | native ×5 | Meer |
| 21 | *Taenianotus triacanthus* (418 Beobachter) | 1197 | 12 | native ×5 | Meer |
| 22 | *Plotosus lineatus* (470 Beobachter) | 1190 | 253 | native ×5 | Brack/Meer |
| 23 | *Plectorhinchus chaetodonoides* (493 Beobachter) | 1174 | 101 | native ×4 | Brack/Meer |
| 24 | *Hippocampus histrix* (348 Beobachter) | 1123 | – | native ×4 | Meer |
| 25 | *Gymnothorax thyrsoideus* (384 Beobachter) | 1116 | 44 | native ×5 | Meer |
| 26 | *Arothron mappa* (499 Beobachter) | 1112 | 10 | native ×4 | Meer |
| 27 | *Rhinomuraena quaesita* (407 Beobachter) | 1107 | – | native ×4 | Meer |
| 28 | *Balistoides viridescens* (535 Beobachter) | 1098 | 153 | native ×4 | Meer |
| 29 | *Dascyllus reticulatus* (419 Beobachter) | 1095 | 684 | native ×5 | Meer |
| 30 | *Halichoeres hortulanus* (391 Beobachter) | 1071 | 703 | native ×4 | Meer |
| 31 | *Chaetodon lunulatus* (432 Beobachter) | 1065 | 504 | native ×4 | Meer |
| 32 | *Chaetodon baronessa* (429 Beobachter) | 1063 | 597 | native ×5 | Meer |
| 33 | *Echidna nebulosa* (511 Beobachter) | 1059 | 147 | native ×5 | Meer |
| 34 | *Thalassoma hardwicke* (429 Beobachter) | 1057 | 698 | native ×5 | Meer |
| 35 | *Odonus niger* (436 Beobachter) | 1044 | 238 | native ×5 | Meer |
| 36 | *Heniochus varius* (430 Beobachter) | 1043 | 399 | native ×5 | Meer |
| 37 | *Scolopsis bilineata* (418 Beobachter) | 1035 | 585 | native ×6 | Meer |
| 38 | *Dendrochirus zebra* (381 Beobachter) | 1031 | 194 | native ×4 | Meer |
| 39 | *Ostracion cubicum* (409 Beobachter) | 999 | 107 | native ×5 | Meer |
| 40 | *Amblyglyphidodon curacao* (397 Beobachter) | 995 | 315 | native ×6 | Meer |
| 220 | *Rhincodon typus* (Highlight; 291 Beobachter) | 381 | 2892 | native ×7 | Meer |
| 681 | *Mobula birostris* (Highlight; 50 Beobachter) | 73 | 38 | native ×4 | Meer |
| 611 | *Mola alexandrini* (Highlight; 73 Beobachter) | 92 | 1 | – | Meer |
| – | *Hippocampus bargibanti* (Highlight; 426 Beobachter) | 1139 | 10 | native ×5 | Meer |
| 218 | *Synchiropus splendidus* (Highlight; 204 Beobachter) | 385 | 30 | native ×5 | Meer |
| 420 | *Hemiscyllium freycineti* (Highlight; 111 Beobachter) | 168 | 14 | native ×2 | Meer |
| 95 | *Metasepia pfefferi* (Highlight; 248 Beobachter) | 638 | – | native ×2 | Meer |
| 253 | *Wunderpus photogenicus* (Highlight; 161 Beobachter) | 335 | – | native ×6 | Meer |

### Level 2 (60)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 41 | *Gymnothorax javanicus* (394 Beobachter) | 993 | 49 | native ×5 | Meer |
| 42 | *Chaetodon vagabundus* (366 Beobachter) | 988 | 708 | native ×4 | Meer |
| 43 | *Pomacentrus moluccensis* (387 Beobachter) | 968 | 478 | native ×6 | Meer |
| 44 | *Labroides dimidiatus* (396 Beobachter) | 957 | 990 | native ×5 | Meer |
| 45 | *Macolor macularis* (339 Beobachter) | 950 | 226 | native ×7 | Meer |
| 46 | *Pomacanthus imperator* (344 Beobachter) | 928 | 94 | native ×5 | Meer |
| 47 | *Amblyglyphidodon aureus* (347 Beobachter) | 924 | 203 | native ×6 | Meer |
| 48 | *Pseudanthias huchtii* (296 Beobachter) | 924 | 442 | native ×5 | Meer |
| 49 | *Paracirrhites forsteri* (338 Beobachter) | 923 | 230 | native ×4 | Meer |
| 50 | *Acanthurus lineatus* (420 Beobachter) | 896 | 1278 | native ×6 | Meer |
| 51 | *Amphiprion frenatus* (340 Beobachter) | 887 | 46 | native ×3 | Meer |
| 52 | *Mobula alfredi* (540 Beobachter) | 880 | 17 | native ×2 | Süß/Meer |
| 53 | *Octopus cyanea* (394 Beobachter) | 866 | 31 | native ×6 | Meer |
| 54 | *Arothron hispidus* (439 Beobachter) | 862 | 242 | native ×5 | Brack/Meer |
| 55 | *Antennarius pictus* (237 Beobachter) | 849 | 5 | native ×3 | Meer |
| 56 | *Chlorurus bleekeri* (295 Beobachter) | 842 | 542 | native ×5 | Meer |
| 57 | *Antennarius maculatus* (286 Beobachter) | 838 | 3 | native ×4 | Meer |
| 58 | *Ostracion meleagris* (385 Beobachter) | 835 | 96 | native ×4 | Meer |
| 59 | *Ctenochaetus striatus* (305 Beobachter) | 821 | 2158 | native ×5 | Meer |
| 60 | *Zebrasoma scopas* (328 Beobachter) | 819 | 1053 | native ×5 | Meer |
| 61 | *Neochirus brachyptera* (262 Beobachter) | 818 | 103 | native ×5 | Meer |
| 62 | *Hemigymnus melapterus* (354 Beobachter) | 803 | 384 | native ×5 | Meer |
| 63 | *Arothron manilensis* (360 Beobachter) | 784 | 202 | native ×5 | Brack/Meer |
| 64 | *Fistularia commersonii* (405 Beobachter) | 784 | 143 | native ×5 | Meer |
| 65 | *Cephalopholis miniata* (292 Beobachter) | 780 | 178 | native ×6 | Meer |
| 66 | *Acanthurus pyroferus* (293 Beobachter) | 777 | 847 | native ×4 | Meer |
| 67 | *Coris gaimard* (275 Beobachter) | 777 | 151 | native ×6 | Meer |
| 68 | *Concholabrus fasciatus* (354 Beobachter) | 771 | 405 | native ×5 | Meer |
| 69 | *Centropyge bicolor* (314 Beobachter) | 768 | 479 | native ×6 | Meer |
| 70 | *Antennarius commerson* (282 Beobachter) | 760 | 3 | native ×3 | Meer |
| 71 | *Carcharhinus melanopterus* (410 Beobachter) | 757 | 157 | native ×6 | Brack/Meer |
| 72 | *Chaetodon rafflesii* (340 Beobachter) | 753 | 376 | native ×4 | Brack/Meer |
| 73 | *Melichthys vidua* (Quelle: *Melichthys vidua × indicus*; 354 Beobachter) | 752 | 449 | native ×5 | Meer |
| 74 | *Dunckerocampus dactyliophorus* (284 Beobachter) | 751 | 177 | native ×3 | Meer |
| 75 | *Taeniura lymma* (403 Beobachter) | 742 | 94 | native ×6 | Meer |
| 76 | *Amphiprion polymnus* (Quelle: *Amphiprion annamensis*; 281 Beobachter) | 741 | 55 | native ×6 | Meer |
| 77 | *Gymnothorax flavimarginatus* (341 Beobachter) | 741 | 97 | native ×3 | Meer |
| 78 | *Caranx melampygus* (352 Beobachter) | 730 | 230 | native ×7 | Brack/Meer |
| 79 | *Pomacentrus coelestis* (279 Beobachter) | 714 | 486 | native ×4 | Meer |
| 80 | *Halichoeres scapularis* (272 Beobachter) | 689 | 225 | native ×6 | Meer |
| 81 | *Naso vlamingii* (294 Beobachter) | 689 | 152 | native ×5 | Meer |
| 82 | *Triaenodon obesus* (347 Beobachter) | 688 | 82 | native ×6 | Meer |
| 83 | *Abudefduf sexfasciatus* (338 Beobachter) | 682 | 94 | native ×6 | Meer |
| 84 | *Neoglyphidodon nigroris* (220 Beobachter) | 680 | 324 | native ×5 | Meer |
| 85 | *Chlorurus spilurus* (238 Beobachter) | 675 | 62 | native ×4 | Meer |
| 86 | *Lutjanus decussatus* (291 Beobachter) | 672 | 182 | native ×5 | Meer |
| 87 | *Plectorhinchus vittatus* (340 Beobachter) | 670 | 94 | native ×6 | Meer |
| 88 | *Rhinecanthus verrucosus* (381 Beobachter) | 670 | 152 | native ×6 | Meer |
| 89 | *Amphiprion sandaracinos* (317 Beobachter) | 665 | 41 | native ×6 | Meer |
| 90 | *Dascyllus aruanus* (335 Beobachter) | 662 | 305 | native ×5 | Meer |
| 91 | *Canthigaster papua* (270 Beobachter) | 651 | – | native ×5 | Meer |
| 92 | *Cirrhitichthys falco* (294 Beobachter) | 646 | 161 | native ×5 | Meer |
| 93 | *Hippocampus kuda* (263 Beobachter) | 643 | 84 | native ×6 | Brack/Meer |
| 94 | *Oxycheilinus bimaculatus* (170 Beobachter) | 643 | 357 | native ×5 | Meer |
| 96 | *Amphioctopus marginatus* (195 Beobachter) | 637 | 51 | native ×4 | Meer |
| 97 | *Cheilinus undulatus* (292 Beobachter) | 635 | 123 | native ×5 | Meer |
| 98 | *Helcogramma striata* (209 Beobachter) | 629 | 188 | native ×5 | Meer |
| 99 | *Scolopsis lineata* (312 Beobachter) | 629 | 138 | native ×6 | Meer |
| 100 | *Balistoides conspicillum* (330 Beobachter) | 627 | 46 | native ×4 | Brack/Meer |
| 101 | *Chaetodon adiergastos* (271 Beobachter) | 626 | 60 | native ×4 | Meer |

### Level 3 (50)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 102 | *Hemitaurichthys polylepis* | 623 | 99 | native ×4 | Meer |
| 103 | *Parupeneus barberinus* | 623 | 444 | native ×6 | Meer |
| 104 | *Aluterus scriptus* | 622 | 81 | native ×5 | Meer |
| 105 | *Chaetodon speculum* | 613 | 40 | native ×5 | Meer |
| 106 | *Gymnothorax fimbriatus* | 612 | 121 | native ×4 | Brack/Meer |
| 107 | *Scarus dimidiatus* | 607 | 373 | native ×6 | Brack/Meer |
| 108 | *Solenostomus cyanopterus* | 603 | 5 | native ×4 | Meer |
| 109 | *Chaetodon octofasciatus* | 602 | 143 | native ×5 | Meer |
| 110 | *Cephalopholis argus* | 601 | 368 | native ×6 | Meer |
| 111 | *Pomacanthus navarchus* | 594 | 46 | native ×5 | Meer |
| 112 | *Chaetodon melannotus* | 591 | 180 | native ×5 | Meer |
| 113 | *Chaetodontoplus mesoleucus* | 591 | 115 | native ×5 | Meer |
| 114 | *Oxycheilinus digramma* | 591 | 380 | native ×5 | Brack/Meer |
| 115 | *Scolopsis margaritifera* | 591 | 275 | native ×6 | Meer |
| 116 | *Siganus vulpinus* | 585 | 220 | native ×5 | Meer |
| 117 | *Platax pinnatus* | 584 | 87 | native ×6 | Meer |
| 118 | *Plectorhinchus lineatus* | 580 | 86 | native ×6 | Meer |
| 119 | *Forcipiger flavissimus* | 577 | 190 | native ×4 | Meer |
| 120 | *Acanthurus nigricans* (Quelle: *Acanthurus nigricans × leucosternon*) | 573 | 238 | native ×5 | Meer |
| 121 | *Bodianus mesothorax* | 573 | 276 | native ×6 | Meer |
| 122 | *Pseudanthias squamipinnis* | 572 | 256 | native ×5 | Meer |
| 123 | *Dischistodus perspicillatus* | 569 | 80 | native ×6 | Brack/Meer |
| 124 | *Platax teira* | 566 | 145 | native ×5 | Meer |
| 125 | *Chaetodon trifascialis* | 565 | 255 | native ×5 | Meer |
| 126 | *Choerodon anchorago* | 556 | 259 | native ×5 | Meer |
| 127 | *Heniochus chrysostomus* | 556 | 240 | native ×4 | Meer |
| 128 | *Parupeneus multifasciatus* | 551 | 756 | native ×5 | Meer |
| 129 | *Centropyge vrolikii* | 550 | 723 | native ×5 | Meer |
| 130 | *Lactoria fornasini* | 550 | 13 | native ×2 | Meer |
| 131 | *Synodus variegatus* | 549 | 502 | native ×4 | Meer |
| 132 | *Nemateleotris magnifica* | 548 | 71 | native ×5 | Meer |
| 133 | *Caranx sexfasciatus* | 547 | 351 | native ×7 | Süß/Brack/Meer |
| 134 | *Sepioteuthis lessoniana* | 540 | 53 | native ×6 | Brack/Meer |
| 135 | *Plectorhinchus polytaenia* | 539 | 7 | native ×5 | Meer |
| 136 | *Bodianus dictynna* | 533 | 7 | native ×6 | Meer |
| 137 | *Cheilinus chlorourus* | 529 | 277 | native ×6 | Meer |
| 138 | *Cephalopholis cyanostigma* | 520 | 247 | native ×6 | Meer |
| 139 | *Caesio caerulaurea* | 514 | 401 | native ×6 | Meer |
| 140 | *Pentapodus trivittatus* | 512 | 58 | native ×6 | Meer |
| 141 | *Pomacentrus amboinensis* | 512 | 466 | native ×5 | Meer |
| 142 | *Amblyglyphidodon leucogaster* | 511 | 215 | native ×4 | Meer |
| 143 | *Dischistodus melanotus* | 506 | 55 | native ×6 | Meer |
| 144 | *Amphiprion melanopus* | 503 | 78 | native ×5 | Meer |
| 145 | *Mirolabrichthys tuka* | 503 | 161 | native ×5 | Meer |
| 146 | *Diodon hystrix* | 500 | 44 | native ×5 | Meer |
| 147 | *Plagiotremus rhinorhynchos* | 500 | 174 | native ×5 | Meer |
| 148 | *Epinephelus merra* | 499 | 536 | native ×6 | Meer |
| 149 | *Valenciennea puellaris* | 498 | 80 | native ×5 | Meer |
| 150 | *Cymbacephalus beauforti* | 495 | – | native ×4 | Meer |
| 151 | *Sufflamen chrysopterum* | 495 | 269 | native ×4 | Meer |

## Grenzfälle

Je 10 Arten vor und nach jeder Level-Grenze, in der Reihenfolge, in der die Levels sie nehmen (Highlights ab Level 2 übersprungen).

### Level 1/2

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 31 | *Chaetodon lunulatus* (432 Beobachter) | 1065 | 504 | native ×4 | Meer | 1 |
| 32 | *Chaetodon baronessa* (429 Beobachter) | 1063 | 597 | native ×5 | Meer | 1 |
| 33 | *Echidna nebulosa* (511 Beobachter) | 1059 | 147 | native ×5 | Meer | 1 |
| 34 | *Thalassoma hardwicke* (429 Beobachter) | 1057 | 698 | native ×5 | Meer | 1 |
| 35 | *Odonus niger* (436 Beobachter) | 1044 | 238 | native ×5 | Meer | 1 |
| 36 | *Heniochus varius* (430 Beobachter) | 1043 | 399 | native ×5 | Meer | 1 |
| 37 | *Scolopsis bilineata* (418 Beobachter) | 1035 | 585 | native ×6 | Meer | 1 |
| 38 | *Dendrochirus zebra* (381 Beobachter) | 1031 | 194 | native ×4 | Meer | 1 |
| 39 | *Ostracion cubicum* (409 Beobachter) | 999 | 107 | native ×5 | Meer | 1 |
| 40 | *Amblyglyphidodon curacao* (397 Beobachter) | 995 | 315 | native ×6 | Meer | 1 |
| | **Grenze** | | | | | |
| 41 | *Gymnothorax javanicus* (394 Beobachter) | 993 | 49 | native ×5 | Meer | 2 |
| 42 | *Chaetodon vagabundus* (366 Beobachter) | 988 | 708 | native ×4 | Meer | 2 |
| 43 | *Pomacentrus moluccensis* (387 Beobachter) | 968 | 478 | native ×6 | Meer | 2 |
| 44 | *Labroides dimidiatus* (396 Beobachter) | 957 | 990 | native ×5 | Meer | 2 |
| 45 | *Macolor macularis* (339 Beobachter) | 950 | 226 | native ×7 | Meer | 2 |
| 46 | *Pomacanthus imperator* (344 Beobachter) | 928 | 94 | native ×5 | Meer | 2 |
| 47 | *Amblyglyphidodon aureus* (347 Beobachter) | 924 | 203 | native ×6 | Meer | 2 |
| 48 | *Pseudanthias huchtii* (296 Beobachter) | 924 | 442 | native ×5 | Meer | 2 |
| 49 | *Paracirrhites forsteri* (338 Beobachter) | 923 | 230 | native ×4 | Meer | 2 |
| 50 | *Acanthurus lineatus* (420 Beobachter) | 896 | 1278 | native ×6 | Meer | 2 |

### Level 2/3

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 91 | *Canthigaster papua* (270 Beobachter) | 651 | – | native ×5 | Meer | 2 |
| 92 | *Cirrhitichthys falco* (294 Beobachter) | 646 | 161 | native ×5 | Meer | 2 |
| 93 | *Hippocampus kuda* (263 Beobachter) | 643 | 84 | native ×6 | Brack/Meer | 2 |
| 94 | *Oxycheilinus bimaculatus* (170 Beobachter) | 643 | 357 | native ×5 | Meer | 2 |
| 96 | *Amphioctopus marginatus* (195 Beobachter) | 637 | 51 | native ×4 | Meer | 2 |
| 97 | *Cheilinus undulatus* (292 Beobachter) | 635 | 123 | native ×5 | Meer | 2 |
| 98 | *Helcogramma striata* (209 Beobachter) | 629 | 188 | native ×5 | Meer | 2 |
| 99 | *Scolopsis lineata* (312 Beobachter) | 629 | 138 | native ×6 | Meer | 2 |
| 100 | *Balistoides conspicillum* (330 Beobachter) | 627 | 46 | native ×4 | Brack/Meer | 2 |
| 101 | *Chaetodon adiergastos* (271 Beobachter) | 626 | 60 | native ×4 | Meer | 2 |
| | **Grenze** | | | | | |
| 102 | *Hemitaurichthys polylepis* | 623 | 99 | native ×4 | Meer | 3 |
| 103 | *Parupeneus barberinus* | 623 | 444 | native ×6 | Meer | 3 |
| 104 | *Aluterus scriptus* | 622 | 81 | native ×5 | Meer | 3 |
| 105 | *Chaetodon speculum* | 613 | 40 | native ×5 | Meer | 3 |
| 106 | *Gymnothorax fimbriatus* | 612 | 121 | native ×4 | Brack/Meer | 3 |
| 107 | *Scarus dimidiatus* | 607 | 373 | native ×6 | Brack/Meer | 3 |
| 108 | *Solenostomus cyanopterus* | 603 | 5 | native ×4 | Meer | 3 |
| 109 | *Chaetodon octofasciatus* | 602 | 143 | native ×5 | Meer | 3 |
| 110 | *Cephalopholis argus* | 601 | 368 | native ×6 | Meer | 3 |
| 111 | *Pomacanthus navarchus* | 594 | 46 | native ×5 | Meer | 3 |

### Level 3/nicht im Deck

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 142 | *Amblyglyphidodon leucogaster* | 511 | 215 | native ×4 | Meer | 3 |
| 143 | *Dischistodus melanotus* | 506 | 55 | native ×6 | Meer | 3 |
| 144 | *Amphiprion melanopus* | 503 | 78 | native ×5 | Meer | 3 |
| 145 | *Mirolabrichthys tuka* | 503 | 161 | native ×5 | Meer | 3 |
| 146 | *Diodon hystrix* | 500 | 44 | native ×5 | Meer | 3 |
| 147 | *Plagiotremus rhinorhynchos* | 500 | 174 | native ×5 | Meer | 3 |
| 148 | *Epinephelus merra* | 499 | 536 | native ×6 | Meer | 3 |
| 149 | *Valenciennea puellaris* | 498 | 80 | native ×5 | Meer | 3 |
| 150 | *Cymbacephalus beauforti* | 495 | – | native ×4 | Meer | 3 |
| 151 | *Sufflamen chrysopterum* | 495 | 269 | native ×4 | Meer | 3 |
| | **Grenze** | | | | | |
| 152 | *Thalassoma amblycephalum* | 488 | 561 | native ×5 | Meer | – |
| 153 | *Lutjanus biguttatus* | 485 | 193 | native ×7 | Meer | – |
| 154 | *Epinephelus fasciatus* | 483 | 251 | native ×6 | Brack/Meer | – |
| 155 | *Chaetodon ornatissimus* | 481 | 220 | native ×4 | Meer | – |
| 156 | *Chaetodon lunula* | 475 | 169 | native ×4 | Meer | – |
| 157 | *Cyclichthys orbicularis* | 475 | 79 | native ×4 | Meer | – |
| 158 | *Cetoscarus ocellatus* | 471 | 92 | native ×6 | Meer | – |
| 159 | *Ostracion solorense* | 471 | 12 | native ×4 | Meer | – |
| 160 | *Pomacentrus bankanensis* | 471 | 377 | native ×5 | Meer | – |
| 161 | *Sargocentron caudimaculatum* | 470 | 307 | native ×5 | Meer | – |

## Abgleich mit Führern

Das Rezept nennt keinen Führer.
## Änderungen gegenüber dem bestehenden Deck

- neu: 40: *Acropora florida*, *Acropora humilis*, *Acropora millepora*, *Cladopsammia gracilis*, *Cynarina lacrymalis*, *Diploastrea heliopora*, *Duncanopsammia peltata*, *Echinopora lamellosa*, *Euphyllia cristata*, *Euphyllia glabrescens*, *Fimbriaphyllia ancora*, *Fungia fungites*, *Galaxea fascicularis*, *Gardineroseris planulata*, *Halomitra pileus*, *Heliofungia actiniformis*, *Herpolitha limax*, *Hydnophora exesa*, *Hydnophora rigida*, *Isopora palifera*, *Leptoria phrygia*, *Lobactis scutaria*, *Merulina ampliata*, *Mycedium elephantotus*, *Mycedium robokaki*, *Pachyseris speciosa*, *Pavona explanulata*, *Pavona varians*, *Pectinia lactuca*, *Physogyra lichtensteini*, *Plerogyra sinuosa*, *Pocillopora grandis*, *Pocillopora verrucosa*, *Polyphyllia talpina*, *Porites cylindrica*, *Porites rus*, *Trachyphyllia geoffroyi*, *Tubastraea coccinea*, *Tubastraea micranthus*, *Turbinaria mesenterina*
- entfallen: 0

## Subdeck `corals` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 331 Taxa (Seiten: 1)
- OBIS: 860 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 209
  - zu wenige Nachweise: 209

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Highlights

Das Rezept nennt keine.

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 40/40 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 33/40 (82 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 1/40 (2 %)
- Familien ohne Volksnamen `de`: 13/13 (100 %): *Acroporidae*, *Agariciidae*, *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Merulinidae*, *Oculinidae*, *Pectiniidae*, *Plerogyridae*, *Pocilloporidae*, *Poritidae*
- Familien ohne Volksnamen `en`: 13/13 (100 %): *Acroporidae*, *Agariciidae*, *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Merulinidae*, *Oculinidae*, *Pectiniidae*, *Plerogyridae*, *Pocilloporidae*, *Poritidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „Großpolypige Steinkoralle“: *Mycedium elephantotus*, *Hydnophora rigida*
- gleicher Volksname `en` „Bubble coral“: *Plerogyra sinuosa*, *Physogyra lichtensteini*
- gleicher Volksname `en` „Spine coral“: *Hydnophora rigida*, *Hydnophora exesa*
- gleicher Volksname `en` „Stony coral“: *Mycedium robokaki*, *Leptoria phrygia*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Plerogyra sinuosa* | 506 | 78 | native ×5 | Meer | Hexacorallia |
| 2 | *Heliofungia actiniformis* | 429 | 86 | native ×4 | Meer | Hexacorallia |
| 3 | *Tubastraea micranthus* | 375 | 39 | native ×2 | Meer | Hexacorallia |
| 4 | *Fimbriaphyllia ancora* | 366 | 58 | native ×5 | Meer | Hexacorallia |
| 5 | *Galaxea fascicularis* | 338 | 177 | native ×3 | Meer | Hexacorallia |
| 6 | *Pocillopora verrucosa* | 330 | 75 | native ×6 | Meer | Hexacorallia |
| 7 | *Diploastrea heliopora* | 324 | 50 | native ×4 | Meer | Hexacorallia |
| 8 | *Echinopora lamellosa* | 317 | 80 | native ×3 | Meer | Hexacorallia |
| 9 | *Isopora palifera* | 280 | 263 | native ×7 | Meer | Hexacorallia |
| 10 | *Physogyra lichtensteini* | 264 | 27 | native ×5 | Meer | Hexacorallia |
| 11 | *Duncanopsammia peltata* | 236 | 51 | native ×3 | Meer | Hexacorallia |
| 12 | *Porites cylindrica* | 221 | 35 | native ×4 | Meer | Hexacorallia |
| 13 | *Euphyllia glabrescens* | 213 | 91 | native ×6 | Meer | Hexacorallia |
| 14 | *Mycedium robokaki* | 206 | 10 | native ×3 | Meer | Hexacorallia |
| 15 | *Pectinia lactuca* | 206 | 51 | native ×6 | Meer | Hexacorallia |
| 16 | *Acropora millepora* | 203 | 460 | native ×6 | Meer | Hexacorallia |
| 17 | *Fungia fungites* | 202 | 231 | native ×6 | Meer | Hexacorallia |
| 18 | *Mycedium elephantotus* | 181 | 94 | native ×4 | Meer | Hexacorallia |
| 19 | *Herpolitha limax* | 161 | 75 | native ×4 | Meer | Hexacorallia |
| 20 | *Porites rus* | 157 | 153 | native ×5 | Meer | Hexacorallia |
| 21 | *Turbinaria mesenterina* | 145 | 65 | native ×3 | Meer | Hexacorallia |
| 22 | *Trachyphyllia geoffroyi* | 144 | 31 | native ×5 | Meer | Hexacorallia |
| 23 | *Pachyseris speciosa* | 142 | 80 | native ×5 | Meer | Hexacorallia |
| 24 | *Pocillopora grandis* | 133 | 42 | native ×6 | Meer | Hexacorallia |
| 25 | *Cynarina lacrymalis* | 131 | 44 | native ×7 | Meer | Hexacorallia |
| 26 | *Cladopsammia gracilis* | 130 | 7 | native ×3 | Meer | Hexacorallia |
| 27 | *Pavona varians* | 119 | 86 | native ×5 | Meer | Hexacorallia |
| 28 | *Polyphyllia talpina* | 116 | 74 | native ×6 | Meer | Hexacorallia |
| 29 | *Halomitra pileus* | 114 | 77 | native ×6 | Meer | Hexacorallia |
| 30 | *Lobactis scutaria* | 108 | 72 | native ×3 | Meer | Hexacorallia |
| 31 | *Acropora florida* | 107 | 590 | native ×6 | Meer | Hexacorallia |
| 32 | *Tubastraea coccinea* | 105 | 14 | native ×3 | Meer | Hexacorallia |
| 33 | *Gardineroseris planulata* | 100 | 61 | native ×5 | Meer | Hexacorallia |
| 34 | *Hydnophora rigida* | 99 | 45 | native ×2 | Meer | Hexacorallia |
| 35 | *Hydnophora exesa* | 96 | 66 | native ×2 | Meer | Hexacorallia |
| 36 | *Merulina ampliata* | 96 | 99 | native ×6 | Meer | Hexacorallia |
| 37 | *Pavona explanulata* | 96 | 91 | native ×5 | Meer | Hexacorallia |
| 38 | *Acropora humilis* | 90 | 491 | native ×6 | Meer | Hexacorallia |
| 39 | *Leptoria phrygia* | 89 | 57 | native ×3 | Meer | Hexacorallia |
| 40 | *Euphyllia cristata* | 86 | 17 | native ×6 | Meer | Hexacorallia |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 31 | *Acropora florida* | 107 | 590 | native ×6 | Meer | Hexacorallia | ja |
| 32 | *Tubastraea coccinea* | 105 | 14 | native ×3 | Meer | Hexacorallia | ja |
| 33 | *Gardineroseris planulata* | 100 | 61 | native ×5 | Meer | Hexacorallia | ja |
| 34 | *Hydnophora rigida* | 99 | 45 | native ×2 | Meer | Hexacorallia | ja |
| 35 | *Hydnophora exesa* | 96 | 66 | native ×2 | Meer | Hexacorallia | ja |
| 36 | *Merulina ampliata* | 96 | 99 | native ×6 | Meer | Hexacorallia | ja |
| 37 | *Pavona explanulata* | 96 | 91 | native ×5 | Meer | Hexacorallia | ja |
| 38 | *Acropora humilis* | 90 | 491 | native ×6 | Meer | Hexacorallia | ja |
| 39 | *Leptoria phrygia* | 89 | 57 | native ×3 | Meer | Hexacorallia | ja |
| 40 | *Euphyllia cristata* | 86 | 17 | native ×6 | Meer | Hexacorallia | ja |
| | **Grenze** | | | | | | |
| 41 | *Leptoseris explanata* | 85 | 23 | native ×5 | Meer | ? | nein |
| 42 | *Oulophyllia crispa* | 85 | 35 | native ×3 | Meer | ? | nein |
| 43 | *Merulina scabricula* | 82 | 14 | native ×3 | Meer | ? | nein |
| 44 | *Leptoseris mycetoseroides* | 81 | 71 | native ×5 | Meer | ? | nein |
| 45 | *Favites pentagona* | 80 | 55 | native ×3 | Meer | ? | nein |
| 46 | *Oxypora lacera* | 80 | 138 | native ×3 | Meer | ? | nein |
| 47 | *Pocillopora damicornis* | 75 | 78 | native ×5 | Meer | ? | nein |
| 48 | *Coeloseris mayeri* | 68 | 41 | native ×5 | Meer | ? | nein |
| 49 | *Turbinaria reniformis* | 66 | 37 | native ×2 | Meer | ? | nein |
| 50 | *Pachyseris rugosa* | 65 | 18 | native ×5 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>3 Namen</summary>

*Plesiastrea peroni* (60), *Fimbriaphyllia yaeyamensis* (36), *Favites valenciennesi* (31)

</details>

## Subdeck `invertebrates` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 4164 Taxa (Seiten: 9)
- OBIS: 18146 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 1277
  - zu wenige Nachweise: 1195
  - schon in einem anderen Subdeck: 40
  - kein Meeresfisch: 29
  - nur tiefer als die Tauchgrenze: 12
  - von Hand ausgeschlossen: 1

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Coenobita rugosus* | 867 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Hexabranchus sanguineus* | Die Spanische Tänzerin ist die größte Nacktschnecke des Riffs und schwimmt bei Nacht mit wehendem Mantel. | 369 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |
| *Hymenocera picta* | Die Harlekingarnele frisst nur Seesterne und ist einer der begehrtesten Funde für Unterwasserfotografen. | 67 | Reihenfolge-Quelle | invertebrates |
| *Acanthaster solaris* (Rezept: *Acanthaster planci*) | Die Dornenkrone frisst Korallen; ihre Massenvermehrungen zerstören ganze Riffe, und ihre Stacheln sind giftig. | 75 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 39/40 (98 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 20/40 (50 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 2/40 (5 %)
- Familien ohne Volksnamen `de`: 24/24 (100 %): *Acanthasteridae*, *Cardiidae*, *Chromodorididae*, *Cypraeidae*, *Diadematidae*, *Didemnidae*, *Diogenidae*, *Discodorididae*, *Dorididae*, *Echinasteridae*, *Facelinidae*, *Hexabranchidae*, *Holothuriidae*, *Odontodactylidae*, *Ophidiasteridae*, *Oreasteridae*, *Palaemonidae*, *Palinuridae*, *Phyllidiidae*, *Polyceridae*, *Porcellanidae*, *Stenopodidae*, *Styelidae*, *Thoridae*
- Familien ohne Volksnamen `en`: 14/24 (58 %): *Chromodorididae*, *Diadematidae*, *Didemnidae*, *Discodorididae*, *Dorididae*, *Echinasteridae*, *Facelinidae*, *Hexabranchidae*, *Ophidiasteridae*, *Oreasteridae*, *Phyllidiidae*, *Polyceridae*, *Styelidae*, *Thoridae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Hymenocera picta*: Reihenfolge-Quelle

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „Nacktschnecke“: *Pteraeolidia semperi*, *Phyllidia elegans*, *Caloria indica*
- gleicher Volksname `de` „Prachtsternschnecke“: *Chromodoris annae*, *Chromodoris willani*, *Doriprismatica atromarginata*, *Chromodoris lochi*, *Chromodoris magnifica*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Linckia laevigata* | 2331 | 1924 | native ×2 | Meer | Asteroidea |
| 2 | *Chromodoris annae* | 2291 | 552 | native ×4 | Meer | Gastropoda |
| 3 | *Pteraeolidia semperi* | 1844 | 446 | native ×3 | Meer | Gastropoda |
| 4 | *Odontodactylus scyllarus* | 1648 | 1 | native ×5 | Meer | Malacostraca |
| 5 | *Protoreaster nodosus* | 1636 | 560 | native ×3 | Meer | Asteroidea |
| 6 | *Phyllidia varicosa* | 1538 | 388 | native ×5 | Meer | Gastropoda |
| 7 | *Hypselodoris tryoni* | 1398 | 460 | native ×2 | Meer | Gastropoda |
| 8 | *Nembrotha kubaryana* | 1333 | 472 | native ×2 | Meer | Gastropoda |
| 9 | *Chromodoris willani* | 1224 | 350 | native ×3 | Meer | Gastropoda |
| 10 | *Stenopus hispidus* | 1216 | 38 | native ×1 | Meer | Malacostraca |
| 11 | *Neopetrolisthes maculatus* | 1212 | 27 | native ×1 | Meer | Malacostraca |
| 12 | *Thor amboinensis* | 1172 | 150 | native ×1 | Meer | Malacostraca |
| 13 | *Phyllidia ocellata* | 1167 | 402 | native ×4 | Meer | Gastropoda |
| 14 | *Polycarpa aurata* | 1110 | 33 | native ×2 | Meer | Ascidiacea |
| 15 | *Doriprismatica atromarginata* | 1077 | 322 | native ×4 | Meer | Gastropoda |
| 16 | *Culcita novaeguineae* | 1066 | 577 | native ×2 | Meer | Asteroidea |
| 17 | *Chromodoris lochi* | 1060 | 294 | native ×1 | Meer | Gastropoda |
| 18 | *Goniobranchus geometricus* | 993 | 331 | native ×2 | Meer | Gastropoda |
| 19 | *Echinaster luzonicus* | 928 | 161 | native ×2 | Meer | Asteroidea |
| 20 | *Echinothrix calamaris* | 918 | 139 | native ×2 | Meer | Echinoidea |
| 21 | *Tridacna squamosa* | 898 | 498 | native ×6 | Meer | Bivalvia |
| 22 | *Didemnum molle* | 895 | 63 | native ×2 | Meer | Ascidiacea |
| 23 | *Chromodoris magnifica* | 871 | 436 | native ×4 | Meer | Gastropoda |
| 24 | *Halgerda batangas* | 868 | 319 | native ×2 | Meer | Gastropoda |
| 25 | *Cypraea tigris* | 855 | 411 | native ×6 | Meer | Gastropoda |
| 26 | *Nembrotha cristata* | 843 | 381 | native ×5 | Meer | Gastropoda |
| 27 | *Phyllidia elegans* | 843 | 295 | native ×3 | Meer | Gastropoda |
| 28 | *Caloria indica* | 842 | 256 | native ×2 | Meer | Gastropoda |
| 29 | *Pearsonothuria graeffei* | 841 | 220 | native ×5 | Meer | Holothuroidea |
| 30 | *Nembrotha chamberlaini* | 831 | 250 | native ×1 | Meer | Gastropoda |
| 31 | *Tridacna crocea* | 818 | 1555 | native ×6 | Meer | Bivalvia |
| 32 | *Phyllidia coelestis* | 815 | 227 | native ×3 | Meer | Gastropoda |
| 33 | *Panulirus versicolor* | 806 | 103 | native ×5 | Meer | Malacostraca |
| 34 | *Diadema setosum* | 758 | 44 | native ×2 | Meer | Echinoidea |
| 35 | *Jorunna funebris* | 726 | 284 | native ×3 | Meer | Gastropoda |
| 36 | *Choriaster granulatus* | 715 | 91 | native ×4 | Meer | Asteroidea |
| 37 | *Dardanus pedunculatus* | 688 | 37 | native ×3 | Meer | Malacostraca |
| 67 | *Hymenocera picta* (Highlight; 192 Beobachter) | 454 | – | – | Meer | Malacostraca |
| 75 | *Acanthaster solaris* (Highlight; Quelle: *Acanthaster planci*; 235 Beobachter) | 421 | 299 | native ×2 | Meer | Asteroidea |
| 369 | *Hexabranchus sanguineus* (Highlight; 53 Beobachter) | 74 | 143 | native ×5 | Meer | Gastropoda |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 28 | *Caloria indica* | 842 | 256 | native ×2 | Meer | Gastropoda | ja |
| 29 | *Pearsonothuria graeffei* | 841 | 220 | native ×5 | Meer | Holothuroidea | ja |
| 30 | *Nembrotha chamberlaini* | 831 | 250 | native ×1 | Meer | Gastropoda | ja |
| 31 | *Tridacna crocea* | 818 | 1555 | native ×6 | Meer | Bivalvia | ja |
| 32 | *Phyllidia coelestis* | 815 | 227 | native ×3 | Meer | Gastropoda | ja |
| 33 | *Panulirus versicolor* | 806 | 103 | native ×5 | Meer | Malacostraca | ja |
| 34 | *Diadema setosum* | 758 | 44 | native ×2 | Meer | Echinoidea | ja |
| 35 | *Jorunna funebris* | 726 | 284 | native ×3 | Meer | Gastropoda | ja |
| 36 | *Choriaster granulatus* | 715 | 91 | native ×4 | Meer | Asteroidea | ja |
| 37 | *Dardanus pedunculatus* | 688 | 37 | native ×3 | Meer | Malacostraca | ja |
| | **Grenze** | | | | | | |
| 38 | *Goniobranchus hintuanensis* | 672 | 238 | native ×4 | Meer | ? | nein |
| 39 | *Xestospongia testudinaria* | 656 | 85 | native ×2 | Meer | ? | nein |
| 40 | *Zenopontonia rex* | 637 | 12 | – | Meer | ? | nein |
| 41 | *Goniobranchus kuniei* | 627 | 254 | native ×3 | Meer | ? | nein |
| 42 | *Hypselodoris zephyra* | 626 | 146 | native ×1 | Meer | ? | nein |
| 43 | *Achaeus japonicus* | 619 | 1 | – | Meer | ? | nein |
| 44 | *Elysia marginata* | 602 | 19 | – | Meer | ? | nein |
| 45 | *Tridacna maxima* | 598 | 1533 | native ×6 | Brack/Meer | ? | nein |
| 46 | *Pleurobranchus forskalii* | 595 | 156 | native ×1 | Meer | ? | nein |
| 47 | *Phyllidiella pustulosa* | 588 | 509 | native ×3 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>1297 Namen</summary>

*Lissachatina fulica* (4472), *Ancylocaris brevicarpalis* (827), *Coryphellina exoptata* (718), *Ancylomenes sarasvati* (555), *Radianthus magnifica* (543), *Amphidromus perversus* (509), *Samla bicolor* (492), *Hypselodoris roo* (478), *Lysiosquilla lisa* (402), *Zenopontonia soror* (397), *Hypselodoris apolegma* (385), *Unidentia sandramillenae* (378), *Hexabranchus lacer* (340), *Longibranchus putnami* (313), *Phycocaris simulans* (299), *Hypselodoris paradisa* (291), *Thecacera pikachu* (283), *Laevicaulis alte* (282), *Goniobranchus leopardus* (260), *Costasiella usagi* (257), *Dardanus sanguinolentus* (248), *Glossodoris buko* (238), *Hypselodoris variobranchia* (236), *Parathelphusa convexa* (233), *Doto ussi* (230), *Plakobranchus papua* (224), *Pseudoceros lindae* (218), *Bermudella brunneomaculata* (213), *Nembrotha purpureolineata* (203), *Parmarion martensi* (202), *Doto greenamyeri* (194), *Haliclona nematifera* (192), *Melibe colemani* (187), *Gelastocaris paronai* (184), *Samla riwo* (181), *Cyclocoeloma tuberculatum* (173), *Amplexidiscus fenestrafer* (168), *Samla bilas* (164), *Hamopontonia fungicola* (152), *Nembrotha lorosae* (151), *Produnga rubropunctata* (143), *Cabangus regius* (139), *Hypselodoris iba* (138), *Trapania palmula* (138), *Cyerce blackburnae* (137), *Asperitas sparsa* (132), *Radianthus doreensis* (132), *Palaemonella colemani* (130), *Fromia heffernani* (125), *Radianthus crispa* (125), *Tenellia puti* (125), *Dendrodoris krusensternii* (119), *Pseudoceros laingensis* (119), *Armina scotti* (118), *Phyllodesmium jakobsenae* (109), *Sarasinula plebeia* (109), *Pseudoceros scintillatus* (108), *Tenellia nakapila* (107), *Austruca perplexa* (106), *Chloeia amphora* (101), *Phyllodesmium iriomotense* (99), *Tomoberthella martensi* (96), *Amphidromus furcillatus* (95), *Ibycus rachelae* (94), *Chloeia bemisae* (93), *Thecacera melkyi* (93), *Doriprismatica balut* (92), *Pachyrhynchia cuppressina* (90), *Ancylomenes luteomaculatus* (88), *Ophiomastix pictum* (88), *Baeolidia moebii* (87), *Bradybaena similaris* (87), *Cycloporus venetus* (87), *Tenellia bughaw* (87), *Tuerkayana hirtipes* (86), *Armina occulta* (84), *Austruca annulipes* (84), *Hypselodoris violacea* (84), *Dermatobranchus funiculus* (83), *Paracorynactis hoplites* (83), *Tyrannodoris luteolineata* (82), *Fromia hemiopla* (81), *Pseudoceros dimidiatus* (81), *Trapezionida olivarae* (80), *Cyerce katiae* (79), *Parathelphusa valida* (79), *Pseudobiceros gloriosus* (79), *Lysmatella prima* (78), *Miamira alleni* (78), *Phyllodesmium tuberculatum* (78), *Gelasimus tetragonon* (75), *Gymnodoris crocea* (72), *Cyerce basi* (71), *Noumeaella rehderi* (71), *Thranita crenata* (70), *Tubuca dussumieri* (70), *Thylacodes grandis* (69), *Naria labrolineata* (68), *Geosesarma noduliferum* (67), *Heteropia minor* (67), *Doriprismatica stellata* (66), *Hypselodoris lacuna* (65), *Janolus savinkini* (64), *Paraleptuca crassipes* (63), *Phyllodesmium pinnatum* (63), *Limenandra confusa* (62), *Marioniopsis arborescens* (62), *Ricordea yuma* (62), *Cuapetes ischiospinosus* (61), *Hypselodoris melanesica* (61), *Austruca triangularis* (59), *Urocaridella degravei* (59), *Exrhysota brookei* (58), *Plesiastrea peroni* (58), *Melibe digitata* (57), *Dermatobranchus caeruleomaculatus* (56), *Acrozoanthus australiae* (55), *Eubranchopsis virginalis* (53), *Massinium magnum* (53), *Pleurobranchus weberi* (50), *Tenellia goniophaga* (49), *Tubuca forcipata* (48), *Naria helvola* (47), *Pelagella longicornis* (47), *Siphopteron tigrinum* (47), *Thuridilla ratna* (47), *Laomenes pardus* (46), *Amphidromus palaceus* (45), *Amphimedon queenslandica* (45), *Mexichromis aurora* (45), *Pseudoceros paralaticlavus* (45), *Pteroeides argenteum* (45), *Rhyssoplax baliensis* (45), *Ardeadoris averni* (44), *Coryphellina delicata* (44), *Sulcospira testudinaria* (44), *Tubuca coarctata* (44), *Amphidromus poecilochroa* (43), *Cubaris murina* (43), *Paradoris liturata* (43), *Verconia romeri* (43), *Phyllodesmium lizardense* (42), *Asteronotus mimeticus* (41), *Conglomeratusclera coerulea* (41), *Acrossota amboinensis* (40), *Dardanus jacquesi* (40), *Kaloplocamus peludo* (40), *Pycnoclavella flava* (40), *Tubuca paradussumieri* (40), *Nymphozoon orsaki* (39), *Rhinocochlis chlorosoma* (39), *Verconia alboannulata* (39), *Discosoma nummiforme* (38), *Leptopoma undatum* (38), *Dardanus longior* (37), *Geosesarma danumense* (37), *Mycale humilis* (37), *Naria miliaris* (37), *Tanychlamys indica* (37), *Aclyvolva coarctata* (36), *Fimbriaphyllia yaeyamensis* (36), *Neoferdina insolita* (36), *Polybranchia jannae* (36), *Tenellia yamasui* (36), *Hippolyte commensalis* (35), *Naisdoris vitiligata* (35), *Plocamopherus pecoso* (35), *Ardeadoris cruenta* (34), *Phyllognathia simplex* (34), *Annulorhina mandapamensis* (33), *Cyerce kikutarobabai* (32), *Hippolyte dossena* (32), *Lipkemenes lanipes* (32), *Naria boivinii* (32), *Pseudobiceros fulgor* (32), *Pseudobiceros kryptos* (32), *Pseudoceros scriptus* (32), *Subulina octona* (32), *Turrilatirus turritus* (32), *Amphidromus martensi* (31), *Cystiscus minutissimus* (31), *Phyllidia haegeli* (31), *Phyllodesmium parangatum* (31), *Pruvotfolia rhodopos* (31), *Pseudoceros concinnus* (31), *Radix rubiginosa* (31), *Tergiposacca longicerata* (31), *Thranita prymna* (31), *Videna metcalfii* (31), *Favites valenciennesi* (30), *Ischnochiton caliginosus* (30), *Geosesarma sabanum* (29), *Ercolania endophytophaga* (28), *Kabeiro rubroreticulata* (28), *Melibe coralophilia* (28), *Pseudoceros gravieri* (28), *Pseudopaguristes kuekenthali* (28), *Testudovolva ericae* (28), *Trapania tora* (28), *Asperitas colorata* (27), *Chirostylus sandyi* (27), *Goniodoridella geminae* (27), *Pseudoceros imitatus* (27), *Rhodactis inchoata* (27), *Arestorides argus* (26), *Hydrozoanthus gracilis* (26), *Lamarcka ventricosa* (26), *Limenandra barnosii* (26), *Palaemonella smiti* (26), *Pellasimnia annabelae* (26), *Sesarmops imperator* (26), *Pseudobiceros splendidus* (25), *Sclerophytum flexibilis* (25), *Trionectes tenuipes* (25), *Micromelo barbarae* (24), *Palaemonella euphyllius* (24), *Siphopteron flavolineatum* (24), *Haliclona acoroides* (23), *Lysiosquilla sulcata* (23), *Microparmarion simrothi* (23), *Palmadusta clandestina* (23), *Phyllidia marindica* (23), *Pseudobiceros hymanae* (23), *Abronica payaso* (22), *Crenavolva aureola* (22), *Diminovula concinna* (22), *Habuprionovolva basilia* (22), *Izucaris masudai* (22), *Pseudobiceros gratus* (22), *Pseudoceros susanae* (22), *Sinanodonta pacifica* (22), *Eubranchus ocellatus* (21), *Pelagella albopunctata* (21), *Pelagella joubini* (21), *Pseudoceros contrarius* (21), *Siphopteron nakakatuwa* (21), *Amphimedon sulcata* (20), *Hamopontonia physogyra* (20), *Hemiplecta humphreysiana* (20), *Maculastrombus mutabilis* (20), *Pinnigorgia flava* (20), *Pseudoceros agattiensis* (20), *Pseudoceros meenae* (20), *Pseudoceros rubronanus* (20), *Ransoniella punctata* (20), *Tenellia viei* (20), *Thranita danae* (20), *Amphidromus porcellanus* (19), *Ceratodoris nakamotoensis* (19), *Costasiella formicaria* (19), *Dermatobranchus pustulosus* (19), *Haliclona hooperi* (19), *Knopia octocontacanalis* (19), *Maritigrella fuscopunctata* (19), *Phyllodesmium undulatum* (19), *Sistrum ricinus* (19), *Coenobita lila* (18), *Elysia aowthai* (18), *Marioniopsis elongoreticulata* (18), *Rhodactis bryoides* (18), *Tanea undulata* (18), *Amphimedon paraviridis* (17), *Clathria mima* (17), *Doto racemosa* (17), *Filopaludina javanica* (17), *Gomophia egeriae* (17), *Janolus tricellariodes* (17), *Mariaella dussumieri* (17), *Pilsbryoconcha exilis* (17), *Pseudoceros prudhoei* (17), *Strepsichordaia lendenfeldi* (17), *Thranita pseudopelsarti* (17), *Amphidromus contrarius* (16), *Bursatella ocelligera* (16), *Caementabunda simplex* (16), *Ceratodoris kendi* (16), *Dermatobranchus tuberculatus* (16), *Edwardsianthus sapphirus* (16), *Leucetta avocada* (16), *Maritigrella virgulata* (16), *Sagaminopteron pohnpei* (16), *Tubuca demani* (16), *Tuerkayana magnum* (16), *Tytthosoceros lizardensis* (16), *Actinimenes ornatellus* (15), *Armina rubida* (15), *Cryptopodia dorsalis* (15), *Dermatobranchus kalyptos* (15), *Dermatobranchus phyllodes* (15), *Everettia subconsul* (15), *Hallaxa hileenae* (15), *Hayashidonus japonicus* (15), *Phyllidiella hageni* (15), *Thranita coeruleipes* (15), *Thranita spinimana* (15), *Trapania euryeia* (15), *Tubuca bellator* (15), *Unomia stolonifera* (15), *Anentome helena* (14), *Astropecten sumbawanus* (14), *Dulcerana granularis* (14), *Edwardsianthus gilbertensis* (14), *Gymnodoris feyae* (14), *Marionia distincta* (14), *Paguritta morgani* (14), *Platyzoanthus mussoides* (14), *Pseudoceros microcelis* (14), *Rhinocochlis nasuta* (14), *Sarika siamensis* (14), *Semperula wallacei* (14), *Stephanogorgia diomedea* (14), *Tambja kava* (14), *Asterophilia carlae* (13), *Hiatavolva depressa* (13), *Kabeiro christianae* (13), *Leptopoma lowi* (13), *Leptopoma perlucidum* (13), *Leptopoma sericatum* (13), *Myurellopsis undulata* (13), *Percnon sinense* (13), *Phanerophthalmus anettae* (13), *Pseudoceros duplicinctus* (13), *Pseudoceros goslineri* (13), *Ryssota otaheitana* (13), *Trapania caerulea* (13), *Tuerkayana rotundum* (13), *Zosimus maculatus* (13), *Amonovula piriei* (12), *Dermatobranchus striatus* (12), *Gastropteron bicornutum* (12), *Haliclona milnei* (12), *Heliopora hiberniana* (12), *Miamira flavicostata* (12), *Miamira moloch* (12), *Mycale regularis* (12), *Neoferdina oni* (12), *Neozoanthus uchina* (12), *Ophiopsila polyacantha* (12), *Oxynoe jordani* (12), *Pardalinops testudinarius* (12), *Pseudoceros leptostictus* (12), *Ptilocaulis spiculifer* (12), *Thordisa villosa* (12), *Zoanthus vietnamensis* (12), *Ceratodoris kondoi* (11), *Coenobita longitarsis* (11), *Conus epistomium* (11), *Doriprismatica paladentata* (11), *Episesarma lafondii* (11), *Eurypatagus ovalis* (11), *Geosesarma aedituens* (11), *Halgerda indotessellata* (11), *Isarachnanthus bandanensis* (11), *Kabeiro phasmida* (11), *Mexichromis katalexis* (11), *Neosarmatium asiaticum* (11), *Noalda* (11), *Oliva keenii* (11), *Parasesarma indiarum* (11), *Philinopsis ctenophoraphaga* (11), *Platydoris sabulosa* (11), *Quantula striata* (11), *Aegires flores* (10), *Chloraea fibula* (10), *Cyclophorus perdix* (10), *Dermatobranchus rodmani* (10), *Eclogavena quadrimaculata* (10), *Gelasimus jocelynae* (10), *Geosesarma aurantium* (10), *Latreutes bicornis* (10), *Leptopoma lamellatum* (10), *Lupocyclus rotundatus* (10), *Mariaglaja alexisi* (10), *Pseudoceros rubrotentaculatus* (10), *Sundathelphusa longipes* (10), *Testudovolva orientis* (10), *Thranita pelsarti* (10), *Trapania reticulata* (10), *Baeolidia variabilis* (9), *Baptozius vinosus* (9), *Bistolida hirundo* (9), *Caloria militaris* (9), *Cyrtulus undatus* (9), *Dendronephthya* (9), *Dermatobranchus fasciatus* (9), *Echineulima asthenosomae* (9), *Edwardsianthus pudicus* (9), *Goniobranchus conchyliatus* (9), *Haliclona vanderlandi* (9), *Hermania orca* (9), *Hydrozoanthus sils* (9), *Latona bicolor* (9), *Lissocarcinus polybioides* (9), *Litophyton* (9), *Nerita balteata* (9), *Parasesarma peninsulare* (9), *Parathelphusa pardus* (9), *Pseudobiceros damawan* (9), *Ricinella rubusidaeus* (9), *Shinobium trapezoideum* (9), *Stereosoma celebense* (9), *Tubuca rosea* (9), *Valiguna flava* (9), *Aeolidiopsis ransoni* (8), *Anachis fasciata* (8), *Avaldesia tahala* (8), *Clavularia viridis* (8), *Coralliocaris sandyi* (8), *Dermatobranchus semilunus* (8), *Dolomena turturella* (8), *Episesarma chentongense* (8), *Goniosupradens obtusifrons* (8), *Hermaea* (8), *Leptopoma moussoni* (8), *Lissocarcinus arkati* (8), *Mieniplotia scabra* (8), *Ministrombus variabilis* (8), *Novaeolidiella janae* (8), *Obba rota* (8), *Parathelphusa bogorensis* (8), *Phyllodesmium pecten* (8), *Platydoris ocellata* (8), *Pylopaguropsis speciosa* (8), *Alcyonosyllis phili* (7), *Caridina brevicarpalis* (7), *Cerberilla annulata* (7), *Clarkcomanthus mirabilis* (7), *Corbicula javanica* (7), *Cryptoplax oculata* (7), *Dermatobranchus gonatophorus* (7), *Dolomena epidromis* (7), *Elaphroconcha javacensis* (7), *Eupatagus rubellus* (7), *Filicaulis bleekeri* (7), *Filifusus filamentosus* (7), *Godiva* (7), *Hecuba reticulata* (7), *Hyastenus bispinosus* (7), *Hypselodoris perii* (7), *Hypselodoris sagamiensis* (7), *Latirolagena smaragdulus* (7), *Meghimatium striatum* (7), *Melo aethiopicus* (7), *Ministrombus minimus* (7), *Myurella pertusa* (7), *Neostylodactylus litoralis* (7), *Nerita trifasciata* (7), *Okenia rhinorma* (7), *Oliva mantichora* (7), *Pleurobranchus mamillatus* (7), *Pseudoceros vishnui* (7), *Pteria heteroptera* (7), *Ranularia gutturnia* (7), *Scopalina hapalia* (7), *Scyllaea fulva* (7), *Terrathelphusa chilensis* (7), *Terrathelphusa kuhlii* (7), *Trapania squama* (7), *Tubulophilinopsis lineolata* (7), *Xenia* (7), *Actinimenes ornatus* (6), *Aliculastrum debile* (6), *Annulobalcis maculata* (6), *Asperitas nemorensis* (6), *Caridina caerulea* (6), *Caridina longidigita* (6), *Charybdis lucifer* (6), *Conus alexandrei* (6), *Conus amplus* (6), *Corymorpha tropica* (6), *Cubaris insularis* (6), *Cyerce goodheartae* (6), *Elysia asbecki* (6), *Heteronucia perlata* (6), *Hexabranchus giganteus* (6), *Iciligorgia brunnea* (6), *Labuanium politum* (6), *Limenandra fusiformis* (6), *Malayopotamon brevimarginatum* (6), *Marioniopsis elongoviridis* (6), *Melicerona listeri* (6), *Miersarma granosimanum* (6), *Monoplex comptus* (6), *Moridilla jobeli* (6), *Naviculavolva deflexa* (6), *Ocypode sinensis* (6), *Parmunculus philippinensis* (6), *Phrikoceros katoi* (6), *Phyllidia fontjei* (6), *Phyllodesmium karenae* (6), *Scandarma splendidum* (6), *Siphopteron ladrones* (6), *Thorunna africana* (6), *Acanthozoon alderi* (5), *Agaronia lutaria* (5), *Allopeas gracile* (5), *Alpheus rubromaculatus* (5), *Anachis terpsichore* (5), *Anthopleura buddemeieri* (5), *Arcania tropicalis* (5), *Bermudella japonica* (5), *Caridina ensifera* (5), *Chloeia incerta* (5), *Clathrina purpurea* (5), *Conus balabacensis* (5), *Deroceras laeve* (5), *Discosoma dawydoffi* (5), *Doris nucleola* (5), *Dragmacidon australe* (5), *Dyakia rumphii* (5), *Emerita emeritus* (5), *Entacmaea medusivora* (5), *Grapsodes notatus* (5), *Haliclona peixinhoae* (5), *Helicostyla rufogaster* (5), *Helicostyla smaragdina* (5), *Indoplanorbis exustus* (5), *Lamarcka avellana* (5), *Longibrachium arariensis* (5), *Macrophthalmus pacificus* (5), *Marosina serratirostris* (5), *Martadoris limaciformis* (5), *Matuta purnama* (5), *Meghimatium pictum* (5), *Monomia petrea* (5), *Naisdoris liklik* (5), *Nebularia eremitarum* (5), *Nebularia ferruginea* (5), *Nerita grossa* (5), *Optediceros breviculum* (5), *Oxymetra finschii* (5), *Pagurixus vicinus* (5), *Pharodoris philippinensis* (5), *Pherecardia distincta* (5), *Philinopsis buntot* (5), *Phyllidiella albonigra* (5), *Pila ampullacea* (5), *Pliopontonia harazakii* (5), *Pseudoceros imperatus* (5), *Siphopteron nigromarginatum* (5), *Stenoplax alata* (5), *Tenellia minor* (5), *Vercoia interrupta* (5), *Aegires malinus* (4), *Aldisa williamsi* (4), *Amphidromus filozonatus* (4), *Amphidromus latestrigatus* (4), *Archivolva clava* (4), *Asperitas bimaensis* (4), *Asperitas trochus* (4), *Asterophilia culcitae* (4), *Atagema ornata* (4), *Basilometra boschmai* (4), *Callioplana marginata* (4), *Caridina dennerli* (4), *Caridina endehensis* (4), *Celetaia persculpta* (4), *Cellana cylindrica* (4), *Clypidina notata* (4), *Corymorpha balssi* (4), *Cyclophorus linguiferus* (4), *Diminovula whitworthi* (4), *Dolomena vittata* (4), *Doris immonda* (4), *Gastropteron multo* (4), *Geosesarma batak* (4), *Geosesarma cikaniki* (4), *Geosesarma hagen* (4), *Goniosupradens hawaiensis* (4), *Gyroscala commutata* (4), *Hastula acumen* (4), *Hastula raphanula* (4), *Hemiplecta densa* (4), *Herviella claror* (4), *Hypselodoris rositoi* (4), *Iotrochota sinki* (4), *Limenandra rosanae* (4), *Lobodillo flavus* (4), *Luidia sibogae* (4), *Maritigrella eschara* (4), *Melibe tuberculata* (4), *Myurella pygmaea* (4), *Naria eburnea* (4), *Naria gangranosa* (4), *Neosarmatium rotundifrons* (4), *Pagurus fungiformis* (4), *Parasesarma lanchesteri* (4), *Parathelphusa linduensis* (4), *Parathelphusa pantherina* (4), *Parazoanthus aruensis* (4), *Philine orientalis* (4), *Plakobranchus noctisstellatus* (4), *Platydoris inframaculata* (4), *Pleurolidia juliae* (4), *Protodendron repens* (4), *Pseudoceros jebborum* (4), *Pseudonebularia fraga* (4), *Roxaniella pittmani* (4), *Sagaminopteron multimaculatum* (4), *Saidjahus guttatus* (4), *Sakuraeolis kirembosa* (4), *Samla macassarana* (4), *Scleronephthya* (4), *Sclerophytum pocilloporaeformis* (4), *Syntripsa matannensis* (4), *Tegulaplax hululensis* (4), *Tenellia acinosa* (4), *Terpios hoshinota* (4), *Thuridilla moebii* (4), *Vexillum mccauslandi* (4), *Vittina variegata* (4), *Vojmirophthalmus minabensis* (4), *Acanthozoon fuscobulbosum* (3), *Aegires lemoncello* (3), *Alaerato palawanica* (3), *Aldisa erwinkoehleri* (3), *Amphidromus adamsii* (3), *Amphidromus enganoensis* (3), *Amphidromus inversus* (3), *Amphidromus javanicus* (3), *Amphidromus pictus* (3), *Anapagurus japonicus* (3), *Annulobalcis vinaria* (3), *Anteaeolidiella cacaotica* (3), *Arachnothelphusa terrapes* (3), *Arakawania marginalba* (3), *Arcania sagamiensis* (3), *Asterospicularia randalli* (3), *Astropecten javanicus* (3), *Atergatopsis germainii* (3), *Atyopsis moluccensis* (3), *Bermudella purpureolineata* (3), *Bornella dotoides* (3), *Bradybaena fodiens* (3), *Breviturma pica* (3), *Breviturma securis* (3), *Calappa quadrimaculata* (3), *Caridina acutirostris* (3), *Caridina fusca* (3), *Caridina laoagensis* (3), *Caridina loehae* (3), *Caridina siamensis* (3), *Casmaria turgida* (3), *Chaenostoma crassimanus* (3), *Charybdis padangensis* (3), *Clibanarius antennatus* (3), *Coenobita pseudorugosus* (3), *Conus beatrix* (3), *Conus blatteus* (3), *Conus bocki* (3), *Corticium niger* (3), *Crella erecta* (3), *Crenavolva matsumiyai* (3), *Cyclophorus woodianus* (3), *Cycloscala peaseana* (3), *Demania splendida* (3), *Diacarnus tubifera* (3), *Drachiella angulata* (3), *Eclogavena coxeni* (3), *Elysia thompsoni* (3), *Elysia trilobata* (3), *Erronea adusta* (3), *Galathea senta* (3), *Gelliodes wilsoni* (3), *Geosesarma confertum* (3), *Geosesarma lebak* (3), *Gymnodoris brunnea* (3), *Imbricaria rufogyrata* (3), *Insulamon palawanense* (3), *Isolapotamon ingeri* (3), *Jagora asperata* (3), *Kalamantania whiteheadi* (3), *Kaloplocamus dokte* (3), *Kaloplocamus maru* (3), *Landouria menorehensis* (3), *Lepidonotus oculatus* (3), *Leptopoma multilabre* (3), *Madrella amphora* (3), *Mariaglaja mandroroa* (3), *Meghimatium bilineatum* (3), *Mourgona* (3), *Nebularia contracta* (3), *Ocypode urvillii* (3), *Oliva multiplicata* (3), *Palio gaeli* (3), *Parasphaerasclera grayi* (3), *Parathelphusa celebensis* (3), *Parathelphusa sarasinorum* (3), *Patelloida garuda* (3), *Phenacovolva rehderi* (3), *Phrikoceros baibaiye* (3), *Phyllodesmium lembehense* (3), *Physalia mikazuki* (3), *Placida barackobamai* (3), *Plakortis badabaluensis* (3), *Prostheceraeus fuscolineatus* (3), *Pseudoceros bolool* (3), *Pseudoceros gamblei* (3), *Pseudoceros monostichos* (3), *Punctacteon flammeus* (3), *Quasimitra cardinalis* (3), *Rapipontonia paragalene* (3), *Rhinolambrus turriger* (3), *Rhynchotrochus taylorianus* (3), *Sabellastarte australiensis* (3), *Sapphirina* (3), *Saron rectirostris* (3), *Sclerodoris rubicunda* (3), *Siphopteron dumbo* (3), *Siphopteron leah* (3), *Syntripsa flavichela* (3), *Tayuva coerulescens* (3), *Tenellia fuscostriata* (3), *Tenellia poritophages* (3), *Thor leptochelus* (3), *Trichomya hirsuta* (3), *Tylomelania robusta* (3), *Tylomelania scalariopsis* (3), *Verconia laboutei* (3), *Weinkauffia reliqua* (3), *Actinimenes inornatus* (2), *Aegires incusus* (2), *Aegires petalis* (2), *Aldisa albatrossae* (2), *Alpheus richardsoni* (2), *Amphidromus atricallosus* (2), *Amphidromus djajasasmitai* (2), *Amphidromus sinistralis* (2), *Anadara fultoni* (2), *Arakawania granulata* (2), *Ariophanta exilis* (2), *Aspastus miltocheilus* (2), *Asteronotus spongicolus* (2), *Astroboa ernae* (2), *Avaldesia albomacula* (2), *Breviturma dentata* (2), *Bufonaria elegans* (2), *Calappa liaoi* (2), *Calycia isseliana* (2), *Caridina peninsularis* (2), *Caridina spinata* (2), *Caridina sulawesi* (2), *Carminodoris nodulosa* (2), *Ceratodoris plana* (2), *Ceratodoris virginiae* (2), *Cherax boesemani* (2), *Cladocoryne spongicola* (2), *Clathrina luteoculcitella* (2), *Clivipollia incarnata* (2), *Contradusta bregeriana* (2), *Conus nicobaricus* (2), *Cornu aspersum* (2), *Coryphellina iurmanovi* (2), *Costacallista erycina* (2), *Cryptopodia laevimana* (2), *Cucullaearca foliata* (2), *Dendrodoris atromaculata* (2), *Dermatobranchus cymatilis* (2), *Dermatobranchus dendronephthyphagus* (2), *Diogenes holthuisi* (2), *Discomya radulosa* (2), *Discoplax gracilipes* (2), *Doto gaeli* (2), *Dyakia hugonis* (2), *Epitonium grayi* (2), *Epitonium yangi* (2), *Facelina bourailli* (2), *Forcepia vansoesti* (2), *Fromia nodosa* (2), *Geosesarma dennerle* (2), *Geosesarma hednon* (2), *Geosesarma riani* (2), *Geotrochus bicolor* (2), *Goniodoridella unidonta* (2), *Goodingia capillastericola* (2), *Gulella bicolor* (2), *Gymnodoris pseudobrunnea* (2), *Gyraulus convexiusculus* (2), *Habuprionovolva umbilicata* (2), *Hamineobulla kawamurai* (2), *Hantazuia kimotoi* (2), *Haptosquilla nefanda* (2), *Helicobulinus sarcinosa* (2), *Hemiplecta weberi* (2), *Hesione uchidai* (2), *Ilyella gigas* (2), *Isolapotamon seowi* (2), *Kuroshiovolva lacanientae* (2), *Laomenes cornutus* (2), *Latirus philberti* (2), *Latona solida* (2), *Lens contradens* (2), *Lepidothelphusa padawan* (2), *Leptopoma atricapillum* (2), *Loimia tuberculata* (2), *Lotoria triangularis* (2), *Lysmata rauli* (2), *Lytocarpia phyteuma* (2), *Macrobrachium leucodactylus* (2), *Macrobrachium spinipes* (2), *Macrophiothrix rhabdota* (2), *Mactra dissimilis* (2), *Maritigrella makranica* (2), *Microparmarion exquadratus* (2), *Mnestia villica* (2), *Naisdoris aurornata* (2), *Naria poraria* (2), *Nautilothelphusa zimmeri* (2), *Neozoanthus caleyi* (2), *Nerita incerta* (2), *Niparaya* (2), *Obba listeri* (2), *Odontozona ensifera* (2), *Oliva guttata* (2), *Oliva vicweei* (2), *Pagurus decimbranchiae* (2), *Palmadusta humphreyii* (2), *Palola viridis* (2), *Panderevela* (2), *Papustyla pulcherrima* (2), *Paraferdina laccadivensis* (2), *Parasesarma exquisitum* (2), *Parathelphusa ferruginea* (2), *Phanerophthalmus albotriangulatus* (2), *Phanerophthalmus lentigines* (2), *Phenacovolva barbieri* (2), *Phrikoceros fritillus* (2), *Phyllaplysia viridis* (2), *Phyllidia alyta* (2), *Phyllidia ovata* (2), *Pirenella cingulata* (2), *Platydoris pulchra* (2), *Pleurehdera postrema* (2), *Plocamopherus margaretae* (2), *Primovula tadashigei* (2), *Pseudobiceros stellae* (2), *Pseudoceros intermittus* (2), *Pseudoceros mossambicus* (2), *Pterocyclos tenuilabiatus* (2), *Quasimitra nubila* (2), *Rachis zonulata* (2), *Rectidens orientalis* (2), *Rhinolambrus lippus* (2), *Rhynchotrochus jucundus* (2), *Rhytisma fulvum* (2), *Roboastra tentaculata* (2), *Scalptia obliquata* (2), *Sculpsitechinus tenuissimus* (2), *Septaria cumingiana* (2), *Sesarmops mora* (2), *Siphonaria viridis* (2), *Siphopteron vermiculum* (2), *Spinophallus coronatus* (2), *Stenomelania torulosa* (2), *Synaptula rosea* (2), *Talitroides topitotum* (2), *Tanychlamys hippocastaneum* (2), *Terebra tricolor* (2), *Terestrombus fragilis* (2), *Thuridilla kathae* (2), *Tokoyo eburnea* (2), *Tortulosa sumatrana* (2), *Verconia verconiforma* (2), *Vexillum amentare* (2), *Vexillum obtusispinosum* (2), *Vittina semiconica* (2), *Xesta citrina* (2), *Abronica turon* (1), *Acanthocyclops* (1), *Acanthogorgia* (1), *Acochlidium* (1), *Acrosterigma attenuatum* (1), *Acrosterigma biradiatum* (1), *Actiomera erythra* (1), *Acusta despecta* (1), *Aegiochus vigilans* (1), *Aeolidiopsis harrietae* (1), *Agnara* (1), *Alcomaja nagashimaensis* (1), *Alcyonosyllis hinterkircheri* (1), *Alertigorgia hoeksemai* (1), *Allopeas clavulinum* (1), *Amarinus pumilus* (1), *Amphidromus alicetandiasae* (1), *Amphidromus columellaris* (1), *Amphidromus laevus* (1), *Amphidromus maculiferus* (1), *Amphidromus quadrasi* (1), *Amphidromus reflexilabris* (1), *Amphidromus stevenliei* (1), *Amphidromus sumatranus* (1), *Anadara hankeyana* (1), *Anadara setigericosta* (1), *Anadara subrubra* (1), *Anapagrides facetus* (1), *Ancylomenes aesopius* (1), *Angaria exasperata* (1), *Angaria javanica* (1), *Anilocra boucheti* (1), *Annulobalcis wareni* (1), *Antennellopsis integerrima* (1), *Anthogorgia caerulea* (1), *Antipathozoanthus remengesaui* (1), *Aplysia atromarginata* (1), *Arachnothelphusa kadamaiana* (1), *Architectonica taylori* (1), *Arion ater* (1), *Armina major* (1), *Ascidiophilus caphyraeformis* (1), *Asperitas everetti* (1), *Astropecten alatus* (1), *Atergatis ocyroe* (1), *Atopos smithi* (1), *Avaldesia tamatoa* (1), *Baeolidia gracilis* (1), *Baeolidia japonica* (1), *Bakawan fusca* (1), *Bermudella pellucida* (1), *Berndtia purpurea* (1), *Borneosa* (1), *Bouchetitrochus gotoi* (1), *Breviturma krohi* (1), *Bulaceros porcellanus* (1), *Bunga payung* (1), *Callistocypraea leucodon* (1), *Callochiton subsulcatus* (1), *Calocochlea festiva* (1), *Calocochlea harfordii* (1), *Canarium elegans* (1), *Canarium incisum* (1), *Canarium orrae* (1), *Caphyra yookadai* (1), *Carcinoplax haswelli* (1), *Carcinoplax nana* (1), *Caridina appendiculata* (1), *Caridina gracilipes* (1), *Caridina marlenae* (1), *Caridina mayamareenae* (1), *Caridina poso* (1), *Caridina sarasinorum* (1), *Caridina schenkeli* (1), *Caridina spongicola* (1), *Caridina tenuirostris* (1), *Caridina woltereckae* (1), *Carijoa* (1), *Carinomitra peculiaris* (1), *Carpiscula procera* (1), *Carupa ohashii* (1), *Ceratodoris lambat* (1), *Ceratodoris pilosa* (1), *Ceratophyllidia* (1), *Ceratosoma bicolor* (1), *Cerianthus filiformis* (1), *Cerithidea quoyii* (1), *Chalaroachaeus curvipes* (1), *Cherax lorentzi* (1), *Cherax peknyi* (1), *Cherusius triunguiculatus* (1), *Chicoreus miyokoae* (1), *Chicoreus paini* (1), *Chloraea dryope* (1), *Chloraea psittacina* (1), *Chloritis dentrecasteauxi* (1), *Cirolana willeyi* (1), *Clathrina stipitata* (1), *Clibanarius harisi* (1), *Clistocoeloma villosum* (1), *Clithon bicolor* (1), *Clithon sowerbianum* (1), *Coccogranula prillwitzi* (1), *Coenobita spinosus* (1), *Condylomitra bernhardina* (1), *Coneuplecta calculosa* (1), *Contusarma bocourti* (1), *Contusarma cheirogonum* (1), *Conus brettinghami* (1), *Conus buxeus* (1), *Conus cebuensis* (1), *Conus leobottonii* (1), *Coralastele pulcherrima* (1), *Costasiella paweli* (1), *Crambionella helmbiru* (1), *Crassispira cerithina* (1), *Cratena affinis* (1), *Crimora lutea* (1), *Cristimenes commensalis* (1), *Cryptaegis pilsbryi* (1), *Crystallopsis aphrodite* (1), *Crystallopsis hunteri* (1), *Cuspivolva pulcherrima* (1), *Cycloachelous orbicularis* (1), *Cyclophorus tigrinus* (1), *Cyclophorus validus* (1), *Cycloscala armata* (1), *Cyclotus discoideus* (1), *Daldorfia triangularis* (1), *Damayantia carinata* (1), *Dendrotrochus helicinoides* (1), *Dentarene loculosa* (1), *Dermatobranchus diagonalis* (1), *Dermatobranchus kokonas* (1), *Desmaulus extinctorium* (1), *Dicranodromia robusta* (1), *Dictyodendrilla dendyi* (1), *Diodora sieboldii* (1), *Diogenes moosai* (1), *Diplosoma gumavirens* (1), *Ditropopsis biroi* (1), *Dolomena plicata* (1), *Dolomena succincta* (1), *Dominamaria kowaldi* (1), *Domiporta praestantissima* (1), *Doriprismatica sibogae* (1), *Dyakia clypeus* (1), *Eclogavena dayritiana* (1), *Eclogavena interrupta* (1), *Ecmanis ignea* (1), *Elysia expansa* (1), *Elysia yaeyamana* (1), *Emarginella incisura* (1), *Engina cronuchorda* (1), *Epitonium eximium* (1), *Epitonium sakuraii* (1), *Epitonium schoedei* (1), *Ercolania annelyleorum* (1), *Erronea melanesiae* (1), *Euclosiana scitula* (1), *Eudistoma diasterum* (1), *Euryxanthops flexidentatus* (1), *Euthymella kosugei* (1), *Everettia jucundior* (1), *Everettia paulbasintali* (1), *Farrea* (1), *Fasciarma fasciatum* (1), *Favorinus pacificus* (1), *Ficus variegata* (1), *Filopaludina sumatrensis* (1), *Fragum whitleyi* (1), *Galilia petricola* (1), *Gelasimus vomeris* (1), *Geosesarma ambawang* (1), *Geosesarma nigripes* (1), *Geosesarma rathbunae* (1), *Gomophia sphenisci* (1), *Goniobranchus bimaensis* (1), *Halgerda aurantiomaculata* (1), *Halgerda bacalusia* (1), *Halgerda diaphana* (1), *Haliclona cnidata* (1), *Haliclona osiris* (1), *Hallaxa translucens* (1), *Hancockia* (1), *Haplosyllis anthogorgicola* (1), *Helicostyla fasciata* (1), *Hesione paulayi* (1), *Hippolyte catagrapha* (1), *Holthuisana festiva* (1), *Hoplodoris desmoparypha* (1), *Hypselodoris jacksoni* (1), *Idiomysis japonica* (1), *Imbricaria bacillum* (1), *Indianastra sarasini* (1), *Inozonites retardatus* (1), *Isolapotamon anomalum* (1), *Isolapotamon mahakkamense* (1), *Japonia ciliocincta* (1), *Karstarma ardea* (1), *Karstarma jacobsoni* (1), *Karstarma sulu* (1), *Karstarma waigeo* (1), *Laevistrombus liveranii* (1), *Lambis indomaris* (1), *Lamprotula leaii* (1), *Latona ticaonica* (1), *Launsina tanyae* (1), *Lemnalia* (1), *Leporicypraea valentia* (1), *Leptodius affinis* (1), *Leptodius australis* (1), *Leptopoma crenilabre* (1), *Leptopoma diplochilus* (1), *Leptopoma leucorhaphe* (1), *Leptopoma pileus* (1), *Limicolaria flammea* (1), *Limnasterias oinops* (1), *Lobophytum patulum* (1), *Lucilina sowerbyi* (1), *Lucilina variegata* (1), *Macridiscus donacinus* (1), *Macrorhynchia balei* (1), *Mactrinula plicataria* (1), *Maculastrombus microurceus* (1), *Malayopotamon granulatum* (1), *Margovula anulata* (1), *Margovula marginata* (1), *Margovula somaliensis* (1), *Marionia olivacea* (1), *Marmaronchis vaigiensis* (1), *Marmorofusus nicobaricus* (1), *Medioantenna variopinta* (1), *Megalacron admiralitatis* (1), *Meghimatium uniforme* (1), *Melo georginae* (1), *Merguia oligodon* (1), *Mesanella monochroa* (1), *Metaplax crenulata* (1), *Microparmarion basifixus* (1), *Microparmarion pollonerai* (1), *Mictyris brevidactylus* (1), *Mimachlamys punctata* (1), *Miratesta celebensis* (1), *Moridilla hermanita* (1), *Munidopsis plumatisetigera* (1), *Mursia danigoi* (1), *Myja longicornis* (1), *Myra biconica* (1), *Mytella strigata* (1), *Myurella bilineata* (1), *Myurellopsis parkinsoni* (1), *Myurellopsis paucistriata* (1), *Nakamigawaia spiralis* (1), *Nassarius graphiterus* (1), *Naviculavolva kurziana* (1), *Nemalecium caeruleus* (1), *Neocancilla rufescens* (1), *Neocaridina davidi* (1), *Neoernsta citrea* (1), *Neoernsta klautauae* (1), *Neparilia tuberculata* (1), *Nerita ocellata* (1), *Nodolatirus nodatus* (1), *Nodolatirus recurvirostrus* (1), *Noumeaella isa* (1), *Ocypode nobilii* (1), *Odontonia rufopunctata* (1), *Odontosyllis marombibooral* (1), *Odontozona crinoidicola* (1), *Ogeramua ogeramuensis* (1), *Oliva buelowi* (1), *Oliva dactyliola* (1), *Ophioplocus giganteus* (1), *Opisthoporus biciliatus* (1), *Oscarella ochreacea* (1), *Oxynoe jacksoni* (1), *Pachycerianthus maua* (1), *Pacifilux rubra* (1), *Paguritta kroppi* (1), *Papustyla chancei* (1), *Papustyla hindei* (1), *Paraleonnates bolus* (1), *Paraplanocera marginata* (1), *Parasesarma kuekenthali* (1), *Parasesarma lividum* (1), *Parathelphusa pallida* (1), *Parathelphusa pareparensis* (1), *Parathelphusa possoensis* (1), *Parathelphusa torta* (1), *Parilia major* (1), *Partula grisea* (1), *Partula micans* (1), *Paryphantopsis abstrusa* (1), *Paryphantopsis bradleyi* (1), *Paryphantopsis fragilicosta* (1), *Paryphantopsis koragae* (1), *Paryphantopsis lebasii* (1), *Paryphantopsis louisiadarum* (1), *Paryphantopsis misimensis* (1), *Paryphantopsis nucella* (1), *Paryphantopsis ubwamensis* (1), *Paryphantopsis vanatinensis* (1), *Paryphantopsis yawii* (1), *Paryphantopsis yelensis* (1), *Pelagella balanoyensis* (1), *Pellasimnia angasi* (1), *Periclimenes dardanicola* (1), *Perisserosa guttata* (1), *Peristernia castanoleuca* (1), *Peronella keiensis* (1), *Petasometra clarae* (1), *Phalium fimbria* (1), *Phanerophthalmus cerverai* (1), *Phanerophthalmus purpura* (1), *Phenacovolva nectarea* (1), *Phidiana semidecora* (1), *Philine dentiphallus* (1), *Philine elegans* (1), *Philine verdensis* (1), *Philinopsis aliciae* (1), *Phyllacanthus longispinus* (1), *Phyllamphion elegans* (1), *Phyllidia goslineri* (1), *Phyllidia multituberculata* (1), *Phyllidia rueppelii* (1), *Phymanthus* (1), *Physunio superbus* (1), *Pilsbryoconcha expressa* (1), *Platevindex martensi* (1), *Plaxiphora tricolor* (1), *Plicopurpura columellaris* (1), *Polyodontes kuroshio* (1), *Pomacea maculata* (1), *Prodotia lannumi* (1), *Protaeolidiella atra* (1), *Protoelongata corallina* (1), *Protoreaster nodulosus* (1), *Pseudobiceros flavocanthus* (1), *Pseudobiceros mikros* (1), *Pseudobiceros periculosus* (1), *Pseudobiceros sharroni* (1), *Pseudoceros auranticrinis* (1), *Pseudoceros confusus* (1), *Pseudoceros cruentus* (1), *Pseudoceros josei* (1), *Pseudoceros velutinus* (1), *Pseudocorynactis tuberculata* (1), *Pseudodon vondembuschianus* (1), *Pseudolambrus longispinosus* (1), *Pseudonebularia cucumerina* (1), *Pseudophiline hayashii* (1), *Pterygia conus* (1), *Quasimitra puncticulata* (1), *Ralpharia parasitica* (1), *Ranularia sarcostoma* (1), *Raybaudia porteri* (1), *Reductoniscus* (1), *Renocila bijui* (1), *Reticulidia suzanneae* (1), *Reticunassa poppeorum* (1), *Reticutriton pfeifferianus* (1), *Rhizophysa eysenhardtii* (1), *Rhyssoplax densilirata* (1), *Rhyssoplax pulcherrima* (1), *Saidjahus creper* (1), *Satsuma batanica* (1), *Scabricola olivaeformis* (1), *Scabricola vicdani* (1), *Scandarma gracilipes* (1), *Sciurella indivisa* (1), *Septa flaveola* (1), *Septa occidentalis* (1), *Septaria sanguisuga* (1), *Seulocia vittata* (1), *Simpsonella gracilis* (1), *Siphonaria alba* (1), *Siphopteron flavum* (1), *Spondylus lamarckii* (1), *Stelgistra stormi* (1), *Stephanogorgia wainwrighti* (1), *Strigilla grasi* (1), *Stylaster* (1), *Sundathelphusa molluscivora* (1), *Sundathelphusa waray* (1), *Sunetta meroe* (1), *Syrinx aruana* (1), *Taheitia bifurca* (1), *Tambja pulcherrima* (1), *Taxella longicornis* (1), *Tenuitibia martinii* (1), *Terebra cumingii* (1), *Terrathelphusa secula* (1), *Tetralia brengelae* (1), *Thalamita kagosimensis* (1), *Thelphusula dicerophilus* (1), *Thelphusula tawauensis* (1), *Thorunna horologia* (1), *Thyca nardoafrianti* (1), *Tornatellides subperforatus* (1), *Trachystyla cryptica* (1), *Trapania armilla* (1), *Trapania nebula* (1), *Tricheulota bulbulus* (1), *Tricheulota zodiacus* (1), *Tridentata trigonostoma* (1), *Trinchesia* (1), *Tritonia* (1), *Tuerkayana celeste* (1), *Turbinella fusus* (1), *Turbo laminiferus* (1), *Turleania rubriguttatus* (1), *Tylomelania gemmifera* (1), *Tylomelania insulaesacrae* (1), *Tylomelania marwotoae* (1), *Tylomelania patriarchalis* (1), *Urnalana cristata* (1), *Vasticardium mindanense* (1), *Vellicolla amphorella* (1), *Verconia subnivalis* (1), *Vexillum honestum* (1), *Vexillum nivale* (1), *Vitrinula thisbe* (1), *Weinkauffia ukulele* (1), *Xenophora regularis* (1), *Xesta banggaiensis* (1), *Xesta obiana* (1), *Xesta semipartita* (1), *Xiphonectes longispinosus* (1), *Xiphonectes macrophthalmus* (1)

</details>

## Nicht aufgelöste Namen der Reihenfolge-Quelle

Die Referenz-DB der App kennt diese Namen nicht; die App fände sie auch nicht.

| Name | iNat |
|---|---|
| *Aplocheilus armatus* | 183 |
| *Pterygoplichthys* | 106 |
| *Priacanthus starnesi* | 67 |
| *Mystacoleucus obtusirostris* | 24 |
| *Barbodes sellifer* | 19 |
| *Ecsenius markalleni* | 14 |
| *Rasbora pycnopeza* | 13 |
| *Neotrygon vali* | 5 |
| *Acanthosepion aculeatum* | 4 |
| *Eviotops dorsopurpureus* | 4 |
| *Eviotops mikiae* | 4 |
| *Giuris tolsoni* | 4 |
| *Nomorhamphus versicolor* | 4 |
| *Awaous maculatus* | 3 |
| *Doratosepion andreanum* | 3 |
| *Eviotops lachdeberei* | 3 |
| *Eviotops nigrispinus* | 3 |
| *Helcogramma melanolancea* | 3 |
| *Micropterus nigricans* | 3 |
| *Ancistrus* | 2 |
| *Microphis martensii* | 2 |
| *Scomberoides pelagicus* | 2 |
| *Acanthosepion esculentum* | 1 |
| *Barbonymus strigatus* | 1 |
| *Coelorinchus* | 1 |
| *Cyclocheilos enoplos* | 1 |
| *Doboatherina yoshinoi* | 1 |
| *Enneapterygius rubrimarginatus* | 1 |
| *Eviotops pamae* | 1 |
| *Hypoatherina* | 1 |
| *Lobocheilos aurolineatus* | 1 |
| *Melanostomias* | 1 |
| *Microphis ocellatus* | 1 |
| *Oxuderces nexipinnis* | 1 |
| *Parachela johorensis* | 1 |
| *Pectenocypris rubra* | 1 |
| *Sebastiscus vibrantus* | 1 |
| *Strophidon tetraporus* | 1 |
| *Trichosomus trachinoides* | 1 |
| *Valenciennea schlieweni* | 1 |
| *Valenciennea zaboae* | 1 |
