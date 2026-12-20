# Bericht: Arabisches Meer & Golf von Oman (`recipes/arabian_sea.json`)

Erzeugt von `scripts/build_deck.py`. Daten bestimmen die Reihenfolge, Verbreitungsdaten und Führer bestätigen das Vorkommen, die Highlights sind von Hand gewählt.

- Referenz-DB: v3 (FishBase v26.06, SeaLifeBase v26.06)
- Salz/Süß: FishBase/SeaLifeBase v25.04 (species.parquet)
- iNaturalist: 507 Taxa (Seiten: 2)
- OBIS: 834 Arten mit Nachweisen außer iNaturalist
- Bild: https://upload.wikimedia.org/wikipedia/commons/thumb/b/b8/Pez_mariposa_ar%C3%A1bigo_%28Chaetodon_melapterus%29%2C_islas_Ad_Dimaniyat%2C_Om%C3%A1n%2C_2024-08-13%2C_DD_77.jpg/330px-Pez_mariposa_ar%C3%A1bigo_%28Chaetodon_melapterus%29%2C_islas_Ad_Dimaniyat%2C_Om%C3%A1n%2C_2024-08-13%2C_DD_77.jpg — Diego Delso, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Pez_mariposa_ar%C3%A1bigo_(Chaetodon_melapterus),_islas_Ad_Dimaniyat,_Om%C3%A1n,_2024-08-13,_DD_77.jpg

## Gebiete

- iNaturalist: Oman (7356), United Arab Emirates (7359), Qatar (7357), Bahrain (10284), Kuwait (7355)
- OBIS: Persischer Golf (schließt die iranische Küste ein), Golf von Oman und Arabisches Meer vor Nordoman (schließt die iranische Küste ein), Arabisches Meer vor Zentral- und Südoman
- FishBase/SeaLifeBase-Verbreitung: 512, 784, 634, 048, 414

## Übersicht

- Arten der Reihenfolge-Quelle, aufgelöst: 502; nicht aufgelöst: 3
- ausgeschlossen: 332
  - zu wenige Nachweise: 293
  - von Hand ausgeschlossen: 21
  - kein Meeresfisch: 16
  - nur tiefer als die Tauchgrenze: 1
  - zu klein: 1
- Kandidaten nach den Filtern: 170
- Deck: 70 Arten (Level 1: 45, Level 2: 25, Level 3: 0); Umfang laut Rezept 40/60/50 plus Highlights, Mindestzählung je Level 20/20/20
- Highlights: 5 im Deck, 0 verworfen

## Zu entscheiden

Warnungen, keine Ausschlüsse: Jede Zeile wird im Rezept entschieden (`exclude` mit Grund, Level) oder bewusst belassen. Schwellen: `warnings` im Rezept.

| Art | Subdeck | Warnung | Zahlen |
|---|---|---|---|
| *Diodon holocanthus* | level-1 | tot beobachtet | 8 von 10 Beobachtungen mit Angabe lebend/tot tot (80 %) |
| *Amphiprion omanensis* | level-1 | wenige Beobachter | 5 von 9 Beobachtungen von 2 Personen (56 %); 6 Beobachter insgesamt |
| *Chlorurus sordidus* | level-2 | wenige Beobachter | 18 von 30 Beobachtungen von 2 Personen (60 %); 12 Beobachter insgesamt |
| *Pterois miles* | level-2 | wenige Beobachter | 13 von 23 Beobachtungen von 2 Personen (57 %); 12 Beobachter insgesamt |
| *Halichoeres marginatus* | level-2 | wenige Beobachter | 15 von 22 Beobachtungen von 2 Personen (68 %); 6 Beobachter insgesamt |
| *Pomacentrus leptus* | level-2 | wenige Beobachter | 10 von 20 Beobachtungen von 2 Personen (50 %); 8 Beobachter insgesamt |

## Verworfene Highlights

Keine.

## iNaturalist-Namen zugeordnet

Laut `recipes/inat_names.json`: iNaturalist nennt die Art anders als die Referenz-DB; die Zählung kommt zu der der Referenz-DB-Art.

| iNaturalist | Referenz-DB | iNat | Art | Beleg |
|---|---|---|---|---|
| *Eviotops punyit* | *Eviota punyit* | 9 | Umbenennung | https://www.inaturalist.org/taxon_changes/178918 |
| *Pinnoctopus ornatus* | *Callistoctopus ornatus* | 3 | Umbenennung | https://www.inaturalist.org/taxon_changes/172615 |
| *Pinnoctopus luteus* | *Callistoctopus luteus* | 1 | Umbenennung | https://www.inaturalist.org/taxon_changes/172616 |

## Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Aphaniops stoliczkanus* | 101 | Kärpfling der Küstenlagunen, Salzmarschen und Khors, keine Begegnung am Riff. |
| *Cyclichthys orbicularis* | 70 | Lebt überwiegend über Sand- und Schlickgrund bis 170 m, im Riff nur gelegentlich; in der Region fast nur als Strandfund beobachtet (iNaturalist: 10 von 11 mit Angabe lebend/tot tot). |
| *Terapon jarbua* | 44 | Küstenfisch über Sand, in Flussmündungen und Lagunen, keine Begegnung am Riff. |
| *Monodactylus argenteus* | 38 | Fisch der Mangroven, Häfen und Flussmündungen, keine Begegnung am Riff. |
| *Carcharhinus limbatus* | 35 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Chanos chanos* | 24 | Milchfisch der Lagunen, Fischteiche und Flussmündungen, keine Begegnung am Riff. |
| *Rhizoprionodon acutus* | 19 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Carcharhinus sorrah* | 17 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Alticus kirkii* | 15 | Springschleimfisch, lebt auf Felsen in der Spritzwasserzone über der Wasserlinie. |
| *Sphyrna mokarran* | 15 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Carcharhinus dussumieri* | 13 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Scomberomorus commerson* | 13 | Angelfisch der Küste, fast nur als Fang auf dem Fischmarkt beobachtet. |
| *Himantura uarnak* | 12 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Euthynnus affinis* | 10 | Thun der Hochsee und Küste, fast nur als Fang auf dem Fischmarkt beobachtet. |
| *Istiblennius pox* | 10 | Felsenspringer, lebt in Gezeitentümpeln und auf Felsen über der Brandung. |
| *Carcharhinus brevipinna* | 9 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Hemipristis elongata* | 8 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Loxodon macrorhinus* | 7 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Aetomylaeus wafickii* | 6 | Fast nur als Fang auf dem Fischmarkt beobachtet (iNaturalist), Taucher treffen ihn hier kaum. |
| *Boleophthalmus dussumieri* | 6 | Schlammspringer, lebt auf dem Schlickwatt außerhalb des Wassers. |
| *Istiblennius edentulus* | 6 | Felsenspringer, lebt in Gezeitentümpeln und auf Felsen über der Brandung. |

## Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Rhincodon typus* | Walhaie sammeln sich vor Katar (Al Shaheen) und ziehen durch die Daymaniyat-Inseln. | 93 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Dugong dugon* | Im Persischen Golf lebt die zweitgrößte Dugong-Population der Welt. | – | Verbreitung | Level 1 |
| *Mobula birostris* | Riesenmantas besuchen im Herbst die Riffe vor Musandam und den Daymaniyat-Inseln. | – | Verbreitung | Level 1 |
| *Amphiprion omanensis* | Der Oman-Anemonenfisch kommt nur an der Küste Omans und des Jemen vor. | 102 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Megaptera novaeangliae* | Vor Oman lebt die einzige Buckelwal-Population, die nie wandert. | – | Verbreitung | Level 1 |

## Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 67/70 (96 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 27/70 (39 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/70 (0 %)
- Familien ohne Volksnamen `de`: 7/37 (19 %): *Balaenopteridae*, *Cheloniidae*, *Dugongidae*, *Epinephelidae*, *Mobulidae*, *Octopodidae*, *Sepiidae*
- Familien ohne Volksnamen `en`: 0/37 (0 %)

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Dugong dugon*: Verbreitung
- *Mobula birostris*: Verbreitung
- *Megaptera novaeangliae*: Verbreitung

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

Keine.

## Deck

Spalten: Rang unter den Kandidaten, Zählung der Reihenfolge-Quelle (iNat), OBIS-Nachweise ohne den iNaturalist-Datensatz, Einträge der FishBase/SeaLifeBase-Verbreitung in den Rezept-Regionen (~~durchgestrichen~~: Eintrag sagt „nicht vorhanden“), Wasser laut FishBase/SeaLifeBase.

### Level 1 (45)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 1 | *Chelonia mydas* (225 Beobachter) | 386 | 7955 | native ×4 | Meer |
| 2 | *Pomacanthus maculosus* (76 Beobachter) | 139 | 13 | native ×5 | Meer |
| 3 | *Abudefduf vaigiensis* (64 Beobachter) | 106 | 14 | native ×5 | Meer |
| 4 | *Scolopsis ghanam* (54 Beobachter) | 105 | 12 | native ×5 | Meer |
| 5 | *Ostracion cyanurus* (45 Beobachter) | 96 | 28 | native ×5 | Meer |
| 6 | *Lutjanus argentimaculatus* (54 Beobachter) | 92 | 3 | native ×5 | Süß/Brack/Meer |
| 7 | *Gymnothorax undulatus* (39 Beobachter) | 90 | 8 | native ×5 | Brack/Meer |
| 8 | *Acanthosepion pharaonis* (51 Beobachter) | 85 | 6 | native ×5 | Meer |
| 9 | *Chaetodon melapterus* (42 Beobachter) | 83 | 85 | native ×5 | Meer |
| 10 | *Amphiprion clarkii* (38 Beobachter) | 82 | 5 | native ×5 | Meer |
| 11 | *Gymnothorax favagineus* (37 Beobachter) | 75 | – | native ×1 | Brack/Meer |
| 12 | *Acanthopagrus bifasciatus* (37 Beobachter) | 70 | 7 | native ×5 | Brack/Meer |
| 13 | *Acanthurus sohal* (45 Beobachter) | 70 | 4 | native ×5 | Meer |
| 14 | *Pteropterus antennatus* (29 Beobachter) | 69 | 4 | native ×1 | Meer |
| 15 | *Chaetodon nigropunctatus* (39 Beobachter) | 68 | 18 | native ×5 | Meer |
| 16 | *Diodon holocanthus* (46 Beobachter) | 65 | 1 | native ×1 | Meer |
| 17 | *Cephalopholis hemistiktos* (31 Beobachter) | 64 | 15 | native ×5 | Meer |
| 18 | *Scarus persicus* (26 Beobachter) | 62 | 1 | native ×5 | Meer |
| 19 | *Gymnothorax nudivomer* (25 Beobachter) | 59 | – | native ×1 | Meer |
| 20 | *Diodon hystrix* (36 Beobachter) | 57 | 1 | native ×1 | Meer |
| 21 | *Eretmochelys imbricata* (44 Beobachter) | 57 | 182 | native ×4 | Brack/Meer |
| 22 | *Gymnothorax griseus* (24 Beobachter) | 57 | – | native ×1 | Meer |
| 23 | *Cheilinus lunulatus* (29 Beobachter) | 52 | 1 | native ×5 | Meer |
| 24 | *Dascyllus trimaculatus* (24 Beobachter) | 51 | 25 | native ×5 | Meer |
| 25 | *Rhinecanthus assasi* (36 Beobachter) | 50 | 8 | native ×5 | Meer |
| 26 | *Pomacanthus imperator* (27 Beobachter) | 46 | – | native ×1 | Meer |
| 27 | *Thalassoma lunare* (23 Beobachter) | 46 | 4 | native ×5 | Meer |
| 28 | *Odonus niger* (35 Beobachter) | 43 | 4 | native ×1 | Meer |
| 29 | *Flavocaranx bajad* (21 Beobachter) | 40 | 6 | native ×5 | Meer |
| 30 | *Heniochus acuminatus* (27 Beobachter) | 40 | 11 | native ×5 | Brack/Meer |
| 31 | *Zebrasoma xanthurum* (25 Beobachter) | 40 | 7 | native ×5 | Meer |
| 32 | *Fistularia commersonii* (27 Beobachter) | 37 | 2 | native ×1 | Meer |
| 33 | *Pseudochromis aldabraensis* (20 Beobachter) | 37 | 30 | native ×5 | Meer |
| 34 | *Parupeneus margaritatus* (21 Beobachter) | 34 | 28 | native ×5 | Meer |
| 35 | *Caretta caretta* (25 Beobachter) | 33 | 788 | native ×3 | Meer |
| 36 | *Epinephelus stoliczkae* (22 Beobachter) | 33 | 2 | native ×1 | Meer |
| 37 | *Caesio varilineata* (20 Beobachter) | 32 | 8 | native ×5 | Meer |
| 38 | *Carcharhinus melanopterus* (18 Beobachter) | 32 | 1 | native ×5 | Brack/Meer |
| 39 | *Labroides dimidiatus* (22 Beobachter) | 32 | 9 | native ×5 | Meer |
| 40 | *Octopus cyanea* (17 Beobachter) | 31 | – | native ×5 | Meer |
| 93 | *Rhincodon typus* (Highlight; 9 Beobachter) | 11 | 25 | native ×5 | Meer |
| – | *Dugong dugon* (Highlight) | – | – | native ×4 | Meer |
| – | *Mobula birostris* (Highlight) | – | – | native ×1 | Meer |
| 102 | *Amphiprion omanensis* (Highlight; 6 Beobachter) | 9 | 18 | native ×1 | Meer |
| – | *Megaptera novaeangliae* (Highlight) | – | – | native ×5 | Meer |

### Level 2 (25)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 41 | *Chlorurus sordidus* (12 Beobachter) | 30 | – | native ×5 | Brack/Meer |
| 42 | *Cryptocentrus lutheri* (16 Beobachter) | 30 | 4 | native ×5 | Meer |
| 43 | *Lutjanus fulviflamma* (24 Beobachter) | 29 | 10 | native ×5 | Brack/Meer |
| 44 | *Chaetodon collare* (16 Beobachter) | 28 | 38 | native ×1 | Meer |
| 45 | *Diodon liturosus* (17 Beobachter) | 28 | – | native ×1 | Meer |
| 46 | *Ecsenius pulcher* (13 Beobachter) | 28 | 39 | native ×5 | Meer |
| 47 | *Arothron stellatus* (20 Beobachter) | 27 | 10 | native ×5 | Brack/Meer |
| 48 | *Pastinachus sephen* (18 Beobachter) | 26 | 2 | native ×5 | Süß/Brack/Meer |
| 49 | *Abudefduf sordidus* (15 Beobachter) | 24 | 2 | native ×1 | Brack/Meer |
| 50 | *Platax teira* (15 Beobachter) | 24 | – | native ×5 | Meer |
| 51 | *Epinephelus coioides* (17 Beobachter) | 23 | 2 | native ×5 | Brack/Meer |
| 52 | *Pardachirus marmoratus* (11 Beobachter) | 23 | 2 | native ×5 | Meer |
| 53 | *Pterois miles* (12 Beobachter) | 23 | 5 | native ×5 | Meer |
| 54 | *Taeniurops meyeni* (13 Beobachter) | 23 | – | native ×5 | Meer |
| 55 | *Canthigaster valentini* (16 Beobachter) | 22 | 1 | native ×1 | Meer |
| 56 | *Chaetodon pictus* (13 Beobachter) | 22 | 2 | native ×1 | Meer |
| 57 | *Gerres longirostris* (18 Beobachter) | 22 | 1 | native ×5 | Süß/Brack/Meer |
| 58 | *Halichoeres marginatus* (6 Beobachter) | 22 | 4 | native ×5 | Meer |
| 59 | *Torpedo sinuspersici* (12 Beobachter) | 22 | 3 | native ×5 | Brack/Meer |
| 60 | *Sufflamen fraenatum* (19 Beobachter) | 21 | – | native ×1 | Meer |
| 61 | *Ostorhinchus aureus* (15 Beobachter) | 20 | 17 | native ×1 | Meer |
| 62 | *Pomacentrus leptus* (8 Beobachter) | 20 | 5 | native ×5 | Meer |
| 63 | *Scomberoides commersonnianus* (18 Beobachter) | 20 | – | native ×5 | Brack/Meer |
| 64 | *Stegostoma tigrinum* (15 Beobachter) | 20 | – | native ×5 | Brack/Meer |
| 65 | *Tylosurus choram* (14 Beobachter) | 20 | – | native ×1 | Meer |

### Level 3 (0)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|

## Grenzfälle

Je 10 Arten vor und nach jeder Level-Grenze, in der Reihenfolge, in der die Levels sie nehmen (Highlights ab Level 2 übersprungen).

### Level 1/2

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 31 | *Zebrasoma xanthurum* (25 Beobachter) | 40 | 7 | native ×5 | Meer | 1 |
| 32 | *Fistularia commersonii* (27 Beobachter) | 37 | 2 | native ×1 | Meer | 1 |
| 33 | *Pseudochromis aldabraensis* (20 Beobachter) | 37 | 30 | native ×5 | Meer | 1 |
| 34 | *Parupeneus margaritatus* (21 Beobachter) | 34 | 28 | native ×5 | Meer | 1 |
| 35 | *Caretta caretta* (25 Beobachter) | 33 | 788 | native ×3 | Meer | 1 |
| 36 | *Epinephelus stoliczkae* (22 Beobachter) | 33 | 2 | native ×1 | Meer | 1 |
| 37 | *Caesio varilineata* (20 Beobachter) | 32 | 8 | native ×5 | Meer | 1 |
| 38 | *Carcharhinus melanopterus* (18 Beobachter) | 32 | 1 | native ×5 | Brack/Meer | 1 |
| 39 | *Labroides dimidiatus* (22 Beobachter) | 32 | 9 | native ×5 | Meer | 1 |
| 40 | *Octopus cyanea* (17 Beobachter) | 31 | – | native ×5 | Meer | 1 |
| | **Grenze** | | | | | |
| 41 | *Chlorurus sordidus* (12 Beobachter) | 30 | – | native ×5 | Brack/Meer | 2 |
| 42 | *Cryptocentrus lutheri* (16 Beobachter) | 30 | 4 | native ×5 | Meer | 2 |
| 43 | *Lutjanus fulviflamma* (24 Beobachter) | 29 | 10 | native ×5 | Brack/Meer | 2 |
| 44 | *Chaetodon collare* (16 Beobachter) | 28 | 38 | native ×1 | Meer | 2 |
| 45 | *Diodon liturosus* (17 Beobachter) | 28 | – | native ×1 | Meer | 2 |
| 46 | *Ecsenius pulcher* (13 Beobachter) | 28 | 39 | native ×5 | Meer | 2 |
| 47 | *Arothron stellatus* (20 Beobachter) | 27 | 10 | native ×5 | Brack/Meer | 2 |
| 48 | *Pastinachus sephen* (18 Beobachter) | 26 | 2 | native ×5 | Süß/Brack/Meer | 2 |
| 49 | *Abudefduf sordidus* (15 Beobachter) | 24 | 2 | native ×1 | Brack/Meer | 2 |
| 50 | *Platax teira* (15 Beobachter) | 24 | – | native ×5 | Meer | 2 |

### Level 2/3

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 56 | *Chaetodon pictus* (13 Beobachter) | 22 | 2 | native ×1 | Meer | 2 |
| 57 | *Gerres longirostris* (18 Beobachter) | 22 | 1 | native ×5 | Süß/Brack/Meer | 2 |
| 58 | *Halichoeres marginatus* (6 Beobachter) | 22 | 4 | native ×5 | Meer | 2 |
| 59 | *Torpedo sinuspersici* (12 Beobachter) | 22 | 3 | native ×5 | Brack/Meer | 2 |
| 60 | *Sufflamen fraenatum* (19 Beobachter) | 21 | – | native ×1 | Meer | 2 |
| 61 | *Ostorhinchus aureus* (15 Beobachter) | 20 | 17 | native ×1 | Meer | 2 |
| 62 | *Pomacentrus leptus* (8 Beobachter) | 20 | 5 | native ×5 | Meer | 2 |
| 63 | *Scomberoides commersonnianus* (18 Beobachter) | 20 | – | native ×5 | Brack/Meer | 2 |
| 64 | *Stegostoma tigrinum* (15 Beobachter) | 20 | – | native ×5 | Brack/Meer | 2 |
| 65 | *Tylosurus choram* (14 Beobachter) | 20 | – | native ×1 | Meer | 2 |
| | **Grenze** | | | | | |
| 66 | *Amblyeleotris periophthalmus* | 19 | – | native ×5 | Meer | – |
| 67 | *Gymnomuraena zebra* | 19 | 2 | native ×5 | Meer | – |
| 68 | *Parupeneus macronemus* | 19 | 13 | native ×5 | Meer | – |
| 69 | *Sphyraena barracuda* | 19 | 2 | native ×5 | Brack/Meer | – |
| 70 | *Tetrosomus gibbosus* | 19 | 4 | native ×5 | Meer | – |
| 71 | *Istigobius ornatus* | 18 | 9 | native ×2 | Brack/Meer | – |
| 72 | *Lutjanus ehrenbergii* | 18 | 7 | native ×5 | Süß/Brack/Meer | – |
| 73 | *Platycephalus indicus* | 18 | 10 | native ×5 | Brack/Meer | – |
| 74 | *Rhinoptera jayakari* | 18 | 1 | native ×1 | Meer | – |
| 75 | *Cirrhitichthys calliurus* | 16 | 12 | native ×1 | Meer | – |

### Level 3/nicht im Deck

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 56 | *Chaetodon pictus* (13 Beobachter) | 22 | 2 | native ×1 | Meer | 2 |
| 57 | *Gerres longirostris* (18 Beobachter) | 22 | 1 | native ×5 | Süß/Brack/Meer | 2 |
| 58 | *Halichoeres marginatus* (6 Beobachter) | 22 | 4 | native ×5 | Meer | 2 |
| 59 | *Torpedo sinuspersici* (12 Beobachter) | 22 | 3 | native ×5 | Brack/Meer | 2 |
| 60 | *Sufflamen fraenatum* (19 Beobachter) | 21 | – | native ×1 | Meer | 2 |
| 61 | *Ostorhinchus aureus* (15 Beobachter) | 20 | 17 | native ×1 | Meer | 2 |
| 62 | *Pomacentrus leptus* (8 Beobachter) | 20 | 5 | native ×5 | Meer | 2 |
| 63 | *Scomberoides commersonnianus* (18 Beobachter) | 20 | – | native ×5 | Brack/Meer | 2 |
| 64 | *Stegostoma tigrinum* (15 Beobachter) | 20 | – | native ×5 | Brack/Meer | 2 |
| 65 | *Tylosurus choram* (14 Beobachter) | 20 | – | native ×1 | Meer | 2 |
| | **Grenze** | | | | | |
| 66 | *Amblyeleotris periophthalmus* | 19 | – | native ×5 | Meer | – |
| 67 | *Gymnomuraena zebra* | 19 | 2 | native ×5 | Meer | – |
| 68 | *Parupeneus macronemus* | 19 | 13 | native ×5 | Meer | – |
| 69 | *Sphyraena barracuda* | 19 | 2 | native ×5 | Brack/Meer | – |
| 70 | *Tetrosomus gibbosus* | 19 | 4 | native ×5 | Meer | – |
| 71 | *Istigobius ornatus* | 18 | 9 | native ×2 | Brack/Meer | – |
| 72 | *Lutjanus ehrenbergii* | 18 | 7 | native ×5 | Süß/Brack/Meer | – |
| 73 | *Platycephalus indicus* | 18 | 10 | native ×5 | Brack/Meer | – |
| 74 | *Rhinoptera jayakari* | 18 | 1 | native ×1 | Meer | – |
| 75 | *Cirrhitichthys calliurus* | 16 | 12 | native ×1 | Meer | – |

## Abgleich mit Führern

Das Rezept nennt keinen Führer.
## Änderungen gegenüber dem bestehenden Deck

- neu: 0
- entfallen: 1: *Cyclichthys orbicularis*

## Subdeck `invertebrates` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 524 Taxa (Seiten: 2)
- OBIS: 2858 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 311
  - zu wenige Nachweise: 289
  - von Hand ausgeschlossen: 18
  - kein Meeresfisch: 4

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Metopograpsus messor* | 103 | Uferkrabbe der Mangroven und Felsküste, lebt in der Gezeitenzone über dem Wasser. |
| *Cardites bicolor* | 99 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 7 von 7 Beobachtungen mit Angabe „tot“). |
| *Coenobita scaevola* | 80 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Oliva bulbosa* | 74 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 16 von 17 Beobachtungen mit Angabe „tot“). |
| *Portunus pelagicus* | 72 | Schwimmkrabbe der Lagunen und Flussmündungen, vor allem als Fang auf Märkten beobachtet. |
| *Grapsus albolineatus* | 70 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Eurycarcinus orientalis* | 53 | Krabbe der Mangroven und Gezeitenzone, lebt bei Ebbe über dem Wasser. |
| *Ocypode rotundata* | 53 | Geisterkrabbe, lebt am trockenen Sandstrand. |
| *Acanthopleura vaillantii* | 52 | Käferschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Conomurex persicus* | 37 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 7 von 8 mit Angabe lebend/tot tot). |
| *Amphibalanus amphitrite* | 33 | Seepocke der Gezeitenzone, sitzt an Hafenmauern und Mangrovenwurzeln. |
| *Ocypode saratan* | 29 | Geisterkrabbe, lebt am trockenen Sandstrand. |
| *Scylla serrata* | 29 | Mangrovenkrabbe, lebt in Mangroven und Schlick, vor allem als Fang auf Märkten beobachtet. |
| *Portunus segnis* | 24 | Schwimmkrabbe der Lagunen und Flussmündungen, vor allem als Fang auf Märkten beobachtet. |
| *Porcellio evansi* | 20 | Landassel, kein Meerestier. |
| *Cellana karachiensis* | 15 | Napfschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Gelasimus hesperiae* | 14 | Winkerkrabbe des Schlickwatts, lebt bei Ebbe an Land. |
| *Terebralia palustris* | 13 | Mangrovenschnecke, lebt auf dem Schlick der Mangroven. |

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Acanthaster planci* | Die Dornenkrone frisst Korallen; ihre Massenvermehrungen zerstören ganze Riffe, und ihre Stacheln sind giftig. | 54 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |
| *Toxopneustes pileolus* | Der Blumenseeigel trägt zwischen den Stacheln giftige Greifzangen, die zu den gefährlichsten des Meeres zählen. | 29 | Reihenfolge-Quelle, Verbreitung | invertebrates |
| *Stenopus hispidus* | Die Gebänderte Scherengarnele putzt Fische vor ihrer Höhle und ist eine der auffälligsten Garnelen des Riffs. | 40 | Reihenfolge-Quelle, OBIS, Verbreitung | invertebrates |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 39/40 (98 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 31/40 (78 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 7/40 (18 %)
- Familien ohne Volksnamen `de`: 33/33 (100 %): *Acanthasteridae*, *Actiniidae*, *Arcidae*, *Asterinidae*, *Astriclypeidae*, *Astropectinidae*, *Cassiopeidae*, *Catostylidae*, *Cepheidae*, *Chromodorididae*, *Clypeasteridae*, *Conidae*, *Cypraeidae*, *Diadematidae*, *Diogenidae*, *Discodorididae*, *Echinometridae*, *Facelinidae*, *Gymnodorididae*, *Holothuriidae*, *Muricidae*, *Ophiocomidae*, *Oreasteridae*, *Palinuridae*, *Porcellanidae*, *Psammobiidae*, *Stenopodidae*, *Synaptidae*, *Thoridae*, *Toxopneustidae*, *Trochidae*, *Turbinidae*, *Zoanthidae*
- Familien ohne Volksnamen `en`: 20/33 (61 %): *Actiniidae*, *Arcidae*, *Astriclypeidae*, *Astropectinidae*, *Cassiopeidae*, *Catostylidae*, *Cepheidae*, *Chromodorididae*, *Clypeasteridae*, *Diadematidae*, *Discodorididae*, *Echinometridae*, *Facelinidae*, *Gymnodorididae*, *Ophiocomidae*, *Oreasteridae*, *Synaptidae*, *Thoridae*, *Toxopneustidae*, *Zoanthidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Cotylorhiza erythraea*: Reihenfolge-Quelle

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `en` „Echinoid“: *Clypeaster humilis*, *Sculpsitechinus auritus*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Hypselodoris pulchella* | 65 | 28 | native ×2 | Meer | Gastropoda |
| 2 | *Catostylus perezi* | 48 | – | native ×5 | Meer | Scyphozoa |
| 3 | *Goniobranchus annulatus* | 40 | 22 | native ×1 | Meer | Gastropoda |
| 4 | *Diadema setosum* | 38 | 15 | native ×4 | Meer | Echinoidea |
| 5 | *Astropecten polyacanthus* | 36 | 1 | native ×2 | Meer | Asteroidea |
| 6 | *Cassiopea andromeda* | 35 | 1 | native ×2 | Meer | Scyphozoa |
| 7 | *Culcita coriacea* | 35 | – | native ×1 | Meer | Asteroidea |
| 8 | *Cotylorhiza erythraea* | 22 | – | – | Meer | Scyphozoa |
| 9 | *Entacmaea quadricolor* | 21 | 7 | native ×1 | Meer | Hexacorallia |
| 10 | *Panulirus versicolor* | 21 | 5 | native ×5 | Meer | Malacostraca |
| 11 | *Aquilonastra iranica* | 20 | 5 | native ×1 | Meer | Asteroidea |
| 12 | *Caloria indica* | 20 | 9 | – | Meer | Gastropoda |
| 13 | *Dardanus tinctor* | 20 | 12 | native ×4 | Meer | Malacostraca |
| 14 | *Conus textile* | 18 | 11 | – | Meer | Gastropoda |
| 15 | *Echinometra mathaei* | 18 | 7 | native ×4 | Meer | Echinoidea |
| 16 | *Jorunna funebris* | 18 | 10 | native ×2 | Meer | Gastropoda |
| 17 | *Mauritia grayana* | 18 | 32 | native ×1 | Meer | Gastropoda |
| 18 | *Clypeaster humilis* | 17 | 4 | native ×3 | Meer | Echinoidea |
| 19 | *Goniobranchus obsoletus* | 17 | 3 | – | Meer | Gastropoda |
| 20 | *Thor amboinensis* | 17 | 5 | native ×2 | Meer | Malacostraca |
| 21 | *Asaphis violascens* | 16 | 3 | native ×5 | Brack/Meer | Bivalvia |
| 22 | *Hexaplex kuesterianus* | 16 | 25 | native ×4 | Meer | Gastropoda |
| 23 | *Hypselodoris dollfusi* | 16 | 14 | native ×2 | Meer | Gastropoda |
| 24 | *Hypselodoris nigrostriata* | 16 | 14 | native ×1 | Meer | Gastropoda |
| 25 | *Clanculus pharaonius* | 15 | 16 | native ×5 | Meer | Gastropoda |
| 26 | *Holothuria atra* | 15 | 6 | native ×4 | Meer | Holothuroidea |
| 27 | *Holothuria leucospilota* | 15 | 8 | native ×2 | Meer | Holothuroidea |
| 28 | *Lunella coronata* | 15 | 18 | native ×5 | Meer | Gastropoda |
| 29 | *Toxopneustes pileolus* (Highlight; 9 Beobachter) | 15 | – | native ×1 | Meer | Echinoidea |
| 30 | *Sculpsitechinus auritus* | 14 | 4 | native ×3 | Meer | Echinoidea |
| 31 | *Clibanarius signatus* | 13 | 17 | native ×2 | Meer | Malacostraca |
| 32 | *Euapta godeffroyi* | 13 | 8 | native ×1 | Meer | Holothuroidea |
| 33 | *Gymnodoris impudica* | 13 | 5 | – | Meer | Gastropoda |
| 34 | *Zoanthus sansibaricus* | 13 | 6 | – | Meer | Hexacorallia |
| 35 | *Barbatia setigera* | 12 | 11 | native ×4 | Meer | Bivalvia |
| 36 | *Hypselodoris infucata* | 12 | 16 | native ×3 | Meer | Gastropoda |
| 37 | *Ophiocoma scolopendrina* | 12 | 7 | native ×1 | Meer | Ophiuroidea |
| 38 | *Petrolisthes rufescens* | 12 | 15 | native ×5 | Meer | Malacostraca |
| 40 | *Stenopus hispidus* (Highlight; 10 Beobachter) | 12 | 1 | native ×1 | Meer | Malacostraca |
| 54 | *Acanthaster planci* (Highlight; 7 Beobachter) | 8 | 32 | native ×2 | Meer | Asteroidea |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 28 | *Lunella coronata* | 15 | 18 | native ×5 | Meer | Gastropoda | ja |
| 30 | *Sculpsitechinus auritus* | 14 | 4 | native ×3 | Meer | Echinoidea | ja |
| 31 | *Clibanarius signatus* | 13 | 17 | native ×2 | Meer | Malacostraca | ja |
| 32 | *Euapta godeffroyi* | 13 | 8 | native ×1 | Meer | Holothuroidea | ja |
| 33 | *Gymnodoris impudica* | 13 | 5 | – | Meer | Gastropoda | ja |
| 34 | *Zoanthus sansibaricus* | 13 | 6 | – | Meer | Hexacorallia | ja |
| 35 | *Barbatia setigera* | 12 | 11 | native ×4 | Meer | Bivalvia | ja |
| 36 | *Hypselodoris infucata* | 12 | 16 | native ×3 | Meer | Gastropoda | ja |
| 37 | *Ophiocoma scolopendrina* | 12 | 7 | native ×1 | Meer | Ophiuroidea | ja |
| 38 | *Petrolisthes rufescens* | 12 | 15 | native ×5 | Meer | Malacostraca | ja |
| | **Grenze** | | | | | | |
| 39 | *Pinctada radiata* | 12 | 17 | native ×4 | Meer | ? | nein |
| 41 | *Linckia multifora* | 11 | 11 | native ×3 | Meer | ? | nein |
| 42 | *Ceratosoma gracillimum* | 10 | – | – | Meer | ? | nein |
| 43 | *Clibanarius longitarsus* | 10 | 3 | native ×2 | Brack/Meer | ? | nein |
| 44 | *Conus betulinus* | 10 | 1 | – | Meer | ? | nein |
| 45 | *Eriphia smithii* | 10 | 40 | native ×2 | Meer | ? | nein |
| 46 | *Chelonibia testudinaria* | 9 | – | – | Meer | ? | nein |
| 47 | *Conus coronatus* (Quelle: *Conus aristophanes*) | 9 | 4 | – | Meer | ? | nein |
| 48 | *Goniobranchus tinctorius* | 9 | 6 | – | Meer | ? | nein |
| 49 | *Macrophthalmus depressus* | 9 | – | native ×5 | Brack/Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>107 Namen</summary>

*Euryptyxis latireflexa* (71), *Polygyra cereolus* (71), *Naria turdus* (28), *Laevicaulis alte* (24), *Phyllidia rueppelii* (23), *Zootecus insularis* (22), *Austruca albimana* (21), *Caloria militaris* (15), *Thranita crenata* (13), *Laevicaulis haroldi* (11), *Rumina decollata* (11), *Vasticardium lacunosum* (10), *Cranuca inversa* (8), *Pupoides coenopictus* (8), *Babylonia valentiana* (7), *Pirenella cingulata* (7), *Plocamopherus margaretae* (7), *Coryphellina rubrolineata* (6), *Dendrodoris krusensternii* (6), *Hexabranchus lacer* (5), *Kabeiro rubroreticulata* (5), *Maoricardium pseudolima* (5), *Naria nebrites* (5), *Spirobranchus sinuspersicus* (5), *Tambja zulu* (5), *Bullia semiplicata* (4), *Dermatobranchus caeruleomaculatus* (4), *Laevicaulis stuhlmanni* (4), *Naria ocellata* (4), *Siphonaria asghar* (4), *Zoanthus vietnamensis* (4), *Echinolittorina omanensis* (3), *Haliclona qatari* (3), *Periscyphis omanensis* (3), *Pione mussae* (3), *Pirenella arabica* (3), *Pseudobiceros gloriosus* (3), *Rhyssoplax peregrina* (3), *Actinimenes ornatus* (2), *Arakawania granulata* (2), *Armadillidium vulgare* (2), *Austruca sindensis* (2), *Clathrina luteoculcitella* (2), *Cubaris murina* (2), *Cymatium ranzanii* (2), *Gelasimus tetragonon* (2), *Gelastocaris paronai* (2), *Hypselodoris ghardaqana* (2), *Hypselodoris rudmani* (2), *Lissachatina fulica* (2), *Maculastrombus mutabilis* (2), *Plesiastrea peroni* (2), *Psammotreta angulata* (2), *Pseudoceros scintillatus* (2), *Siliqua polita* (2), *Tanychlamys indica* (2), *Thranita prymna* (2), *Tivela stefaninii* (2), *Tylos maindroni* (2), *Aequorea* (1), *Allopeas gracile* (1), *Ancilla scaphella* (1), *Argulus* (1), *Aurelia dubia* (1), *Babylonia umbilifusca* (1), *Calappa dumortieri* (1), *Calcinus tropidomanus* (1), *Callyspongia siphonella* (1), *Cantharus tranquebaricus* (1), *Conus adenensis* (1), *Conus koukae* (1), *Conus quasimagnificus* (1), *Cornu aspersum* (1), *Costacallista erycina* (1), *Dermatobranchus tuberculatus* (1), *Diodora townsendi* (1), *Diogenes nitidimanus* (1), *Donax erythraeensis* (1), *Donax townsendi* (1), *Dulcerana granularis* (1), *Edwardsianthus pudicus* (1), *Exolaternula erythraea* (1), *Hexabranchus giganteus* (1), *Hypselodoris yarae* (1), *Iranopsis omanensis* (1), *Lissachatina immaculata* (1), *Mexichromis katalexis* (1), *Nerita lianae* (1), *Percnon sinense* (1), *Phenacovolva barbieri* (1), *Prionocidaris pistillaris* (1), *Pseudonapaeus jousseaumei* (1), *Radianthus crispa* (1), *Rochebrunia bentiana* (1), *Sagittalia brinkae* (1), *Samla bicolor* (1), *Scutellastra exusta* (1), *Sigatica pomatiella* (1), *Tenellia goniophaga* (1), *Tetraclita ehsani* (1), *Tivela mulawana* (1), *Tomoberthella martensi* (1), *Triops granarius* (1), *Trisidos torta* (1), *Trochita dhofarensis* (1), *Tutufa bardeyi* (1), *Xeroniscus siegfriedhuberi* (1)

</details>

## Nicht aufgelöste Namen der Reihenfolge-Quelle

Die Referenz-DB der App kennt diese Namen nicht; die App fände sie auch nicht.

| Name | iNat |
|---|---|
| *Pterygoplichthys* | 3 |
| *Valenciennea schlieweni* | 2 |
| *Priolepis zebra* | 1 |
