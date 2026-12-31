# Bericht: Tropischer Ostpazifik (`recipes/tropical_eastern_pacific.json`)

Erzeugt von `scripts/build_deck.py`. Daten bestimmen die Reihenfolge, Verbreitungsdaten und Führer bestätigen das Vorkommen, die Highlights sind von Hand gewählt.

- Referenz-DB: v3 (FishBase v26.06, SeaLifeBase v26.06)
- Salz/Süß: FishBase/SeaLifeBase v25.04 (species.parquet)
- iNaturalist: 978 Taxa (Seiten: 2)
- OBIS: 2028 Arten mit Nachweisen außer iNaturalist
- Bild: https://upload.wikimedia.org/wikipedia/commons/thumb/2/27/Bogenstirn-Hammerhaie_Sphyrna_lewini_Schule_in_Galapagos.jpg/330px-Bogenstirn-Hammerhaie_Sphyrna_lewini_Schule_in_Galapagos.jpg — kdaniel20816, CC0 1.0, https://commons.wikimedia.org/wiki/File:Bogenstirn-Hammerhaie_Sphyrna_lewini_Schule_in_Galapagos.jpg

## Gebiete

- iNaturalist: Galápagos, EC (12990), Reserva Marina Galápagos, GA, EC (141232), Isla del Coco (Cocos Island), PU, CR (68646), Malpelo, VC, CO (162711), Archipiélago de Revillagigedo (Revillagigedo Islands) (55202), Baja California Sur, MX (7403), Sonora, MX (6794), Sinaloa, MX (7187), Guanacaste, CR (12774), Puntarenas, CR (8579), Chiriquí, PA (13152), Veraguas, PA (13158), Los Santos, PA (11526), Herrera, PA (11524), Coclé, PA (11522), Panamá, PA (13157), Panamá Oeste, PA (97127), Darién, PA (13154)
- OBIS: Galápagos, Isla del Coco, Malpelo, Revillagigedo-Inseln, Golf von Kalifornien und Pazifikküste von Baja California Sur, Pazifikküste von Costa Rica und Panama, ohne Karibikküste
- FishBase/SeaLifeBase-Verbreitung: 218A, I188

## Übersicht

- Arten der Reihenfolge-Quelle, aufgelöst: 962; nicht aufgelöst: 10
- ausgeschlossen: 523
  - zu wenige Nachweise: 319
  - kein Meeresfisch: 173
  - zu klein: 11
  - von Hand ausgeschlossen: 10
  - nur tiefer als die Tauchgrenze: 10
- Kandidaten nach den Filtern: 439
- Deck: 159 Arten (Level 1: 49, Level 2: 60, Level 3: 50); Umfang laut Rezept 40/60/50 plus Highlights
- Highlights: 9 im Deck, 0 verworfen

## Zu entscheiden

Warnungen, keine Ausschlüsse: Jede Zeile wird im Rezept entschieden (`exclude` mit Grund, Level) oder bewusst belassen. Schwellen: `warnings` im Rezept.

| Art | Subdeck | Warnung | Zahlen |
|---|---|---|---|
| *Diodon hystrix* | level-1 | tot beobachtet | 41 von 49 Beobachtungen mit Angabe lebend/tot tot (84 %) |
| *Chaetodipterus zonatus* | level-3 | tot beobachtet | 4 von 5 Beobachtungen mit Angabe lebend/tot tot (80 %) |
| *Holacanthus clarionensis* | level-2 | wenige Beobachter | 189 von 274 Beobachtungen von 2 Personen (69 %); 59 Beobachter insgesamt |
| *Lepidonectes corallicola* | level-2 | wenige Beobachter | 155 von 215 Beobachtungen von 2 Personen (72 %); 41 Beobachter insgesamt |

## Hinweise: Namen

Diese Arten führt das Deck nicht unter dem bevorzugten Namen der Referenz-DB, sondern unter dem der Quelle, bei iNaturalist unter dem, unter dem sie in der Region zählt. Nichts zu entscheiden: Die App löst jeden davon über die Synonyme der Referenz-DB zur selben Art auf.

| Name im Deck | Subdeck | Referenz-DB |
|---|---|---|
| *Neoniphon suborbitalis* | level-2 | *Sargocentron suborbitale* |
| *Eucidaris galapagensis* | invertebrates | *Eucidaris thouarsii* |
| *Physalia utriculus* | invertebrates | *Physalia physalis* |
| *Acanthaster ellisii* | invertebrates | *Acanthaster planci* |
| *Phyllonotus erythrostomus* | invertebrates | *Hexaplex erythrostomus* |

## Verworfene Highlights

Keine.

## iNaturalist-Namen zugeordnet

Laut `recipes/inat_names.json`: iNaturalist nennt die Art anders als die Referenz-DB; die Zählung kommt zu der der Referenz-DB-Art.

| iNaturalist | Referenz-DB | iNat | Art | Beleg |
|---|---|---|---|---|
| *Haemulopsis elongata* | *Haemulopsis elongatus* | 12 | Umbenennung | https://www.inaturalist.org/taxon_changes/119848 |

## Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Aetobatus ocellatus* | 691 | Galápagos-Beobachtungen der Ostpazifik-Art Aetobatus laticeps. |
| *Dialommus macrocephalus* | 152 | Vieraugen-Schleimfisch, pendelt in der Gezeitenzone zwischen Felstümpeln und Luft. |
| *Scomberomorus sierra* | 140 | Angelfisch der Küste, meist als Fang beobachtet (iNaturalist: 12 von 17 mit Angabe lebend/tot tot). |
| *Lutjanus colorado* | 130 | Schnapper der Mangroven und Flussmündungen, meist als Fang beobachtet (iNaturalist: 9 von 12 mit Angabe lebend/tot tot). |
| *Dajaus monticola* | 123 | Flussfisch, kommt nur zum Laichen in Flussmündungen. |
| *Dormitator latifrons* | 120 | Grundel der Brackwasserlagunen und Flussmündungen, keine Begegnung am Riff. |
| *Elops affinis* | 109 | Frauenfisch der Lagunen und Flussmündungen, keine Begegnung am Riff. |
| *Thunnus albacares* | 97 | Hochsee-Thun, vor allem als Fang beobachtet, keine Begegnung am Riff. |
| *Coryphaena hippurus* | 94 | Hochseefisch, vor allem als Angelfang beobachtet (iNaturalist: 17 von 19 mit Angabe lebend/tot tot). |
| *Chanos chanos* | 90 | Milchfisch der Lagunen, Fischteiche und Flussmündungen, keine Begegnung am Riff. |

## Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Sphyrna lewini* | Schulen von Bogenstirn-Hammerhaien stehen an den Felsen von Kokosinsel, Malpelo und Darwin. | 43 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Rhincodon typus* | Der Walhai zieht an Darwin Island vorbei und sammelt sich in der Bahía de La Paz. | 65 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Mobula birostris* | Riesenmantas suchen bei San Benedicto und Socorro die Nähe von Tauchern. | 63 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Carcharhinus galapagensis* | Der Galápagoshai ist der typische Hai der ozeanischen Inseln des Ostpazifiks. | 73 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Mobula munkiana* | Munks Teufelsrochen springen im Golf von Kalifornien in riesigen Schwärmen aus dem Wasser. | 87 | Reihenfolge-Quelle, OBIS, Verbreitung, Führer | Level 1 |
| *Mola alexandrini* | Der Mondfisch lässt sich an den kalten Auftriebsstellen westlich von Isabela putzen. | 178 | Reihenfolge-Quelle, Verbreitung, Führer | Level 1 |
| *Odontaspis ferox* | Der Kleinzahn-Sandtigerhai ist an kaum einem Ort so verlässlich zu sehen wie in Malpelo. | – | OBIS, Verbreitung, Führer | Level 1 |
| *Amblyrhynchus cristatus* | Die Meerechse, einzige Echse, die im Meer frisst, weidet vor Galápagos Algen unter Wasser. | – | Verbreitung | Level 1 |
| *Zalophus wollebaeki* | Der Galápagos-Seelöwe spielt mit Schnorchlern und Tauchern. | – | Verbreitung | Level 1 |

## Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 155/159 (97 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 9: *Amblyrhynchus cristatus*, *Brachygenys jessiae*, *Gobioclinus dendriticus*, *Apogon atradorsatus*, *Lepidonectes corallicola*, *Girella freminvillii*, *Archosargus pourtalesii*, *Lythrypnus gilberti*, *Paralabrax albomaculatus*
- Arten ohne Volksnamen `de` in der Referenz-DB: 117/159 (74 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 7/159 (4 %)
- Familien ohne Volksnamen `de`: 11/60 (18 %): *Aetobatidae*, *Cheloniidae*, *Epinephelidae*, *Girellidae*, *Iguanidae*, *Mobulidae*, *Octopodidae*, *Otariidae*, *Rhinopteridae*, *Trygonorrhinidae*, *Urotrygonidae*
- Familien ohne Volksnamen `en`: 2/60 (3 %): *Iguanidae*, *Otariidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Odontaspis ferox*: OBIS, Verbreitung, Führer
- *Amblyrhynchus cristatus*: Verbreitung
- *Zalophus wollebaeki*: Verbreitung
- *Urobatis pardalis*: Reihenfolge-Quelle, Führer

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „krake“: *Octopus oculifer*, *Octopus hubbsorum*
- gleicher Volksname `de` „Schnapper“: *Lutjanus argentiventris*, *Lutjanus novemfasciatus*, *Lutjanus guttatus*

## Deck

Spalten: Rang unter den Kandidaten, Zählung der Reihenfolge-Quelle (iNat), OBIS-Nachweise ohne den iNaturalist-Datensatz, Einträge der FishBase/SeaLifeBase-Verbreitung in den Rezept-Regionen (~~durchgestrichen~~: Eintrag sagt „nicht vorhanden“), Wasser laut FishBase/SeaLifeBase, Nummer des Führers, der die Art listet.

### Level 1 (49)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 1 | *Chelonia mydas* (1818 Beobachter) | 4242 | 2248 | native ×1 | Meer | – |
| 2 | *Abudefduf troschelii* (1160 Beobachter) | 2559 | 921 | native ×2 | Meer | 1 |
| 3 | *Holacanthus passer* (1020 Beobachter) | 2507 | 2745 | native ×2 | Meer | 1 |
| 4 | *Prionurus laticlavius* (985 Beobachter) | 2454 | 122 | native ×2 | Meer | 1 |
| 5 | *Bodianus diplotaenia* (712 Beobachter) | 2419 | 2846 | native ×2 | Meer | 1 |
| 6 | *Thalassoma lucasanum* (848 Beobachter) | 2376 | 2668 | native ×2 | Meer | 1 |
| 7 | *Arothron meleagris* (1007 Beobachter) | 2315 | 1053 | native ×1 | Meer | 1 |
| 8 | *Diodon holocanthus* (1146 Beobachter) | 1999 | 527 | native ×1 | Meer | 1 |
| 9 | *Triaenodon obesus* (893 Beobachter) | 1999 | 813 | native ×2 | Meer | 1 |
| 10 | *Scarus ghobban* (640 Beobachter) | 1954 | 1654 | native ×1 | Brack/Meer | 1 |
| 11 | *Lepidochelys olivacea* (1148 Beobachter) | 1555 | 559 | native ×1 | Meer | – |
| 12 | *Ophioblennius steindachneri* (563 Beobachter) | 1289 | 2162 | native ×1 | Meer | 1 |
| 13 | *Microspathodon dorsalis* (550 Beobachter) | 1281 | 763 | native ×2 | Meer | 1 |
| 14 | *Sphoeroides annulatus* (721 Beobachter) | 1240 | 908 | native ×1 | Brack/Meer | 1 |
| 15 | *Johnrandallia nigrirostris* (468 Beobachter) | 1109 | 2089 | native ×2 | Meer | 1 |
| 16 | *Epinephelus labriformis* (475 Beobachter) | 1067 | 2802 | native ×1 | Meer | 1 |
| 17 | *Cephalopholis colonus* (363 Beobachter) | 1034 | 1279 | native ×2 | Meer | 1 |
| 18 | *Cirrhitus rivulatus* (538 Beobachter) | 1005 | 1143 | native ×1 | Meer | 1 |
| 19 | *Stegastes arcifrons* (336 Beobachter) | 994 | 1300 | native ×2 | Meer | 1 |
| 20 | *Scarus rubroviolaceus* (352 Beobachter) | 958 | 913 | native ×2 | Meer | 1 |
| 21 | *Fistularia commersonii* (444 Beobachter) | 873 | 575 | native ×1 | Meer | 1 |
| 22 | *Sufflamen verres* (384 Beobachter) | 859 | 1799 | native ×2 | Meer | 1 |
| 23 | *Balistes polylepis* (542 Beobachter) | 836 | 566 | native ×1 | Meer | 1 |
| 24 | *Carcharhinus limbatus* (537 Beobachter) | 833 | 112 | native ×1 | Brack/Meer | 1 |
| 25 | *Acanthurus xanthopterus* (401 Beobachter) | 821 | 575 | native ×1 | Meer | 1 |
| 26 | *Zanclus cornutus* (396 Beobachter) | 808 | 915 | native ×2 | Meer | 1 |
| 27 | *Lutjanus argentiventris* (396 Beobachter) | 807 | 1048 | native ×2 | Brack/Meer | 1 |
| 28 | *Cirrhitichthys oxycephalus* (296 Beobachter) | 770 | 1677 | native ×1 | Meer | 1 |
| 29 | *Stegastes beebei* (243 Beobachter) | 762 | 2133 | native ×2 | Meer | 1 |
| 30 | *Stegastes acapulcoensis* (362 Beobachter) | 757 | 107 | native ×2 | Meer | 1 |
| 31 | *Canthigaster punctatissima* (307 Beobachter) | 732 | 658 | native ×1 | Meer | 1 |
| 32 | *Eretmochelys imbricata* (418 Beobachter) | 724 | 85 | native ×1 | Brack/Meer | – |
| 33 | *Chaetodon humeralis* (356 Beobachter) | 694 | 596 | native ×1 | Meer | 1 |
| 34 | *Halichoeres nicholsi* (241 Beobachter) | 673 | 1213 | native ×1 | Meer | 1 |
| 35 | *Lutjanus viridis* (284 Beobachter) | 663 | 1270 | native ×2 | Meer | 1 |
| 36 | *Hypanus dipterurus* (397 Beobachter) | 655 | 365 | native ×1 | Meer | 1 |
| 37 | *Diodon hystrix* (456 Beobachter) | 624 | 228 | native ×1 | Meer | 1 |
| 38 | *Azurina atrilobata* (299 Beobachter) | 599 | 1024 | native ×2 | Meer | 1 |
| 39 | *Halichoeres dispilus* (196 Beobachter) | 580 | 2139 | native ×1 | Meer | 1 |
| 40 | *Cephalopholis panamensis* (282 Beobachter) | 572 | 904 | native ×1 | Meer | 1 |
| 43 | *Sphyrna lewini* (Highlight; 298 Beobachter) | 557 | 678 | native ×1 | Brack/Meer | 1 |
| 65 | *Rhincodon typus* (Highlight; 280 Beobachter) | 349 | 570 | native ×2 | Meer | 1 |
| 63 | *Mobula birostris* (Highlight; 183 Beobachter) | 351 | 164 | native ×2 | Meer | 1 |
| 73 | *Carcharhinus galapagensis* (Highlight; 160 Beobachter) | 323 | 334 | native ×2 | Meer | 1 |
| 87 | *Mobula munkiana* (Highlight; 166 Beobachter) | 249 | 35 | native ×1 | Meer | 1 |
| 178 | *Mola alexandrini* (Highlight; 54 Beobachter) | 67 | – | native ×1 | Meer | 1 |
| – | *Odontaspis ferox* (Highlight) | – | 8 | native ×2 | Meer | 1 |
| – | *Amblyrhynchus cristatus* (Highlight) | – | – | endemic ×1 | Meer | – |
| – | *Zalophus wollebaeki* (Highlight) | – | – | native ×1, stray ×1 | Meer | – |

### Level 2 (60)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 41 | *Mulloidichthys dentatus* (252 Beobachter) | 563 | 532 | native ×1 | Meer | 1 |
| 42 | *Scorpaena mystes* (298 Beobachter) | 563 | 742 | native ×2 | Meer | 1 |
| 44 | *Caranx sexfasciatus* (231 Beobachter) | 553 | 219 | native ×1 | Süß/Brack/Meer | 1 |
| 45 | *Arothron hispidus* (335 Beobachter) | 548 | 295 | native ×1 | Brack/Meer | 1 |
| 46 | *Muraena lentiginosa* (315 Beobachter) | 526 | 576 | native ×1 | Meer | 1 |
| 47 | *Brachygenys jessiae* (264 Beobachter) | 506 | 53 | endemic ×1 | Meer | 1 |
| 48 | *Thalassoma grammaticum* (159 Beobachter) | 503 | 292 | native ×2 | Meer | 1 |
| 49 | *Haemulon sexfasciatum* (224 Beobachter) | 499 | 148 | native ×1 | Meer | 1 |
| 50 | *Serranus psittacinus* (233 Beobachter) | 493 | 1132 | native ×1 | Meer | 1 |
| 51 | *Acanthurus nigricans* (160 Beobachter) | 492 | 443 | native ×2 | Meer | 1 |
| 52 | *Gymnothorax castaneus* (265 Beobachter) | 464 | 177 | native ×2 | Meer | 1 |
| 53 | *Gobioclinus dendriticus* (135 Beobachter) | 455 | 100 | endemic ×1 | Meer | 1 |
| 54 | *Caranx melampygus* (159 Beobachter) | 454 | 535 | native ×1 | Brack/Meer | 1 |
| 55 | *Acanthurus triostegus* (186 Beobachter) | 448 | 254 | native ×2 | Meer | 1 |
| 56 | *Stegastes flavilatus* (203 Beobachter) | 443 | 247 | native ×2 | Meer | 1 |
| 57 | *Rhinoptera steindachneri* (372 Beobachter) | 435 | 58 | native ×1 | Meer | 1 |
| 58 | *Pomacanthus zonipectus* (231 Beobachter) | 420 | 213 | native ×1 | Meer | 1 |
| 59 | *Hippocampus ingens* (310 Beobachter) | 409 | 172 | native ×2 | Meer | 1 |
| 60 | *Abudefduf concolor* (278 Beobachter) | 397 | 48 | native ×2 | Meer | 1 |
| 61 | *Bathygobius ramosus* (252 Beobachter) | 395 | 273 | – | Meer | 1 |
| 62 | *Haemulon maculicauda* (198 Beobachter) | 378 | 210 | native ×1 | Meer | 1 |
| 64 | *Ostracion meleagris* (153 Beobachter) | 350 | 152 | native ×1 | Meer | 1 |
| 66 | *Scarus perrico* (213 Beobachter) | 349 | 377 | native ×1 | Meer | 1 |
| 67 | *Pseudobalistes naufragium* (186 Beobachter) | 342 | 113 | native ×1 | Meer | 1 |
| 68 | *Apogon atradorsatus* (129 Beobachter) | 339 | 1266 | endemic ×1, native ×1 | Meer | 1 |
| 69 | *Lutjanus novemfasciatus* (226 Beobachter) | 339 | 491 | native ×1 | Brack/Meer | 1 |
| 70 | *Trachinotus rhodopus* (253 Beobachter) | 339 | 181 | native ×1 | Meer | 1 |
| 71 | *Mycteroperca rosacea* (124 Beobachter) | 337 | 137 | – | Meer | 1 |
| 72 | *Halichoeres notospilus* (139 Beobachter) | 325 | 277 | native ×1 | Meer | 1 |
| 74 | *Caranx caninus* (236 Beobachter) | 322 | 96 | native ×1 | Brack/Meer | 1 |
| 75 | *Chilomycterus reticulatus* (205 Beobachter) | 318 | 241 | native ×1 | Meer | 1 |
| 76 | *Gymnothorax dovii* (111 Beobachter) | 299 | 643 | native ×2 | Meer | 1 |
| 77 | *Hoplopagrus guentherii* (211 Beobachter) | 298 | 391 | native ×1 | Meer | 1 |
| 78 | *Myrichthys xysturus* (231 Beobachter) | 293 | 58 | native ×1 | Meer | 1 |
| 79 | *Aulostomus chinensis* (85 Beobachter) | 292 | 582 | native ×2 | Meer | 1 |
| 80 | *Bathygobius lineatus* (135 Beobachter) | 289 | 527 | native ×1 | Meer | 1 |
| 81 | *Echidna nebulosa* (164 Beobachter) | 289 | 98 | native ×1 | Meer | 1 |
| 82 | *Holacanthus clarionensis* (59 Beobachter) | 274 | 119 | – | Meer | 1 |
| 83 | *Hypanus longus* (164 Beobachter) | 271 | 68 | native ×1 | Meer | 1 |
| 84 | *Taeniurops meyeni* (166 Beobachter) | 269 | 146 | native ×2 | Meer | 1 |
| 85 | *Octopus oculifer* (141 Beobachter) | 257 | 209 | native ×1 | Meer | – |
| 86 | *Bodianus eclancheri* (111 Beobachter) | 249 | 734 | native ×1 | Meer | 1 |
| 88 | *Neoniphon suborbitalis* (129 Beobachter) | 245 | 399 | native ×2 | Meer | 1 |
| 89 | *Caranx caballus* (134 Beobachter) | 241 | 464 | native ×1 | Brack/Meer | 1 |
| 90 | *Microspathodon bairdii* (125 Beobachter) | 232 | 409 | native ×2 | Meer | 1 |
| 91 | *Dermatolepis dermatolepis* (98 Beobachter) | 231 | 1429 | native ×2 | Meer | 1 |
| 92 | *Aetobatus laticeps* (177 Beobachter) | 227 | 46 | native ×1 | Meer | 1 |
| 93 | *Mycteroperca olfax* (85 Beobachter) | 218 | 3070 | native ×2 | Meer | 1 |
| 94 | *Kyphosus elegans* (124 Beobachter) | 216 | 546 | native ×1 | Meer | 1 |
| 95 | *Lepidonectes corallicola* (41 Beobachter) | 215 | 768 | endemic ×1 | Meer | 1 |
| 96 | *Stegastes rectifraenum* (114 Beobachter) | 213 | 251 | – | Meer | 1 |
| 97 | *Mugil cephalus* (158 Beobachter) | 210 | 367 | native ×1 | Süß/Brack/Meer | 1 |
| 98 | *Alphestes immaculatus* (114 Beobachter) | 206 | 462 | native ×1 | Meer | 1 |
| 99 | *Malacoctenus sudensis* (150 Beobachter) | 205 | 44 | – | Meer | 1 |
| 100 | *Anisotremus taeniatus* (123 Beobachter) | 200 | 37 | – | Meer | 1 |
| 101 | *Haemulon scudderii* (106 Beobachter) | 195 | 388 | native ×1 | Meer | 1 |
| 102 | *Plagiotremus azaleus* (91 Beobachter) | 192 | 1566 | native ×1 | Meer | 1 |
| 103 | *Carcharhinus leucas* (62 Beobachter) | 189 | 34 | – | Süß/Brack/Meer | 1 |
| 104 | *Melichthys niger* (93 Beobachter) | 188 | 890 | native ×2 | Meer | 1 |
| 105 | *Urobatis pardalis* (109 Beobachter) | 184 | – | – | Meer | 1 |

### Level 3 (50)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 106 | *Kyphosus vaigiensis* | 181 | 287 | native ×1 | Meer | 1 |
| 107 | *Anisotremus espinozai* | 179 | – | native ×2 | Meer | 1 |
| 108 | *Novaculichthys taeniourus* | 175 | 211 | native ×1 | Meer | 1 |
| 109 | *Halichoeres chierchiae* | 173 | 107 | native ×1 | Meer | 1 |
| 110 | *Urobatis maculatus* | 169 | 150 | – | Meer | 1 |
| 111 | *Myripristis leiognathus* | 168 | 410 | native ×2 | Meer | 1 |
| 112 | *Forcipiger flavissimus* | 162 | 58 | native ×1 | Meer | 1 |
| 113 | *Acanthemblemaria hancocki* | 157 | 95 | – | Meer | 1 |
| 114 | *Echidna nocturna* | 156 | 127 | native ×2 | Meer | 1 |
| 115 | *Abudefduf declivifrons* | 155 | 78 | – | Meer | 1 |
| 116 | *Labrisomus xanti* | 150 | 333 | – | Meer | 1 |
| 117 | *Nematistius pectoralis* | 150 | 99 | native ×1 | Meer | 1 |
| 118 | *Sphoeroides lobatus* | 148 | 129 | native ×1 | Brack/Meer | 1 |
| 119 | *Paralabrax maculatofasciatus* | 146 | 400 | – | Meer | 1 |
| 120 | *Gymnomuraena zebra* | 142 | 136 | native ×1 | Meer | 1 |
| 121 | *Synodus lacertinus* | 140 | 382 | native ×1 | Meer | 1 |
| 122 | *Gnathanodon speciosus* | 139 | 74 | native ×1 | Meer | 1 |
| 123 | *Urobatis halleri* | 133 | 215 | – | Meer | 1 |
| 124 | *Caranx lugubris* | 132 | 224 | native ×1 | Meer | 1 |
| 125 | *Lutjanus guttatus* | 132 | 223 | native ×1 | Meer | 1 |
| 126 | *Nicholsina denticulata* | 131 | 335 | native ×1 | Meer | 1 |
| 127 | *Scarus compressus* | 131 | 360 | native ×1 | Meer | 1 |
| 128 | *Oxycirrhites typus* | 128 | 118 | native ×1 | Meer | 1 |
| 129 | *Aluterus scriptus* | 126 | 132 | native ×1 | Meer | 1 |
| 130 | *Kyphosus ocyurus* | 121 | 175 | native ×1 | Meer | 1 |
| 131 | *Urobatis concentricus* | 121 | 35 | – | Meer | 1 |
| 132 | *Anisotremus interruptus* | 118 | 333 | native ×1 | Meer | 1 |
| 133 | *Ctenochaetus marginatus* | 117 | 53 | native ×1 | Meer | 1 |
| 134 | *Heterodontus quoyi* | 116 | 165 | native ×1 | Meer | 1 |
| 135 | *Euthynnus lineatus* | 115 | 274 | native ×1 | Meer | 1 |
| 136 | *Octopus hubbsorum* | 115 | 40 | – | Meer | – |
| 137 | *Gymnothorax flavimarginatus* | 114 | 44 | native ×1 | Meer | 1 |
| 138 | *Stegastes redemptus* | 114 | 71 | – | Meer | 1 |
| 139 | *Girella freminvillii* | 113 | 674 | endemic ×1 | Meer | 1 |
| 140 | *Sphyraena idiastes* | 113 | 276 | native ×2 | Meer | 1 |
| 141 | *Bothus mancus* | 112 | 51 | native ×2 | Meer | 1 |
| 142 | *Coryphopterus urospilus* | 112 | 634 | native ×1 | Meer | 1 |
| 143 | *Gerres simillimus* | 104 | 3 | native ×1 | Brack/Meer | 1 |
| 144 | *Myripristis berndti* | 104 | 103 | native ×2 | Meer | 1 |
| 145 | *Archosargus pourtalesii* | 103 | 117 | endemic ×1 | Meer | 1 |
| 146 | *Chromis alta* | 99 | 224 | native ×2 | Meer | 1 |
| 147 | *Elacatinus puncticulatus* | 97 | 164 | – | Meer | 1 |
| 148 | *Chaetodipterus zonatus* | 94 | 142 | native ×1 | Meer | 1 |
| 149 | *Narcine entemedor* | 94 | 81 | – | Meer | 1 |
| 150 | *Lythrypnus gilberti* | 89 | 606 | endemic ×1 | Meer | 1 |
| 151 | *Zapteryx exasperata* | 89 | 47 | – | Meer | 1 |
| 152 | *Sphoeroides rosenblatti* | 88 | 38 | – | Brack/Meer | 1 |
| 153 | *Styracura pacifica* | 88 | 4 | native ×1 | Meer | 1 |
| 154 | *Paralabrax albomaculatus* | 86 | 755 | endemic ×1 | Meer | 1 |
| 155 | *Seriola rivoliana* | 84 | 1078 | native ×1 | Meer | 1 |

## Grenzfälle

Je 10 Arten vor und nach jeder Level-Grenze, in der Reihenfolge, in der die Levels sie nehmen (Highlights ab Level 2 übersprungen).

### Level 1/2

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 31 | *Canthigaster punctatissima* (307 Beobachter) | 732 | 658 | native ×1 | Meer | 1 | 1 |
| 32 | *Eretmochelys imbricata* (418 Beobachter) | 724 | 85 | native ×1 | Brack/Meer | – | 1 |
| 33 | *Chaetodon humeralis* (356 Beobachter) | 694 | 596 | native ×1 | Meer | 1 | 1 |
| 34 | *Halichoeres nicholsi* (241 Beobachter) | 673 | 1213 | native ×1 | Meer | 1 | 1 |
| 35 | *Lutjanus viridis* (284 Beobachter) | 663 | 1270 | native ×2 | Meer | 1 | 1 |
| 36 | *Hypanus dipterurus* (397 Beobachter) | 655 | 365 | native ×1 | Meer | 1 | 1 |
| 37 | *Diodon hystrix* (456 Beobachter) | 624 | 228 | native ×1 | Meer | 1 | 1 |
| 38 | *Azurina atrilobata* (299 Beobachter) | 599 | 1024 | native ×2 | Meer | 1 | 1 |
| 39 | *Halichoeres dispilus* (196 Beobachter) | 580 | 2139 | native ×1 | Meer | 1 | 1 |
| 40 | *Cephalopholis panamensis* (282 Beobachter) | 572 | 904 | native ×1 | Meer | 1 | 1 |
| | **Grenze** | | | | | | |
| 41 | *Mulloidichthys dentatus* (252 Beobachter) | 563 | 532 | native ×1 | Meer | 1 | 2 |
| 42 | *Scorpaena mystes* (298 Beobachter) | 563 | 742 | native ×2 | Meer | 1 | 2 |
| 44 | *Caranx sexfasciatus* (231 Beobachter) | 553 | 219 | native ×1 | Süß/Brack/Meer | 1 | 2 |
| 45 | *Arothron hispidus* (335 Beobachter) | 548 | 295 | native ×1 | Brack/Meer | 1 | 2 |
| 46 | *Muraena lentiginosa* (315 Beobachter) | 526 | 576 | native ×1 | Meer | 1 | 2 |
| 47 | *Brachygenys jessiae* (264 Beobachter) | 506 | 53 | endemic ×1 | Meer | 1 | 2 |
| 48 | *Thalassoma grammaticum* (159 Beobachter) | 503 | 292 | native ×2 | Meer | 1 | 2 |
| 49 | *Haemulon sexfasciatum* (224 Beobachter) | 499 | 148 | native ×1 | Meer | 1 | 2 |
| 50 | *Serranus psittacinus* (233 Beobachter) | 493 | 1132 | native ×1 | Meer | 1 | 2 |
| 51 | *Acanthurus nigricans* (160 Beobachter) | 492 | 443 | native ×2 | Meer | 1 | 2 |

### Level 2/3

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 96 | *Stegastes rectifraenum* (114 Beobachter) | 213 | 251 | – | Meer | 1 | 2 |
| 97 | *Mugil cephalus* (158 Beobachter) | 210 | 367 | native ×1 | Süß/Brack/Meer | 1 | 2 |
| 98 | *Alphestes immaculatus* (114 Beobachter) | 206 | 462 | native ×1 | Meer | 1 | 2 |
| 99 | *Malacoctenus sudensis* (150 Beobachter) | 205 | 44 | – | Meer | 1 | 2 |
| 100 | *Anisotremus taeniatus* (123 Beobachter) | 200 | 37 | – | Meer | 1 | 2 |
| 101 | *Haemulon scudderii* (106 Beobachter) | 195 | 388 | native ×1 | Meer | 1 | 2 |
| 102 | *Plagiotremus azaleus* (91 Beobachter) | 192 | 1566 | native ×1 | Meer | 1 | 2 |
| 103 | *Carcharhinus leucas* (62 Beobachter) | 189 | 34 | – | Süß/Brack/Meer | 1 | 2 |
| 104 | *Melichthys niger* (93 Beobachter) | 188 | 890 | native ×2 | Meer | 1 | 2 |
| 105 | *Urobatis pardalis* (109 Beobachter) | 184 | – | – | Meer | 1 | 2 |
| | **Grenze** | | | | | | |
| 106 | *Kyphosus vaigiensis* | 181 | 287 | native ×1 | Meer | 1 | 3 |
| 107 | *Anisotremus espinozai* | 179 | – | native ×2 | Meer | 1 | 3 |
| 108 | *Novaculichthys taeniourus* | 175 | 211 | native ×1 | Meer | 1 | 3 |
| 109 | *Halichoeres chierchiae* | 173 | 107 | native ×1 | Meer | 1 | 3 |
| 110 | *Urobatis maculatus* | 169 | 150 | – | Meer | 1 | 3 |
| 111 | *Myripristis leiognathus* | 168 | 410 | native ×2 | Meer | 1 | 3 |
| 112 | *Forcipiger flavissimus* | 162 | 58 | native ×1 | Meer | 1 | 3 |
| 113 | *Acanthemblemaria hancocki* | 157 | 95 | – | Meer | 1 | 3 |
| 114 | *Echidna nocturna* | 156 | 127 | native ×2 | Meer | 1 | 3 |
| 115 | *Abudefduf declivifrons* | 155 | 78 | – | Meer | 1 | 3 |

### Level 3/nicht im Deck

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 146 | *Chromis alta* | 99 | 224 | native ×2 | Meer | 1 | 3 |
| 147 | *Elacatinus puncticulatus* | 97 | 164 | – | Meer | 1 | 3 |
| 148 | *Chaetodipterus zonatus* | 94 | 142 | native ×1 | Meer | 1 | 3 |
| 149 | *Narcine entemedor* | 94 | 81 | – | Meer | 1 | 3 |
| 150 | *Lythrypnus gilberti* | 89 | 606 | endemic ×1 | Meer | 1 | 3 |
| 151 | *Zapteryx exasperata* | 89 | 47 | – | Meer | 1 | 3 |
| 152 | *Sphoeroides rosenblatti* | 88 | 38 | – | Brack/Meer | 1 | 3 |
| 153 | *Styracura pacifica* | 88 | 4 | native ×1 | Meer | 1 | 3 |
| 154 | *Paralabrax albomaculatus* | 86 | 755 | endemic ×1 | Meer | 1 | 3 |
| 155 | *Seriola rivoliana* | 84 | 1078 | native ×1 | Meer | 1 | 3 |
| | **Grenze** | | | | | | |
| 156 | *Trachinotus stilbe* | 84 | 112 | native ×1 | Meer | 1 | – |
| 157 | *Malacanthus brevirostris* | 83 | 33 | native ×1 | Meer | 1 | – |
| 158 | *Elagatis bipinnulata* | 81 | 609 | native ×1 | Meer | 1 | – |
| 159 | *Heteroconger klausewitzi* | 81 | 90 | endemic ×1 | Meer | 1 | – |
| 160 | *Anisotremus scapularis* | 80 | 627 | native ×1 | Meer | 1 | – |
| 161 | *Halichoeres discolor* | 80 | 23 | native ×1 | Meer | 1 | – |
| 162 | *Kuhlia mugil* | 80 | 237 | native ×2 | Brack/Meer | 1 | – |
| 163 | *Malacoctenus tetranemus* | 78 | 264 | native ×1 | Meer | 1 | – |
| 164 | *Malacoctenus zonogaster* | 78 | 152 | endemic ×1 | Meer | 1 | – |
| 165 | *Apogon pacificus* | 76 | 89 | native ×1 | Meer | 1 | – |

## Abgleich mit Führern

### 1. Smithsonian: Shorefishes of the Tropical Eastern Pacific

- 1480 Namen, 1462 Arten aufgelöst, 17 Namen nicht aufgelöst
- Deck-Arten im Führer: 152/159
  - Level 1: 44/49
  - Level 2: 59/60
  - Level 3: 49/50
- Kandidaten im Führer, aber nicht im Deck: 267

**Im Deck, nicht im Führer** (Verdacht: Fehlbestimmung, falsch verortet oder Süßwasser):

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer | Level |
|---|---|---|---|---|---|---|---|
| 1 | *Chelonia mydas* (1818 Beobachter) | 4242 | 2248 | native ×1 | Meer | – | 1 |
| 11 | *Lepidochelys olivacea* (1148 Beobachter) | 1555 | 559 | native ×1 | Meer | – | 1 |
| 32 | *Eretmochelys imbricata* (418 Beobachter) | 724 | 85 | native ×1 | Brack/Meer | – | 1 |
| – | *Amblyrhynchus cristatus* (Highlight) | – | – | endemic ×1 | Meer | – | 1 |
| – | *Zalophus wollebaeki* (Highlight) | – | – | native ×1, stray ×1 | Meer | – | 1 |
| 85 | *Octopus oculifer* (141 Beobachter) | 257 | 209 | native ×1 | Meer | – | 2 |
| 136 | *Octopus hubbsorum* | 115 | 40 | – | Meer | – | 3 |

**Im Führer und häufig, aber nicht im Deck** (Kandidaten; die 30 häufigsten):

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Führer |
|---|---|---|---|---|---|---|
| 156 | *Trachinotus stilbe* | 84 | 112 | native ×1 | Meer | 1 |
| 157 | *Malacanthus brevirostris* | 83 | 33 | native ×1 | Meer | 1 |
| 158 | *Elagatis bipinnulata* | 81 | 609 | native ×1 | Meer | 1 |
| 159 | *Heteroconger klausewitzi* | 81 | 90 | endemic ×1 | Meer | 1 |
| 160 | *Anisotremus scapularis* | 80 | 627 | native ×1 | Meer | 1 |
| 161 | *Halichoeres discolor* | 80 | 23 | native ×1 | Meer | 1 |
| 162 | *Kuhlia mugil* | 80 | 237 | native ×2 | Brack/Meer | 1 |
| 163 | *Malacoctenus tetranemus* | 78 | 264 | native ×1 | Meer | 1 |
| 164 | *Malacoctenus zonogaster* | 78 | 152 | endemic ×1 | Meer | 1 |
| 165 | *Apogon pacificus* | 76 | 89 | native ×1 | Meer | 1 |
| 166 | *Carcharhinus albimarginatus* | 76 | 52 | native ×2 | Meer | 1 |
| 167 | *Stegastes leucorus* | 75 | 159 | – | Meer | 1 |
| 168 | *Heteropriacanthus carolinus* | 74 | – | native ×1 | Meer | 1 |
| 169 | *Nexilosus latifrons* | 74 | 102 | native ×1 | Meer | 1 |
| 170 | *Muraena clepsydra* | 73 | 93 | native ×1 | Meer | 1 |
| 171 | *Oplegnathus insignis* | 72 | 381 | native ×1 | Meer | 1 |
| 172 | *Xanthichthys mento* | 72 | 445 | native ×2 | Meer | 1 |
| 173 | *Calamus brachysomus* | 70 | 269 | native ×1 | Meer | 1 |
| 174 | *Iniistius pavo* | 70 | 42 | native ×1 | Meer | 1 |
| 175 | *Carcharhinus falciformis* | 68 | 212 | native ×2 | Meer | 1 |
| 176 | *Diplobatis ommata* | 68 | 159 | – | Meer | 1 |
| 177 | *Haemulon flaviguttatum* | 68 | 158 | – | Meer | 1 |
| 179 | *Oligoplites altus* | 66 | 117 | – | Brack/Meer | 1 |
| 180 | *Acanthemblemaria crockeri* | 65 | 246 | – | Meer | 1 |
| 181 | *Lutjanus aratus* | 63 | 220 | native ×1 | Meer | 1 |
| 182 | *Scorpaenodes xyris* | 63 | 648 | native ×2 | Meer | 1 |
| 183 | *Microlepidotus lethopristis* | 61 | 18 | endemic ×1 | Meer | 1 |
| 184 | *Cantherhines dumerilii* | 60 | 100 | native ×1 | Meer | 1 |
| 185 | *Mycteroperca jordani* | 58 | 55 | – | Meer | 1 |
| 186 | *Rypticus bicolor* | 58 | 546 | native ×1 | Meer | 1 |

<details><summary>Nicht aufgelöste Namen des Führers</summary>

*Alepocephalus convexifrons*, *Asquamiceps pacificus*, *Elacatinus rubrifrons*, *Pinnichthys atrimelum*, *Acyrtus arturo*, *Gobiesox lanceolatus*, *Gobiesox varius*, *Paraclinus asper*, *Coralliozetus clausus*, *Omobranchus sewalli*, *Baldwinella eos*, *Stellifer imiceps*, *Stellifer scierus*, *Stellifer simulus*, *Stellifer strabo*, *Stellifer typicus*, *Stellifer vermicularis*

</details>

## Änderungen gegenüber dem bestehenden Deck

- neu: 1: *Palythoa mutuki*
- entfallen: 1: *Glycymeris gigantea*

## Subdeck `corals` (9)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 36 Taxa (Seiten: 1)
- OBIS: 97 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 28
  - zu wenige Nachweise: 28

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Pocillopora damicornis* | Die Blumenkohlkoralle baut die meisten der wenigen Korallenriffe des Ostpazifiks, etwa vor Panama und der Kokosinsel. | – | Reihenfolge-Quelle, OBIS | corals |
| *Pavona gigantea* | Die Riesen-Pavona bildet im Ostpazifik meterhohe Korallenstöcke, die Taucher an Panamas und Costa Ricas Riffen sehen. | 2 | Reihenfolge-Quelle, OBIS, Verbreitung | corals |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 8/9 (89 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 9/9 (100 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/9 (0 %)
- Familien ohne Volksnamen `de`: 4/4 (100 %): *Agariciidae*, *Dendrophylliidae*, *Pocilloporidae*, *Poritidae*
- Familien ohne Volksnamen `en`: 4/4 (100 %): *Agariciidae*, *Dendrophylliidae*, *Pocilloporidae*, *Poritidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Pavona duerdeni*: Reihenfolge-Quelle

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

Keine.

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Tubastraea coccinea* | 409 | 603 | native ×1 | Meer | Hexacorallia |
| 2 | *Pavona gigantea* (Highlight; 71 Beobachter) | 141 | 592 | native ×2 | Meer | Hexacorallia |
| 3 | *Porites lobata* | 64 | 2124 | native ×1 | Meer | Hexacorallia |
| 4 | *Pavona duerdeni* | 42 | – | – | Meer | Hexacorallia |
| 5 | *Porites panamensis* | 36 | 19 | – | Meer | Hexacorallia |
| 6 | *Pavona varians* | 25 | 227 | native ×1 | Meer | Hexacorallia |
| 7 | *Gardineroseris planulata* | 23 | 98 | native ×1 | Meer | Hexacorallia |
| 8 | *Tubastraea tagusensis* | 22 | 13 | native ×1 | Meer | Hexacorallia |
| – | *Pocillopora damicornis* (Highlight; 14 Beobachter) | 19 | 93 | – | Meer | Hexacorallia |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 1 | *Tubastraea coccinea* | 409 | 603 | native ×1 | Meer | Hexacorallia | ja |
| 3 | *Porites lobata* | 64 | 2124 | native ×1 | Meer | Hexacorallia | ja |
| 4 | *Pavona duerdeni* | 42 | – | – | Meer | Hexacorallia | ja |
| 5 | *Porites panamensis* | 36 | 19 | – | Meer | Hexacorallia | ja |
| 6 | *Pavona varians* | 25 | 227 | native ×1 | Meer | Hexacorallia | ja |
| 7 | *Gardineroseris planulata* | 23 | 98 | native ×1 | Meer | Hexacorallia | ja |
| 8 | *Tubastraea tagusensis* | 22 | 13 | native ×1 | Meer | Hexacorallia | ja |
| | **Grenze** | | | | | | |

### Nicht aufgelöste Namen

Keine.

## Subdeck `invertebrates` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 1705 Taxa (Seiten: 4)
- OBIS: 6205 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 501
  - zu wenige Nachweise: 436
  - von Hand ausgeschlossen: 30
  - kein Meeresfisch: 21
  - schon in einem anderen Subdeck: 9
  - nur tiefer als die Tauchgrenze: 5

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Grapsus grapsus* | 7708 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Cardisoma crassum* | 2104 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Ocypode gaudichaudii* | 1483 | Geisterkrabbe, lebt am trockenen Sandstrand. |
| *Nerita scabricosta* | 1260 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Goniopsis pulchra* | 824 | Mangrovenkrabbe, lebt im Wurzelwerk und Schlick über dem Wasser. |
| *Pachygrapsus socius* | 534 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Siphonaria gigas* | 454 | Napfschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Chiton stokesii* | 449 | Käferschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Vasula melones* | 311 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Nerita funiculata* | 282 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Crucibulum spinosum* | 229 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 24 von 25 Beobachtungen mit Angabe „tot“). |
| *Callinectes arcuatus* | 224 | Schwimmkrabbe der Lagunen und Flussmündungen, vor allem als Fang auf Märkten beobachtet. |
| *Porpita porpita* | 218 | Treibt an der Oberfläche der Hochsee und wird vor allem angespült am Strand beobachtet, keine Begegnung am Riff. |
| *Ucides occidentalis* | 212 | Mangrovenkrabbe, lebt im Wurzelwerk und Schlick über dem Wasser. |
| *Arca pacifica* | 187 | Archenmuschel der Mangroven, lebt im Schlick zwischen den Wurzeln. |
| *Cerithium stercusmuscarum* | 178 | Schnecke des Schlickwatts und der Mangroven, bei Ebbe über dem Wasser. |
| *Emerita rathbunae* | 161 | Maulwurfskrebs, gräbt sich in der Brandung des Sandstrands ein. |
| *Tivela byronensis* | 159 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 11 von 12 Beobachtungen mit Angabe „tot“). |
| *Argopecten ventricosus* | 153 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 11 von 11 Beobachtungen mit Angabe „tot“). |
| *Strombus gracilior* | 153 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 7 von 8 mit Angabe lebend/tot tot). |
| *Arenaeus mexicanus* | 139 | Schwimmkrabbe der Lagunen und Flussmündungen, vor allem als Fang auf Märkten beobachtet. |
| *Geograpsus lividus* | 136 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Chama coralloides* | 135 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 11 von 12 mit Angabe lebend/tot tot). |
| *Persististrombus granulatus* | 133 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 12 von 12 mit Angabe lebend/tot tot). |
| *Chiton virgulatus* | 132 | Käferschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Porcellio laevis* | 132 | Landassel, kein Meerestier. |
| *Chiton articulatus* | 128 | Käferschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Clibanarius digueti* | 122 | Einsiedlerkrebs der Gezeitentümpel an der Felsküste. |
| *Lepas anserifera* | 119 | Entenmuschel auf Treibgut, wird vor allem angespült am Strand beobachtet. |
| *Glycymeris gigantea* | 114 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 17 von 18 Beobachtungen mit Angabe „tot“). |

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Hymenocera picta* | Die Harlekingarnele frisst nur Seesterne und ist einer der begehrtesten Funde für Unterwasserfotografen. | 135 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 39/40 (98 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 1: *Tambja mullineri*
- Arten ohne Volksnamen `de` in der Referenz-DB: 32/40 (80 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 15/40 (38 %)
- Familien ohne Volksnamen `de`: 31/31 (100 %): *Acanthasteridae*, *Aeolidiidae*, *Aplysiidae*, *Cidaridae*, *Conidae*, *Cypraeidae*, *Diadematidae*, *Diogenidae*, *Echinometridae*, *Fasciolariidae*, *Hipponicidae*, *Holothuriidae*, *Inachidae*, *Margaritidae*, *Muricidae*, *Ophidiasteridae*, *Ophiocomidae*, *Oreasteridae*, *Oziidae*, *Palaemonidae*, *Palinuridae*, *Physaliidae*, *Plakobranchidae*, *Polyceridae*, *Serpulidae*, *Stichopodidae*, *Strombidae*, *Toxopneustidae*, *Turbinidae*, *Veneridae*, *Zoanthidae*
- Familien ohne Volksnamen `en`: 17/31 (55 %): *Aeolidiidae*, *Cidaridae*, *Diadematidae*, *Echinometridae*, *Inachidae*, *Margaritidae*, *Ophidiasteridae*, *Ophiocomidae*, *Oreasteridae*, *Oziidae*, *Physaliidae*, *Plakobranchidae*, *Polyceridae*, *Serpulidae*, *Stichopodidae*, *Toxopneustidae*, *Zoanthidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Holothuria inornata*: Reihenfolge-Quelle

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

Keine.

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Pentaceraster cumingi* | 1247 | 800 | native ×1 | Meer | Asteroidea |
| 2 | *Eucidaris galapagensis* (Quelle: *Eucidaris thouarsii*) | 1244 | 1611 | native ×1 | Meer | Echinoidea |
| 3 | *Phataria unifascialis* | 895 | 713 | native ×1 | Meer | Asteroidea |
| 4 | *Nidorellia armata* | 885 | 1028 | native ×1 | Meer | Asteroidea |
| 5 | *Tripneustes depressus* | 829 | 350 | native ×1 | Meer | Echinoidea |
| 6 | *Elysia diomedea* | 798 | 88 | – | Meer | Gastropoda |
| 7 | *Physalia utriculus* | 682 | 6 | native ×1 | Meer | Hydrozoa |
| 8 | *Echinometra vanbrunti* | 662 | 297 | native ×1 | Meer | Echinoidea |
| 9 | *Pharia pyramidata* | 618 | 446 | native ×1 | Meer | Asteroidea |
| 10 | *Diadema mexicanum* | 518 | 735 | native ×1 | Meer | Echinoidea |
| 11 | *Isostichopus fuscus* | 398 | 11909 | native ×1 | Meer | Holothuroidea |
| 12 | *Panulirus inflatus* | 358 | 5 | – | Meer | Malacostraca |
| 13 | *Aplysia californica* | 305 | 29 | native ×1 | Meer | Gastropoda |
| 14 | *Acanthaster ellisii* (Quelle: *Acanthaster solaris*) | 291 | 57 | native ×1 | Meer | Asteroidea |
| 15 | *Toxopneustes roseus* | 284 | 142 | native ×1 | Meer | Echinoidea |
| 16 | *Hexaplex princeps* | 277 | 1124 | native ×1 | Meer | Gastropoda |
| 17 | *Holothuria lubrica* | 266 | – | native ×1 | Meer | Holothuroidea |
| 18 | *Titanostrombus galeatus* | 260 | 43 | native ×1 | Meer | Gastropoda |
| 19 | *Panulirus penicillatus* | 245 | 10978 | native ×2 | Meer | Malacostraca |
| 20 | *Panulirus gracilis* | 231 | 6986 | native ×1 | Meer | Malacostraca |
| 21 | *Ophiocoma aethiops* | 216 | 130 | native ×1 | Meer | Ophiuroidea |
| 22 | *Macrocypraea cervinetta* | 215 | 99 | – | Meer | Gastropoda |
| 23 | *Tambja mullineri* | 203 | 221 | endemic ×1 | Meer | Gastropoda |
| 24 | *Spurilla braziliana* | 188 | 5 | – | Meer | Gastropoda |
| 25 | *Triplofusus princeps* | 170 | 244 | – | Meer | Gastropoda |
| 26 | *Megapitaria squalida* | 169 | 148 | native ×1 | Meer | Bivalvia |
| 27 | *Pinctada mazatlanica* | 169 | 58 | native ×1 | Meer | Bivalvia |
| 28 | *Stenorhynchus debilis* | 165 | 201 | native ×1 | Meer | Malacostraca |
| 29 | *Calcinus explorator* | 151 | 42 | native ×1 | Meer | Malacostraca |
| 30 | *Turbo fluctuosus* | 148 | 87 | – | Meer | Gastropoda |
| 31 | *Conus purpurascens* | 146 | 146 | native ×1 | Meer | Gastropoda |
| 32 | *Conus nux* | 141 | 110 | native ×1 | Meer | Gastropoda |
| 33 | *Phyllonotus erythrostomus* | 137 | 59 | – | Meer | Gastropoda |
| 34 | *Holothuria atra* | 132 | 124 | native ×1 | Meer | Holothuroidea |
| 35 | *Pilosabia trigona* | 121 | 57 | native ×1 | Meer | Gastropoda |
| 36 | *Spirobranchus incrassatus* | 119 | – | native ×1 | Meer | Polychaeta |
| 37 | *Holothuria inornata* | 116 | – | – | Meer | Holothuroidea |
| 38 | *Ozius verreauxii* | 114 | 28 | native ×1 | Meer | Malacostraca |
| 39 | *Palythoa mutuki* | 114 | – | native ×1 | Meer | Hexacorallia |
| 135 | *Hymenocera picta* (Highlight; 30 Beobachter) | 33 | 4 | native ×1 | Meer | Malacostraca |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 30 | *Turbo fluctuosus* | 148 | 87 | – | Meer | Gastropoda | ja |
| 31 | *Conus purpurascens* | 146 | 146 | native ×1 | Meer | Gastropoda | ja |
| 32 | *Conus nux* | 141 | 110 | native ×1 | Meer | Gastropoda | ja |
| 33 | *Phyllonotus erythrostomus* | 137 | 59 | – | Meer | Gastropoda | ja |
| 34 | *Holothuria atra* | 132 | 124 | native ×1 | Meer | Holothuroidea | ja |
| 35 | *Pilosabia trigona* | 121 | 57 | native ×1 | Meer | Gastropoda | ja |
| 36 | *Spirobranchus incrassatus* | 119 | – | native ×1 | Meer | Polychaeta | ja |
| 37 | *Holothuria inornata* | 116 | – | – | Meer | Holothuroidea | ja |
| 38 | *Ozius verreauxii* | 114 | 28 | native ×1 | Meer | Malacostraca | ja |
| 39 | *Palythoa mutuki* | 114 | – | native ×1 | Meer | Hexacorallia | ja |
| | **Grenze** | | | | | | |
| 40 | *Exaiptasia diaphana* | 109 | 13 | – | Meer | ? | nein |
| 41 | *Architectonica nobilis* | 99 | 51 | – | Meer | ? | nein |
| 42 | *Crucibulum scutellatum* | 98 | 114 | native ×1 | Meer | ? | nein |
| 43 | *Conus gladiator* | 96 | 65 | native ×1 | Meer | ? | nein |
| 44 | *Cerithium maculosum* | 95 | 7 | – | Meer | ? | nein |
| 45 | *Fissurella virescens* | 94 | 49 | native ×1 | Meer | ? | nein |
| 46 | *Palaemon ritteri* | 93 | 39 | native ×1 | Meer | ? | nein |
| 47 | *Astropyga pulvinata* | 90 | 20 | native ×1 | Meer | ? | nein |
| 48 | *Eurythoe complanata* | 90 | 83 | native ×1 | Meer | ? | nein |
| 49 | *Modiolus capax* | 90 | 67 | native ×1 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>815 Namen</summary>

*Coenobita compressus* (5775), *Hartnollius quadratus* (2063), *Ocypode occidentalis* (788), *Dolabrifera nicaraguana* (769), *Heliaster kubiniji* (498), *Eriphia squamata* (496), *Heliaster cumingi* (379), *Uca princeps* (362), *Lytechinus semituberculatus* (341), *Caviturritella leucostoma* (288), *Mithrodia bradleyi* (284), *Stramonita biserialis* (280), *Acanthais brevidentata* (266), *Chromolaichma sedna* (266), *Mexicardia procera* (261), *Carditamera affinis* (259), *Plicopurpura columellaris* (256), *Hysteroconcha lupanaria* (250), *Jenneria pustulata* (247), *Cardites tricolor* (239), *Calcinus californiensis* (233), *Felimare californiensis* (203), *Aratus pacificus* (199), *Bunodosoma californicum* (199), *Stylocheilus rickettsi* (191), *Calcinus obscurus* (186), *Cubaris murina* (169), *Bunodosoma grande* (168), *Minuca galapagensis* (167), *Columbella fuscata* (165), *Felimare agassizii* (155), *Pseudozonaria arabicula* (154), *Armases angustum* (153), *Johngarthia oceanica* (149), *Vitta luteofasciata* (139), *Muricanthus nigritus* (126), *Ophiocomella alexandri* (126), *Leucozonia cerata* (124), *Iliochione subrugosa* (122), *Opeatostoma pseudodon* (115), *Notocochlis chemnitzii* (109), *Cerithium adustum* (108), *Cerithideopsis californica* (104), *Eriphides hispida* (102), *Vasula speciosa* (102), *Chromolaichma dalli* (100), *Morum tuberculosum* (99), *Felimida norrisi* (98), *Leptuca crenulata* (98), *Leukoma grata* (96), *Cronius edwardsii* (94), *Venezillo stuckchensis* (94), *Armadillidium vulgare* (91), *Leptuca musica* (90), *Oliva spicata* (90), *Supplanaxis planicostatus* (89), *Calyptraea mamillaris* (82), *Pseudozonaria nigropunctata* (82), *Sarasinula plebeia* (82), *Columbella major* (80), *Ischnochiton muscarius* (80), *Mulinia pallida* (77), *Phyllodoce tuberculosa* (75), *Chiton sulcatus* (74), *Cypraecassis coarctata* (69), *Volutella caestus* (69), *Oliva incrassata* (65), *Orthalicus princeps* (65), *Agaronia testacea* (64), *Actinostella bradleyi* (60), *Echinaster tenuispina* (59), *Columbella strombiformis* (58), *Felimida sphoni* (58), *Aniculus elegans* (55), *Pseudozonaria annettae* (55), *Chionopsis gnidia* (54), *Encope galapagensis* (54), *Antidrymaeus sulphureus* (53), *Caviturritella gonostoma* (53), *Littoraria zebra* (53), *Strophocardia megastropha* (53), *Naria albuginosa* (52), *Oxynoe aliciae* (52), *Ophioderma panamense* (50), *Caviturritella banksii* (49), *Dallocardia radula* (49), *Cypraecassis tenuis* (47), *Noetia reversa* (47), *Pleurobranchus digueti* (47), *Cryptolepas rhachianecti* (46), *Larkinia grandis* (46), *Carditamera bajaensis* (45), *Felimida baumanni* (45), *Anthopleura mariscali* (44), *Clypeolum latissimum* (44), *Cucullaearca reeveana* (43), *Sanguinolaria tellinoides* (43), *Strigilla chroma* (43), *Tetraclita panamensis* (43), *Strigatella tristis* (42), *Glossaulax reclusiana* (41), *Leptuca latimanus* (41), *Muricanthus radix* (41), *Pusula radians* (40), *Tribulus planospira* (40), *Trizopagurus magnificus* (40), *Leptuca terpsichores* (39), *Rumina decollata* (38), *Edmundsella bertschi* (37), *Chione tumens* (36), *Chthamalus anisopoma* (36), *Donax assimilis* (36), *Ventrificus ventricosa* (35), *Aplysia hooveri* (34), *Luidia phragma* (34), *Neorapana tuberculata* (34), *Ovachlamys fulgens* (34), *Semicassis centiquadrata* (34), *Alanbeuella corrugata* (33), *Anteaeolidiella chromosoma* (33), *Sultana sultana* (33), *Antisabia panamensis* (32), *Crambe panamensis* (32), *Gemophos sanguinolentus* (32), *Euglandina gigantea* (31), *Pusio elegans* (31), *Leidyula moreleti* (30), *Paulia horrida* (30), *Americardia planicostata* (29), *Chiton goodallii* (29), *Isoaulactinia hespervolita* (29), *Jorunna osae* (29), *Pachyoliva semistriata* (29), *Cornu aspersum* (28), *Flabellinopsis iodinea* (28), *Glyptograpsus impressus* (28), *Neotiara lens* (28), *Polybranchia mexicana* (28), *Potimirim glabra* (28), *Subulina octona* (28), *Lottia fascicularis* (27), *Olivella volutella* (27), *Tyrannodoris leonis* (27), *Baeolidia moebii* (26), *Columbella haemastoma* (26), *Lamelliconcha concinna* (26), *Leptuca helleri* (26), *Monoplex vestitus* (26), *Muricea plantaginea* (26), *Thaisella kiosquiformis* (26), *Tikoconus costaricanus* (26), *Vokesimurex ruthae* (26), *Agathistoma verrucosum* (25), *Lamarcka mutabilis* (25), *Anadara obesa* (24), *Conus edaphus* (24), *Ischnochiton dispar* (24), *Goniofusus dupetitthouarsi* (23), *Mitrella delicata* (23), *Favorinus elenalexiae* (22), *Leucozonia tuberculata* (22), *Muricea purpurea* (22), *Uca stylifera* (22), *Fissurella gemmata* (21), *Limaria pacifica* (21), *Liocerithium judithae* (21), *Oliva polpasta* (21), *Pseudopusula sanguinea* (21), *Armases occidentale* (20), *Axinactis delessertii* (20), *Cubaris flavobrunnea* (20), *Geitodoris mavis* (20), *Gemophos gemmatus* (20), *Hybolophus gibbosus* (20), *Neorapana muricata* (20), *Oxymeris strigata* (20), *Phrontis luteostoma* (20), *Bostrycapulus latebrus* (19), *Bradybaena similaris* (19), *Bulbaeolidia sulphurea* (19), *Corbicula largillierti* (19), *Echinolittorina dubiosa* (19), *Lunarca brevifrons* (19), *Apiocardia obovalis* (18), *Cerithideopsis montagnei* (18), *Epidendrium billeeanum* (18), *Lamelliconcha unicolor* (18), *Leiaster teres* (18), *Acanthochitona exquisita* (17), *Anachis fluctuata* (17), *Anteaeolidiella ireneae* (17), *Columbella labiosa* (17), *Ellobium stagnale* (17), *Ischnochiton tridentatus* (17), *Onchidella steindachneri* (17), *Samla telja* (17), *Tegula rugosa* (17), *Terrazoanthus patagonichus* (17), *Chaetopleura lurida* (16), *Hypterita helicoides* (16), *Hysteroconcha rosea* (16), *Lissachatina fulica* (16), *Penethais triangularis* (16), *Zenopontonia soror* (16), *Cuthona destinyae* (15), *Phataria mionactis* (15), *Terebra robusta* (15), *Bostrycapulus calyptraeiformis* (14), *Calyptraea conica* (14), *Naesiotus amastroides* (14), *Oliva truncata* (14), *Pseudobiceros deliae* (14), *Turritriton gibbosus* (14), *Uca ornata* (14), *Agaronia griseoalba* (13), *Echinolittorina conspersa* (13), *Lamelliconcha vinacea* (13), *Linisa texasiana* (13), *Naesiotus tortuganus* (13), *Neoterebra variegata* (13), *Petruca panamensis* (13), *Psammotella bertini* (13), *Scurria stipulata* (13), *Stigmaulax broderipiana* (13), *Vitularia salebrosa* (13), *Xanthodius sternberghii* (13), *Harvella elegans* (12), *Labyrinthus uncigerus* (12), *Lanthonia grantii* (12), *Leptuca stenodactylus* (12), *Mithraculus nodosus* (12), *Monoplex macrodon* (12), *Phyllocoma scalariformis* (12), *Stenoplax mariposa* (12), *Terebra ornata* (12), *Alpheus richardsoni* (11), *Anachis rugosa* (11), *Axinactis inaequalis* (11), *Harpa crenata* (11), *Lirophora mariae* (11), *Lysmata argentopunctata* (11), *Mytella strigata* (11), *Rhinocoryne humboldti* (11), *Siphonaria costata* (11), *Solenosteira macrospira* (11), *Uvanilla olivacea* (11), *Venezillo parvus* (11), *Vullietoliva splendidula* (11), *Acrosterigma pristipleura* (10), *Amphiaster insignis* (10), *Callyspongia californica* (10), *Carditamera radiata* (10), *Ctena galapagana* (10), *Diplosolenodes occidentalis* (10), *Felimida marislae* (10), *Hermissenda opalescens* (10), *Homalocantha oxyacantha* (10), *Northia northiae* (10), *Pacifigorgia darwinii* (10), *Parametaria dupontii* (10), *Parametaria macrostoma* (10), *Petrolisthes sanfelipensis* (10), *Phrontis tiarula* (10), *Temnoconcha cognata* (10), *Uvanilla unguis* (10), *Acanthochitona hirudiniformis* (9), *Engina tabogaensis* (9), *Fissurella obscura* (9), *Fissurella spongiosa* (9), *Fugleria illota* (9), *Johngarthia cocoensis* (9), *Littoraria variegata* (9), *Manucomplanus varians* (9), *Mellita notabilis* (9), *Mexacanthina angelica* (9), *Monoplex wiegmanni* (9), *Naesiotus basiplicatus* (9), *Pagurus benedicti* (9), *Papyridea aspersa* (9), *Petricolaria cognata* (9), *Rabdotus sufflatus* (9), *Triops longicaudatus* (9), *Agaronia propatula* (8), *Aplysina chiriquiensis* (8), *Bostrycapulus urraca* (8), *Callyspongia acapulcaensis* (8), *Cardites crassicostatus* (8), *Eurytellina regia* (8), *Fissurella deroyae* (8), *Labyrinthus otis* (8), *Minuca osa* (8), *Oliva undatella* (8), *Pacifigorgia symbiotica* (8), *Pagurus lepidus* (8), *Petrolisthes hirtipes* (8), *Pseudogaetice americanus* (8), *Sheldonella olssoni* (8), *Thylacodes oryzatus* (8), *Tritonicula pickensi* (8), *Tyrannodoris tigris* (8), *Uca monilifera* (8), *Xerarionta areolata* (8), *Antipathozoanthus hickmani* (7), *Enaeta barnesii* (7), *Gulella bicolor* (7), *Laevicardium elenense* (7), *Lottia atrata* (7), *Lottia stanfordiana* (7), *Mactrellona clisia* (7), *Monoplex lignarius* (7), *Neptunazurea porterae* (7), *Niveria pacifica* (7), *Phrontis nassiformis* (7), *Pseudoceros josei* (7), *Sapphirina* (7), *Sheldonella delgada* (7), *Sinanodonta pacifica* (7), *Terebra formosa* (7), *Uca heteropleura* (7), *Venezillo gigas* (7), *Zetecopsis zeteki* (7), *Anachis scalarina* (6), *Aplysina revillagigedi* (6), *Atrimitra effusa* (6), *Bulimulus* (6), *Chloeia pseudeuglochis* (6), *Cymia tectum* (6), *Drymaeus serperastrum* (6), *Felimare lapislazuli* (6), *Lamelliconcha paytensis* (6), *Lottia discors* (6), *Lottia mitella* (6), *Naesiotus rimatus* (6), *Naesiotus ustulatus* (6), *Neoterebra aspera* (6), *Onchidella hansi* (6), *Paguristes sanguinimanus* (6), *Pagurus nanodes* (6), *Parazoanthus darwini* (6), *Parvanachis pygmaea* (6), *Petrolisthes edwardsii* (6), *Pustulatirus sanguineus* (6), *Tucetona multicostata* (6), *Vokesimurex recurvirostris* (6), *Acar rostae* (5), *Allopeas gracile* (5), *Anadara aequatorialis* (5), *Anadara emarginata* (5), *Aplysina encarnacionae* (5), *Brissus obesus* (5), *Calloarca alternata* (5), *Chionopsis pulicaria* (5), *Crepidula marginalis* (5), *Dardanus janethaigae* (5), *Diodora digueti* (5), *Eurytellina rubescens* (5), *Gemophos ringens* (5), *Hesione panamenea* (5), *Heterogorgia hickmani* (5), *Lamelliconcha tortuosa* (5), *Leptarionta venusta* (5), *Leptuca festae* (5), *Leukoma asperrima* (5), *Leukoma columbiensis* (5), *Leukoma pertincta* (5), *Lima tetrica* (5), *Linisa behrii* (5), *Mesembrinus costaricensis* (5), *Mexacanthina lugubris* (5), *Minuca ecuadoriensis* (5), *Pallifera costaricensis* (5), *Panamitra gigantea* (5), *Persicula tessellata* (5), *Petrolisthes donadio* (5), *Polygona socorroensis* (5), *Rabdotus dealbatus* (5), *Speloeophorus schmitti* (5), *Stomolophus* (5), *Succinea clarionensis* (5), *Trigonostoma goniostoma* (5), *Aliena parva* (4), *Anachis boivini* (4), *Belocaulus angustipes* (4), *Caryocorbula ovulata* (4), *Chthamalus panamensis* (4), *Dictyodendrilla dendyi* (4), *Echinolittorina apicina* (4), *Eurytellina simulans* (4), *Favartia vittata* (4), *Felaniella sericata* (4), *Fissurella nigrocincta* (4), *Glaucilla thompsoni* (4), *Inuda luarna* (4), *Kalolophus antillarum* (4), *Leptuca bacillopilosa* (4), *Leptuca beebei* (4), *Leptuca oerstedi* (4), *Leptuca saltitanta* (4), *Littoraria varia* (4), *Lysiosquilla lisa* (4), *Marsupina nana* (4), *Mesembrinus ziegleri* (4), *Microcithara harpiformis* (4), *Minuca herradurensis* (4), *Minuca zacae* (4), *Monoplex keenae* (4), *Neoterebra armillata* (4), *Neoterebra tuberculosa* (4), *Ochetoclava gemmata* (4), *Parhippolyte cavernicola* (4), *Petricola insignis* (4), *Phyllodoce novaehollandiae* (4), *Polygyra cereolus* (4), *Potamocarcinus magnus* (4), *Prunum sapotilla* (4), *Pseudobiceros bajae* (4), *Pseudoceros mexicanus* (4), *Pseudochama picta* (4), *Simnia arcuata* (4), *Simomactra dolabriformis* (4), *Spirobranchus minutus* (4), *Strombina maculosa* (4), *Succinea bettii* (4), *Supplanaxis obsoletus* (4), *Terebra argosyia* (4), *Tivela delessertii* (4), *Trigoniocardia granifera* (4), *Trochomodulus catenulatus* (4), *Anachis pardalis* (3), *Anadara bifrons* (3), *Aspella hastula* (3), *Aspella pyramidalis* (3), *Atya innocous* (3), *Beckianum beckianum* (3), *Berthella grovesi* (3), *Callistochiton elenensis* (3), *Caracolus marginella* (3), *Caryocorbula amethystina* (3), *Cataleptodius taboganus* (3), *Catolasmus pilsbryi* (3), *Chthamalus southwardorum* (3), *Columbella paytensis* (3), *Columbella sonsonatensis* (3), *Cyanoplax beanii* (3), *Dermomurex indentatus* (3), *Diaulula nayarita* (3), *Doriopsilla davebehrensi* (3), *Engina maura* (3), *Engina pulchra* (3), *Epialtus minimus* (3), *Euclia cassidiformis* (3), *Eugorgia aurantiaca* (3), *Eugorgia multifida* (3), *Euvola perulus* (3), *Favartia erosa* (3), *Faxonius virilis* (3), *Felimida macfarlandi* (3), *Gari panamensis* (3), *Gyroscala statuminata* (3), *Happia zeteki* (3), *Hesperaptyxis cinereus* (3), *Histiomena marginata* (3), *Isocheles ingowehrtmanni* (3), *Johngarthia malpilensis* (3), *Leptarionta costaricensis* (3), *Leptuca deichmanni* (3), *Leucosilia jurinii* (3), *Limacus flavus* (3), *Limenandra confusa* (3), *Lottia acutapex* (3), *Lottia pediculus* (3), *Luidia superba* (3), *Mesembrinus emeus* (3), *Mitrella pulchrior* (3), *Naesiotus dentifer* (3), *Naesiotus nux* (3), *Naesiotus wolfi* (3), *Naticarius caneloensis* (3), *Noetia magna* (3), *Olivella cocosensis* (3), *Onchidella binneyi* (3), *Pacifigorgia rubripunctata* (3), *Phrontis pagoda* (3), *Prostheceraeus fitae* (3), *Pseudothelphusa rechingeri* (3), *Semele sowerbyi* (3), *Sesarma aequatoriale* (3), *Solenosteira anomala* (3), *Stenoplax sonorana* (3), *Tellidora burneti* (3), *Tellinidella purpurea* (3), *Thylacodes margaritaceus* (3), *Tonicia arnheimi* (3), *Tucetona bicolor* (3), *Xerarionta veatchii* (3), *Acanthochitona ferreirai* (2), *Achelous xantusii* (2), *Ala cornuta* (2), *Anachis fulva* (2), *Anachis lentiginosa* (2), *Anachis nigrofusca* (2), *Aphera tessellata* (2), *Armases magdalenense* (2), *Atya margaritacea* (2), *Bifurcium bicanaliferum* (2), *Bivetopsia chrysostoma* (2), *Callianax biplicata* (2), *Callistochiton expressus* (2), *Calyptraea lichen* (2), *Colubraria jordani* (2), *Crucibulum pectinatum* (2), *Cyrtopleura crucigera* (2), *Deroceras laeve* (2), *Donax transversus* (2), *Dorsina dorsata* (2), *Euceramus panatelus* (2), *Euglandina striata* (2), *Eupleura vokesorum* (2), *Eurytellina inaequistriata* (2), *Gemophos janellii* (2), *Hastula luctuosa* (2), *Helicina orbiculata* (2), *Hertleinia mitriformis* (2), *Hespererato scabriuscula* (2), *Hesperisternia vibex* (2), *Humboldtiana ootamorum* (2), *Hysteroconcha dione* (2), *Iridopagurus occidentalis* (2), *Ischioscia variegata* (2), *Jorunna tempisquensis* (2), *Laevicaulis alte* (2), *Lamelliconcha alternata* (2), *Leptinaria unilamellata* (2), *Leptuca umbratila* (2), *Leukoma beili* (2), *Macron aethiops* (2), *Mactrellona subalata* (2), *Mammilla caprae* (2), *Megalobrachium sinuimanus* (2), *Mesembrinus sulcosus* (2), *Microeuraphia eastropacensis* (2), *Minuca argillicola* (2), *Minuca brevifrons* (2), *Mitromica solitaria* (2), *Murexsul armatus* (2), *Muricea austera* (2), *Naesiotus achatellinus* (2), *Naesiotus spirifer* (2), *Natica lunaris* (2), *Niparaya regiscorona* (2), *Okenia academica* (2), *Oliva julieta* (2), *Oliva pindarina* (2), *Onchidella lesliei* (2), *Pachycheles panamensis* (2), *Papyridea curvicostata* (2), *Pascula rufonotata* (2), *Pelia pacifica* (2), *Penethais callaoensis* (2), *Perplicaria clarki* (2), *Petrolisthes crenulatus* (2), *Petrolisthes nobilii* (2), *Phimochirus roseus* (2), *Phos crassus* (2), *Phrontis complanata* (2), *Phrontis versicolor* (2), *Placida brookae* (2), *Plicatula spondylopsis* (2), *Pomacea flagellata* (2), *Pseudochama corrugata* (2), *Pseudopusula californiana* (2), *Pseudothelphusa sonorensis* (2), *Purpurellus pinniger* (2), *Pustulatirus hemphilli* (2), *Seila assimilata* (2), *Semele formosa* (2), *Strigilla cicercula* (2), *Strigilla sincera* (2), *Strombina recurva* (2), *Talitroides topitotum* (2), *Tegula picta* (2), *Thyca callista* (2), *Tomoberthella martensi* (2), *Tyche lamellifrons* (2), *Uca intermedia* (2), *Vermicularia frisbeyae* (2), *Vokesimurex tricoronis* (2), *Acartia* (1), *Achelous iridescens* (1), *Acromegalomma coloratum* (1), *Aethra scutata* (1), *Agathistoma cortezianum* (1), *Agathistoma ligulatum* (1), *Agathistoma marianum* (1), *Allopeas clavulinum* (1), *Alpheus hyeyoungae* (1), *Alpheus javieri* (1), *Ambigolimax valentianus* (1), *Americhiton arragonites* (1), *Amphithrax bellii* (1), *Anachis atramentaria* (1), *Aplysina clathrata* (1), *Arcinella californica* (1), *Arcitalitrus sylvaticus* (1), *Arene socorroensis* (1), *Armadillidium nasatum* (1), *Armases americanum* (1), *Ascidia sideralis* (1), *Astrodictyum panamense* (1), *Atrimitra idae* (1), *Atya dressleri* (1), *Atya scabra* (1), *Bailya anomala* (1), *Barynaias caldwellii* (1), *Berendtia taylori* (1), *Bermudella pellucida* (1), *Brachidontes puntarenensis* (1), *Calliostoma bonita* (1), *Callistochiton pulchrior* (1), *Callistoplax retusa* (1), *Cancellaria decussata* (1), *Cancellaria indentata* (1), *Cancellaria jayana* (1), *Cancellaria obesa* (1), *Cardites grayi* (1), *Carminodoris bramale* (1), *Caryocorbula biradiata* (1), *Caryocorbula otra* (1), *Cerithium gallapaginis* (1), *Cerithium nicaraguense* (1), *Chama producta* (1), *Chioneryx squamosa* (1), *Chondrilla pacifica* (1), *Chondrilla verrucosa* (1), *Chrysaora* (1), *Chthamalus hedgecocki* (1), *Cliona vallartensis* (1), *Colubraria lucasensis* (1), *Crepidula rostrata* (1), *Ctena mexicana* (1), *Cyanoplax keepiana* (1), *Cyclothyca corrugata* (1), *Cypraecassis wilmae* (1), *Dactylonida mexicana* (1), *Daldorfia trigona* (1), *Dallocardia quadragenaria* (1), *Diodora pica* (1), *Divalinga perparvula* (1), *Donax caelatus* (1), *Drymaeus josephus* (1), *Dulcerana granularis* (1), *Edmundsella vansyoci* (1), *Encope californica* (1), *Endectyon hispitumulus* (1), *Eoacmaea semirubida* (1), *Epialtoides paradigmus* (1), *Epitonium hexagonum* (1), *Epitonium hindsii* (1), *Epitonium obtusum* (1), *Epitonium reflexum* (1), *Eriphia granulosa* (1), *Eubranchus yolandae* (1), *Euclia balboae* (1), *Euglandina carminensis* (1), *Euglandina rosea* (1), *Euglandina singleyana* (1), *Euglandina turris* (1), *Favartia lappa* (1), *Felimare amalguae* (1), *Felimida galexorum* (1), *Ficopomatus miamiensis* (1), *Fissurella macrotrema* (1), *Geodia media* (1), *Globivenus isocardia* (1), *Glycymeris lintea* (1), *Glyptoxanthus labyrinthicus* (1), *Glyptoxanthus meandricus* (1), *Goniodoridella cochimi* (1), *Helicina amoena* (1), *Helicina funcki* (1), *Helicina monteverdensis* (1), *Hemimycale polyboletus* (1), *Henricia nana* (1), *Herbstia camptacantha* (1), *Herbstia pyriformis* (1), *Hesperaptyxis ambustus* (1), *Heterocrypta craneae* (1), *Holothuria viridiaurantia* (1), *Humboldtiana durangoensis* (1), *Hydra viridissima* (1), *Hyotissa quercinus* (1), *Incidostoma giganteum* (1), *Isara swainsonii* (1), *Ischnochiton tenuisculptus* (1), *Janolus anulatus* (1), *Janua* (1), *Leiosolenus aristatus* (1), *Leopecten diegensis* (1), *Leporimetis cognata* (1), *Leptuca batuenta* (1), *Leptuca coloradensis* (1), *Leptuca inaequalis* (1), *Leptuca tenuipedis* (1), *Leptuca tomentosa* (1), *Littoraria aberrans* (1), *Lottia argrantesta* (1), *Lottia dalliana* (1), *Lottia immaculata* (1), *Lottia strongiana* (1), *Lysmata galapagensis* (1), *Macoploma lamproleuca* (1), *Marionia kinoi* (1), *Marseniotta perspicua* (1), *Melampus mousleyi* (1), *Melanella* (1), *Mellita kanakoffi* (1), *Mesembrinus attenuatus* (1), *Mesembrinus hegewischi* (1), *Mesotomura echinata* (1), *Mexichromis tica* (1), *Minyocerus kirki* (1), *Mitrella santabarbarensis* (1), *Monostiolum pictum* (1), *Moreiradromia sarraburei* (1), *Mulinia modesta* (1), *Murexsul skoglundae* (1), *Muricea squarrosa* (1), *Mytella tumbezensis* (1), *Naesiotus montezuma* (1), *Naesiotus pallidior* (1), *Nassarius myristicatus* (1), *Nassarius nodicinctus* (1), *Neobernaya spadicea* (1), *Neodoclea boneti* (1), *Neoterebra carolae* (1), *Neoterebra frigata* (1), *Neoterebra larvaeformis* (1), *Neotiara muricata* (1), *Neotiara sphoni* (1), *Neotrypaea costaricensis* (1), *Norrisia norrisii* (1), *Notoacmea biradiata* (1), *Nuttallina crossota* (1), *Oliva kerstitchi* (1), *Omalacantha bicornuta* (1), *Ophiocomella schmitti* (1), *Orthalicus decolor* (1), *Pachyoliva columellaris* (1), *Pacifigorgia dampieri* (1), *Pagurus rhabdotus* (1), *Panopeus purpureus* (1), *Paphonotia elliptica* (1), *Persicula phrygia* (1), *Petricola exarata* (1), *Petrolisthes occidentalis* (1), *Phlogocardia belcheri* (1), *Pinnixa plectrophoros* (1), *Pittieria* (1), *Planocera tridentata* (1), *Plicatula penicillata* (1), *Polinices panamaensis* (1), *Politoleda polita* (1), *Polymesoda notabilis* (1), *Pomacea maculata* (1), *Psammotreta dombei* (1), *Psammotreta pura* (1), *Pseudobiceros stellae* (1), *Pseudopusula geigeri* (1), *Pseudozonaria aequinoctialis* (1), *Pteropurpura erinaceoides* (1), *Ptychophallus tristani* (1), *Pusio pagodus* (1), *Pyruclia bulbulus* (1), *Pyruclia solida* (1), *Ranilia angustata* (1), *Raninoides benedicti* (1), *Reticutriton lineatus* (1), *Rhizophysa eysenhardtii* (1), *Sardorchestia gracilis* (1), *Semele californica* (1), *Semele elliptica* (1), *Semele rosea* (1), *Septifer zeteki* (1), *Siphonaria aequilirata* (1), *Siphonaria pica* (1), *Sonorella cananea* (1), *Steironepion piperatum* (1), *Stenoplax magdalenensis* (1), *Subcancilla directa* (1), *Subcancilla edithrexae* (1), *Subcancilla hindsii* (1), *Symethis garthi* (1), *Tellinella zacae* (1), *Tenuicorbula tenuis* (1), *Tetragrapsus jouyi* (1), *Thormora setosior* (1), *Thylacodes eruciformis* (1), *Thylaeodus indentatus* (1), *Tornatellides chathamensis* (1), *Trajana perideris* (1), *Trigonostoma breve* (1), *Trigonostoma elegantulum* (1), *Trimusculus stellatus* (1), *Triops newberryi* (1), *Trivettea papalotla* (1), *Tryonigens remondi* (1), *Turritella radula* (1), *Turritriton kobelti* (1), *Unidentia angelvaldesi* (1), *Venezillo longispinis* (1), *Vermicularia pellucida* (1), *Vitta consobrina* (1), *Vokesimurex lividus* (1), *Zetecopsis westonensis* (1), *Zoanthus kuroshio* (1)

</details>

## Nicht aufgelöste Namen der Reihenfolge-Quelle

Die Referenz-DB der App kennt diese Namen nicht; die App fände sie auch nicht.

| Name | iNat |
|---|---|
| *Micropterus nigricans* | 77 |
| *Pterygoplichthys* | 77 |
| *Coralliozetus clausus* | 3 |
| *Eretmobrycon scleroparius* | 3 |
| *Elacatinus rubrifrons* | 2 |
| *Eretmobrycon terrabensis* | 2 |
| *Paraclinus asper* | 1 |
| *Stellifer scierus* | 1 |
| *Stellifer strabo* | 1 |
| *Stellifer typicus* | 1 |
