# Bericht: Thailand & Andamanensee (`recipes/thailand_andaman_sea.json`)

Erzeugt von `scripts/build_deck.py`. Daten bestimmen die Reihenfolge, Verbreitungsdaten und Führer bestätigen das Vorkommen, die Highlights sind von Hand gewählt.

- Referenz-DB: v3 (FishBase v26.06, SeaLifeBase v26.06)
- Salz/Süß: FishBase/SeaLifeBase v25.04 (species.parquet)
- iNaturalist: 1013 Taxa (Seiten: 3)
- OBIS: 1933 Arten mit Nachweisen außer iNaturalist
- Bild: https://upload.wikimedia.org/wikipedia/commons/thumb/0/09/Thailand_-_Sea_Turtle_diving_-_Similan_Islands_%2816964389292%29.jpg/330px-Thailand_-_Sea_Turtle_diving_-_Similan_Islands_%2816964389292%29.jpg — Reinhard Link, CC BY-SA 2.0, https://commons.wikimedia.org/wiki/File:Thailand_-_Sea_Turtle_diving_-_Similan_Islands_(16964389292).jpg

## Gebiete

- iNaturalist: Ranong, TH (13253), Phangnga, TH (13249), Phuket, TH (12075), Krabi, TH (13325), Trang, TH (13261), Satun, TH (12096), Tanintharyi, MM (13122), Andaman and Nicobar, IN (13065)
- OBIS: Andamanensee ohne Golf von Thailand
- FishBase/SeaLifeBase-Verbreitung: 764, 104, 356:IN-AN

## Übersicht

- Arten der Reihenfolge-Quelle, aufgelöst: 997; nicht aufgelöst: 10
- ausgeschlossen: 537
  - zu wenige Nachweise: 421
  - kein Meeresfisch: 110
  - von Hand ausgeschlossen: 4
  - zu klein: 1
  - nur tiefer als die Tauchgrenze: 1
- Kandidaten nach den Filtern: 460
- Deck: 156 Arten (Level 1: 46, Level 2: 60, Level 3: 50); Umfang laut Rezept 40/60/50 plus Highlights
- Highlights: 6 im Deck, 0 verworfen

## Zu entscheiden

Warnungen, keine Ausschlüsse: Jede Zeile wird im Rezept entschieden (`exclude` mit Grund, Level) oder bewusst belassen. Schwellen: `warnings` im Rezept.

| Art | Subdeck | Warnung | Zahlen |
|---|---|---|---|
| *Mobula birostris* | level-1 | wenige Beobachter | 23 von 43 Beobachtungen von 2 Personen (53 %); 18 Beobachter insgesamt |

## Hinweise: Namen

Diese Arten führt das Deck nicht unter dem bevorzugten Namen der Referenz-DB, sondern unter dem der Quelle, bei iNaturalist unter dem, unter dem sie in der Region zählt. Nichts zu entscheiden: Die App löst jeden davon über die Synonyme der Referenz-DB zur selben Art auf.

| Name im Deck | Subdeck | Referenz-DB |
|---|---|---|
| *Halichoeres annularis* | level-2 | *Halichoeres marginatus* |
| *Concholabrus fasciatus* | level-2 | *Cheilinus fasciatus* |
| *Halichoeres chrysotaenia* | level-3 | *Halichoeres vrolikii* |
| *Pteraeolidia semperi* | invertebrates | *Pteraeolidia ianthina* |

## Verworfene Highlights

Keine.

## iNaturalist-Namen zugeordnet

Laut `recipes/inat_names.json`: iNaturalist nennt die Art anders als die Referenz-DB; die Zählung kommt zu der der Referenz-DB-Art.

| iNaturalist | Referenz-DB | iNat | Art | Beleg |
|---|---|---|---|---|
| *Eviotops sebreei* | *Eviota sebreei* | 19 | Umbenennung | https://www.inaturalist.org/taxon_changes/178922 |
| *Pinnoctopus aspilosomatis* | *Callistoctopus aspilosomatis* | 4 | Umbenennung | https://www.inaturalist.org/taxon_changes/172611 |

## Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Boleophthalmus boddarti* | 121 | Schlammspringer, lebt auf dem Schlickwatt der Mangroven außerhalb des Wassers. |
| *Istiblennius dussumieri* | 94 | Felsenspringer der Mangroven und Gezeitenzone, lebt in 0–3 m über und an der Wasserlinie. |
| *Zenarchopterus buffonis* | 63 | Halbschnabelhecht der Mangrovenkanäle und Flussmündungen, keine Begegnung am Riff. |
| *Terapon jarbua* | 57 | Küstenfisch über Sand, in Flussmündungen und Lagunen, keine Begegnung am Riff. |

## Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Rhincodon typus* | Der Walhai besucht von Februar bis April Richelieu Rock und Koh Tachai. | 264 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Mobula birostris* | Riesenmantas ziehen an Koh Bon und Hin Daeng vorbei, den Manta-Plätzen der Region. | 131 | Reihenfolge-Quelle, OBIS | Level 1 |
| *Stegostoma tigrinum* | Der Zebrahai liegt tagsüber auf dem Sand vor Koh Lanta und den Phi-Phi-Inseln. | 123 | Reihenfolge-Quelle, OBIS, Verbreitung | Level 1 |
| *Hippocampus comes* | Das Tigerschwanz-Seepferdchen ist eine der Makro-Attraktionen von Richelieu Rock. | 56 | Reihenfolge-Quelle, Verbreitung | Level 1 |
| *Solenostomus paradoxus* | Der Harlekin-Geisterpfeifenfisch versteckt sich in Haarsternen und Gorgonien der Similan-Inseln. | 115 | Reihenfolge-Quelle, OBIS | Level 1 |
| *Dugong dugon* | Vor Trang und Ko Libong weidet die größte Dugong-Gruppe Thailands in den Seegraswiesen. | – | Verbreitung | Level 1 |

## Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 154/156 (99 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 74/156 (47 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 1/156 (1 %)
- Familien ohne Volksnamen `de`: 6/42 (14 %): *Cheloniidae*, *Dugongidae*, *Epinephelidae*, *Mobulidae*, *Octopodidae*, *Sepiidae*
- Familien ohne Volksnamen `en`: 0/42 (0 %)

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Dugong dugon*: Verbreitung
- *Dascyllus abudafur*: Reihenfolge-Quelle

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „Schnapper“: *Lutjanus decussatus*, *Lutjanus lutjanus*, *Lutjanus quinquelineatus*, *Lutjanus fulviflamma*

## Deck

Spalten: Rang unter den Kandidaten, Zählung der Reihenfolge-Quelle (iNat), OBIS-Nachweise ohne den iNaturalist-Datensatz, Einträge der FishBase/SeaLifeBase-Verbreitung in den Rezept-Regionen (~~durchgestrichen~~: Eintrag sagt „nicht vorhanden“), Wasser laut FishBase/SeaLifeBase.

### Level 1 (46)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 1 | *Zanclus cornutus* (259 Beobachter) | 482 | 24 | native ×2 | Meer |
| 2 | *Amphiprion ocellaris* (243 Beobachter) | 416 | 26 | native ×3 | Meer |
| 3 | *Abudefduf vaigiensis* (268 Beobachter) | 412 | 23 | native ×1 | Meer |
| 4 | *Thalassoma lunare* (147 Beobachter) | 368 | 84 | native ×2 | Meer |
| 5 | *Halichoeres hortulanus* (134 Beobachter) | 301 | 51 | native ×1 | Meer |
| 6 | *Arothron nigropunctatus* (160 Beobachter) | 295 | 24 | native ×1 | Meer |
| 7 | *Gymnothorax javanicus* (145 Beobachter) | 288 | 27 | native ×1 | Meer |
| 8 | *Chaetodon collare* (144 Beobachter) | 287 | 24 | native ×1 | Meer |
| 9 | *Siganus javus* (149 Beobachter) | 262 | 24 | native ×2 | Brack/Meer |
| 10 | *Chaetodon trifasciatus* (123 Beobachter) | 243 | 10 | native ×1 | Meer |
| 11 | *Scarus niger* (95 Beobachter) | 241 | 38 | native ×1 | Meer |
| 12 | *Pterois miles* (135 Beobachter) | 223 | 5 | native ×1 | Meer |
| 13 | *Balistoides viridescens* (142 Beobachter) | 222 | 8 | native ×2 | Meer |
| 14 | *Acanthurus lineatus* (127 Beobachter) | 214 | 16 | native ×1 | Meer |
| 15 | *Diodon hystrix* (136 Beobachter) | 205 | 4 | native ×1, questionable ×1 | Meer |
| 16 | *Scarus quoyi* (103 Beobachter) | 203 | 7 | – | Meer |
| 17 | *Acanthurus leucosternon* (123 Beobachter) | 201 | 24 | native ×2 | Meer |
| 18 | *Lutjanus decussatus* (116 Beobachter) | 198 | 24 | native ×2 | Meer |
| 19 | *Scarus rubroviolaceus* (103 Beobachter) | 193 | 8 | native ×1 | Meer |
| 20 | *Amphiprion akallopisos* (117 Beobachter) | 186 | 25 | native ×2 | Meer |
| 21 | *Siganus guttatus* (107 Beobachter) | 184 | 15 | native ×1 | Brack/Meer |
| 22 | *Dischistodus perspicillatus* (90 Beobachter) | 181 | 15 | native ×2 | Brack/Meer |
| 23 | *Amphiprion clarkii* (106 Beobachter) | 171 | 12 | native ×1 | Meer |
| 24 | *Cephalopholis miniata* (87 Beobachter) | 168 | 38 | native ×1, questionable ×1 | Meer |
| 25 | *Dascyllus trimaculatus* (96 Beobachter) | 167 | 35 | native ×2 | Meer |
| 26 | *Chaetodon triangulum* (89 Beobachter) | 163 | 49 | native ×1 | Meer |
| 27 | *Scarus prasiognathos* (86 Beobachter) | 158 | 10 | native ×1 | Meer |
| 28 | *Chlorurus sordidus* (64 Beobachter) | 151 | 17 | – | Brack/Meer |
| 29 | *Hemigymnus melapterus* (81 Beobachter) | 149 | 15 | native ×1 | Meer |
| 30 | *Labroides dimidiatus* (81 Beobachter) | 143 | 65 | native ×1 | Meer |
| 31 | *Cephalopholis formosa* (80 Beobachter) | 140 | 30 | native ×1 | Meer |
| 32 | *Pomacentrus moluccensis* (77 Beobachter) | 138 | 44 | native ×2 | Meer |
| 33 | *Chaetodon octofasciatus* (77 Beobachter) | 136 | 16 | native ×1 | Meer |
| 34 | *Chaetodon decussatus* (75 Beobachter) | 135 | 4 | native ×2 | Meer |
| 35 | *Carcharhinus melanopterus* (111 Beobachter) | 125 | 11 | native ×2 | Brack/Meer |
| 36 | *Chaetodon andamanensis* (74 Beobachter) | 122 | 5 | native ×3 | Meer |
| 37 | *Heniochus singularius* (78 Beobachter) | 116 | 11 | native ×1 | Meer |
| 38 | *Scolopsis bilineata* (73 Beobachter) | 116 | 61 | native ×2 | Meer |
| 39 | *Diodon liturosus* (86 Beobachter) | 114 | 7 | – | Meer |
| 40 | *Lutjanus biguttatus* (68 Beobachter) | 113 | 14 | native ×2 | Meer |
| 264 | *Rhincodon typus* (Highlight; 14 Beobachter) | 16 | 45 | native ×2 | Meer |
| 131 | *Mobula birostris* (Highlight; 18 Beobachter) | 43 | 3 | – | Meer |
| 123 | *Stegostoma tigrinum* (Highlight; 34 Beobachter) | 47 | 1 | native ×2 | Brack/Meer |
| 56 | *Hippocampus comes* (Highlight; 51 Beobachter) | 92 | – | native ×1 | Meer |
| 115 | *Solenostomus paradoxus* (Highlight; 32 Beobachter) | 51 | 4 | – | Meer |
| – | *Dugong dugon* (Highlight) | – | – | native ×2 | Meer |

### Level 2 (60)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 41 | *Cephalopholis argus* (71 Beobachter) | 111 | 29 | native ×2 | Meer |
| 42 | *Ostracion cubicum* (75 Beobachter) | 111 | 23 | native ×2 | Meer |
| 43 | *Balistapus undulatus* (76 Beobachter) | 108 | 19 | native ×2 | Meer |
| 44 | *Halichoeres scapularis* (53 Beobachter) | 108 | 22 | native ×1 | Meer |
| 45 | *Chaetodon vagabundus* (65 Beobachter) | 107 | 7 | native ×2 | Meer |
| 46 | *Eretmochelys imbricata* (83 Beobachter) | 104 | 8 | native ×2 | Brack/Meer |
| 47 | *Fistularia commersonii* (69 Beobachter) | 104 | 8 | – | Meer |
| 48 | *Chelonia mydas* (83 Beobachter) | 103 | 9 | native ×2 | Meer |
| 49 | *Pomacanthus imperator* (66 Beobachter) | 100 | 9 | native ×1 | Meer |
| 50 | *Dascyllus carneus* (59 Beobachter) | 99 | 22 | – | Meer |
| 51 | *Neotrygon malaccensis* (66 Beobachter) | 96 | – | native ×1 | Meer |
| 52 | *Scolopsis margaritifera* (42 Beobachter) | 95 | 7 | native ×1 | Meer |
| 53 | *Caranx melampygus* (56 Beobachter) | 94 | 9 | native ×2 | Brack/Meer |
| 54 | *Ecsenius bicolor* (46 Beobachter) | 93 | 76 | native ×2 | Meer |
| 55 | *Halichoeres annularis* (35 Beobachter) | 92 | 39 | native ×1 | Meer |
| 57 | *Istigobius ornatus* (63 Beobachter) | 92 | 18 | native ×2 | Brack/Meer |
| 58 | *Acanthosepion pharaonis* (71 Beobachter) | 91 | – | native ×2 | Meer |
| 59 | *Tylosurus crocodilus* (67 Beobachter) | 90 | 9 | native ×2 | Meer |
| 60 | *Abudefduf bengalensis* (49 Beobachter) | 89 | 6 | native ×1 | Meer |
| 61 | *Concholabrus fasciatus* (56 Beobachter) | 89 | 17 | native ×2 | Meer |
| 62 | *Gymnothorax thyrsoideus* (69 Beobachter) | 86 | 24 | native ×1 | Meer |
| 63 | *Plectorhinchus vittatus* (59 Beobachter) | 86 | 7 | native ×1 | Meer |
| 64 | *Chrysiptera unimaculata* (39 Beobachter) | 84 | 13 | native ×1 | Meer |
| 65 | *Ostracion meleagris* (62 Beobachter) | 84 | 9 | native ×1 | Meer |
| 66 | *Epibulus insidiator* (42 Beobachter) | 83 | 45 | native ×1 | Meer |
| 67 | *Epinephelus quoyanus* (51 Beobachter) | 83 | 8 | native ×1 | Meer |
| 68 | *Arothron stellatus* (67 Beobachter) | 82 | 8 | native ×1 | Brack/Meer |
| 69 | *Dendrochirus zebra* (54 Beobachter) | 81 | 29 | native ×1 | Meer |
| 70 | *Upeneus tragula* (56 Beobachter) | 81 | 16 | native ×2 | Brack/Meer |
| 71 | *Platax teira* (61 Beobachter) | 80 | 11 | native ×1 | Meer |
| 72 | *Heniochus acuminatus* (56 Beobachter) | 79 | 21 | native ×2 | Brack/Meer |
| 73 | *Naso elegans* (47 Beobachter) | 79 | – | native ×2 | Meer |
| 74 | *Chelmon rostratus* (53 Beobachter) | 77 | 2 | native ×1 | Brack/Meer |
| 75 | *Cheilinus chlorourus* (36 Beobachter) | 74 | 23 | native ×2 | Meer |
| 76 | *Scolopsis lineata* (44 Beobachter) | 74 | 5 | native ×1 | Meer |
| 77 | *Abudefduf sordidus* (47 Beobachter) | 72 | 14 | native ×1 | Brack/Meer |
| 78 | *Acanthurus xanthopterus* (50 Beobachter) | 72 | 12 | native ×1 | Meer |
| 79 | *Chaetodon lineolatus* (48 Beobachter) | 72 | 7 | native ×1 | Meer |
| 80 | *Gymnothorax favagineus* (52 Beobachter) | 72 | 15 | native ×2 | Brack/Meer |
| 81 | *Scolopsis ciliata* (41 Beobachter) | 72 | 23 | native ×2 | Brack/Meer |
| 82 | *Amblyglyphidodon aureus* (45 Beobachter) | 71 | 13 | native ×1 | Meer |
| 83 | *Scarus ghobban* (48 Beobachter) | 71 | 13 | native ×1 | Brack/Meer |
| 84 | *Amphiprion ephippium* (45 Beobachter) | 70 | 20 | native ×3 | Meer |
| 85 | *Chaetodon rafflesii* (41 Beobachter) | 70 | 4 | native ×1 | Brack/Meer |
| 86 | *Melichthys indicus* (53 Beobachter) | 70 | 6 | native ×2 | Meer |
| 87 | *Parapercis hexophtalma* (44 Beobachter) | 70 | 40 | native ×1 | Meer |
| 88 | *Kyphosus cinerascens* (42 Beobachter) | 68 | 6 | native ×1 | Meer |
| 89 | *Chlorurus troschelii* (36 Beobachter) | 67 | 5 | native ×2 | Meer |
| 90 | *Chaetodon auriga* (49 Beobachter) | 66 | 13 | native ×1 | Meer |
| 91 | *Chaetodon lunula* (50 Beobachter) | 66 | 5 | native ×1 | Meer |
| 92 | *Halichoeres chloropterus* (30 Beobachter) | 66 | 3 | native ×2 | Meer |
| 93 | *Pomacentrus pavo* (39 Beobachter) | 66 | 30 | native ×1 | Meer |
| 94 | *Sufflamen chrysopterum* (36 Beobachter) | 64 | 4 | native ×1 | Meer |
| 95 | *Heniochus pleurotaenia* (47 Beobachter) | 63 | 7 | native ×2 | Meer |
| 96 | *Parupeneus macronemus* (40 Beobachter) | 63 | 18 | native ×2 | Meer |
| 97 | *Pomacanthus annularis* (55 Beobachter) | 63 | 14 | native ×1 | Meer |
| 98 | *Salarias fasciatus* (32 Beobachter) | 62 | 11 | native ×1 | Brack/Meer |
| 99 | *Echidna nebulosa* (56 Beobachter) | 61 | 10 | native ×2 | Meer |
| 100 | *Parupeneus barberinus* (41 Beobachter) | 61 | 22 | native ×2 | Meer |
| 101 | *Ctenochaetus striatus* (31 Beobachter) | 60 | 11 | – | Meer |

### Level 3 (50)

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser |
|---|---|---|---|---|---|
| 102 | *Octopus cyanea* | 60 | 4 | native ×2 | Meer |
| 103 | *Siganus virgatus* | 59 | 12 | native ×1 | Brack/Meer |
| 104 | *Aluterus scriptus* | 58 | 6 | – | Meer |
| 105 | *Gomphosus caeruleus* | 56 | 14 | native ×2 | Meer |
| 106 | *Halichoeres argus* | 56 | 16 | native ×2 | Meer |
| 107 | *Canthigaster petersii* | 55 | 1 | native ×2 | Meer |
| 108 | *Pteropterus antennatus* | 55 | 24 | – | Meer |
| 109 | *Siganus corallinus* | 55 | 4 | native ×1 | Meer |
| 110 | *Caesio xanthonota* | 53 | 9 | native ×2 | Meer |
| 111 | *Lutjanus lutjanus* | 53 | 43 | native ×2 | Meer |
| 112 | *Epinephelus coeruleopunctatus* | 52 | 24 | native ×2 | Meer |
| 113 | *Lutjanus quinquelineatus* | 52 | 28 | native ×2 | Meer |
| 114 | *Cirrhitichthys oxycephalus* | 51 | 14 | – | Meer |
| 116 | *Halichoeres chrysotaenia* | 50 | 36 | native ×1 | Meer |
| 117 | *Plectorhinchus gibbosus* | 50 | 13 | native ×1 | Süß/Brack/Meer |
| 118 | *Abudefduf notatus* | 48 | 8 | native ×1 | Meer |
| 119 | *Acanthurus triostegus* | 48 | 8 | native ×1 | Meer |
| 120 | *Chaetodon trifascialis* | 48 | 9 | native ×1 | Meer |
| 121 | *Lutjanus fulviflamma* | 48 | 13 | native ×2 | Brack/Meer |
| 122 | *Valenciennea sexguttata* | 48 | 40 | native ×2 | Meer |
| 124 | *Platax orbicularis* | 46 | – | native ×2 | Brack/Meer |
| 125 | *Arothron mappa* | 45 | 4 | questionable ×1 | Meer |
| 126 | *Chaetodon falcula* | 45 | 4 | native ×1 | Meer |
| 127 | *Bodianus neilli* | 44 | 10 | native ×3 | Meer |
| 128 | *Thalassoma jansenii* | 44 | 7 | native ×1 | Meer |
| 129 | *Anyperodon leucogrammicus* | 43 | 23 | native ×1 | Meer |
| 130 | *Cephalopholis boenak* | 43 | 62 | native ×2 | Meer |
| 132 | *Scolopsis monogramma* | 43 | 20 | native ×1 | Meer |
| 133 | *Aulostomus chinensis* | 42 | 10 | native ×1 | Meer |
| 134 | *Cephalopholis polyspila* | 42 | 53 | native ×1 | Meer |
| 135 | *Coris batuensis* | 42 | 13 | – | Meer |
| 136 | *Odonus niger* | 42 | 16 | native ×1 | Meer |
| 137 | *Plectorhinchus chaetodonoides* | 42 | 8 | native ×1 | Brack/Meer |
| 138 | *Scolopsis vosmeri* | 42 | 20 | native ×2 | Meer |
| 139 | *Siganus magnificus* | 42 | 11 | native ×2 | Meer |
| 140 | *Bodianus mesothorax* | 41 | 13 | native ×2 | Meer |
| 141 | *Dascyllus abudafur* | 41 | – | – | Meer |
| 142 | *Balistoides conspicillum* | 40 | 2 | – | Brack/Meer |
| 143 | *Helcogramma striata* | 40 | 35 | native ×2 | Meer |
| 144 | *Abudefduf septemfasciatus* | 39 | 4 | native ×2 | Meer |
| 145 | *Acanthurus nigricauda* | 39 | 6 | – | Brack/Meer |
| 146 | *Chlorurus strongylocephalus* | 39 | 2 | – | Meer |
| 147 | *Monotaxis grandoculis* | 39 | 4 | native ×2 | Meer |
| 148 | *Naso unicornis* | 39 | 1 | – | Meer |
| 149 | *Pomacentrus chrysurus* | 39 | 30 | native ×1 | Meer |
| 150 | *Centropyge eibli* | 38 | 26 | native ×1 | Meer |
| 151 | *Gymnothorax fimbriatus* | 38 | 16 | native ×2 | Brack/Meer |
| 152 | *Hemitaurichthys zoster* | 38 | 4 | native ×1 | Meer |
| 153 | *Lutjanus monostigma* | 38 | 5 | native ×2 | Brack/Meer |
| 154 | *Pygoplites diacanthus* | 38 | 4 | native ×1 | Meer |

## Grenzfälle

Je 10 Arten vor und nach jeder Level-Grenze, in der Reihenfolge, in der die Levels sie nehmen (Highlights ab Level 2 übersprungen).

### Level 1/2

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 31 | *Cephalopholis formosa* (80 Beobachter) | 140 | 30 | native ×1 | Meer | 1 |
| 32 | *Pomacentrus moluccensis* (77 Beobachter) | 138 | 44 | native ×2 | Meer | 1 |
| 33 | *Chaetodon octofasciatus* (77 Beobachter) | 136 | 16 | native ×1 | Meer | 1 |
| 34 | *Chaetodon decussatus* (75 Beobachter) | 135 | 4 | native ×2 | Meer | 1 |
| 35 | *Carcharhinus melanopterus* (111 Beobachter) | 125 | 11 | native ×2 | Brack/Meer | 1 |
| 36 | *Chaetodon andamanensis* (74 Beobachter) | 122 | 5 | native ×3 | Meer | 1 |
| 37 | *Heniochus singularius* (78 Beobachter) | 116 | 11 | native ×1 | Meer | 1 |
| 38 | *Scolopsis bilineata* (73 Beobachter) | 116 | 61 | native ×2 | Meer | 1 |
| 39 | *Diodon liturosus* (86 Beobachter) | 114 | 7 | – | Meer | 1 |
| 40 | *Lutjanus biguttatus* (68 Beobachter) | 113 | 14 | native ×2 | Meer | 1 |
| | **Grenze** | | | | | |
| 41 | *Cephalopholis argus* (71 Beobachter) | 111 | 29 | native ×2 | Meer | 2 |
| 42 | *Ostracion cubicum* (75 Beobachter) | 111 | 23 | native ×2 | Meer | 2 |
| 43 | *Balistapus undulatus* (76 Beobachter) | 108 | 19 | native ×2 | Meer | 2 |
| 44 | *Halichoeres scapularis* (53 Beobachter) | 108 | 22 | native ×1 | Meer | 2 |
| 45 | *Chaetodon vagabundus* (65 Beobachter) | 107 | 7 | native ×2 | Meer | 2 |
| 46 | *Eretmochelys imbricata* (83 Beobachter) | 104 | 8 | native ×2 | Brack/Meer | 2 |
| 47 | *Fistularia commersonii* (69 Beobachter) | 104 | 8 | – | Meer | 2 |
| 48 | *Chelonia mydas* (83 Beobachter) | 103 | 9 | native ×2 | Meer | 2 |
| 49 | *Pomacanthus imperator* (66 Beobachter) | 100 | 9 | native ×1 | Meer | 2 |
| 50 | *Dascyllus carneus* (59 Beobachter) | 99 | 22 | – | Meer | 2 |

### Level 2/3

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 92 | *Halichoeres chloropterus* (30 Beobachter) | 66 | 3 | native ×2 | Meer | 2 |
| 93 | *Pomacentrus pavo* (39 Beobachter) | 66 | 30 | native ×1 | Meer | 2 |
| 94 | *Sufflamen chrysopterum* (36 Beobachter) | 64 | 4 | native ×1 | Meer | 2 |
| 95 | *Heniochus pleurotaenia* (47 Beobachter) | 63 | 7 | native ×2 | Meer | 2 |
| 96 | *Parupeneus macronemus* (40 Beobachter) | 63 | 18 | native ×2 | Meer | 2 |
| 97 | *Pomacanthus annularis* (55 Beobachter) | 63 | 14 | native ×1 | Meer | 2 |
| 98 | *Salarias fasciatus* (32 Beobachter) | 62 | 11 | native ×1 | Brack/Meer | 2 |
| 99 | *Echidna nebulosa* (56 Beobachter) | 61 | 10 | native ×2 | Meer | 2 |
| 100 | *Parupeneus barberinus* (41 Beobachter) | 61 | 22 | native ×2 | Meer | 2 |
| 101 | *Ctenochaetus striatus* (31 Beobachter) | 60 | 11 | – | Meer | 2 |
| | **Grenze** | | | | | |
| 102 | *Octopus cyanea* | 60 | 4 | native ×2 | Meer | 3 |
| 103 | *Siganus virgatus* | 59 | 12 | native ×1 | Brack/Meer | 3 |
| 104 | *Aluterus scriptus* | 58 | 6 | – | Meer | 3 |
| 105 | *Gomphosus caeruleus* | 56 | 14 | native ×2 | Meer | 3 |
| 106 | *Halichoeres argus* | 56 | 16 | native ×2 | Meer | 3 |
| 107 | *Canthigaster petersii* | 55 | 1 | native ×2 | Meer | 3 |
| 108 | *Pteropterus antennatus* | 55 | 24 | – | Meer | 3 |
| 109 | *Siganus corallinus* | 55 | 4 | native ×1 | Meer | 3 |
| 110 | *Caesio xanthonota* | 53 | 9 | native ×2 | Meer | 3 |
| 111 | *Lutjanus lutjanus* | 53 | 43 | native ×2 | Meer | 3 |

### Level 3/nicht im Deck

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Level |
|---|---|---|---|---|---|---|
| 145 | *Acanthurus nigricauda* | 39 | 6 | – | Brack/Meer | 3 |
| 146 | *Chlorurus strongylocephalus* | 39 | 2 | – | Meer | 3 |
| 147 | *Monotaxis grandoculis* | 39 | 4 | native ×2 | Meer | 3 |
| 148 | *Naso unicornis* | 39 | 1 | – | Meer | 3 |
| 149 | *Pomacentrus chrysurus* | 39 | 30 | native ×1 | Meer | 3 |
| 150 | *Centropyge eibli* | 38 | 26 | native ×1 | Meer | 3 |
| 151 | *Gymnothorax fimbriatus* | 38 | 16 | native ×2 | Brack/Meer | 3 |
| 152 | *Hemitaurichthys zoster* | 38 | 4 | native ×1 | Meer | 3 |
| 153 | *Lutjanus monostigma* | 38 | 5 | native ×2 | Brack/Meer | 3 |
| 154 | *Pygoplites diacanthus* | 38 | 4 | native ×1 | Meer | 3 |
| | **Grenze** | | | | | |
| 155 | *Stethojulis trilineata* | 38 | 15 | native ×1 | Meer | – |
| 156 | *Aethaloperca rogaa* | 37 | 17 | native ×1 | Meer | – |
| 157 | *Synodus variegatus* | 37 | 77 | questionable ×1 | Meer | – |
| 158 | *Epinephelus erythrurus* | 36 | 13 | native ×1 | Brack/Meer | – |
| 159 | *Neopomacentrus sororius* | 36 | – | native ×1 | Meer | – |
| 160 | *Pomacentrus andamanensis* | 36 | – | native ×2 | Meer | – |
| 161 | *Pomacentrus umbratilus* | 36 | – | native ×2 | Meer | – |
| 162 | *Chlorurus capistratoides* | 35 | 5 | – | Meer | – |
| 163 | *Caesio varilineata* | 34 | – | – | Meer | – |
| 164 | *Caranx ignobilis* | 34 | 7 | native ×2 | Brack/Meer | – |

## Abgleich mit Führern

Das Rezept nennt keinen Führer.
## Änderungen gegenüber dem bestehenden Deck

- neu: 1: *Phyllidia ocellata*
- entfallen: 1: *Tonna dolium*

## Subdeck `corals` (10)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 136 Taxa (Seiten: 1)
- OBIS: 436 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 123
  - zu wenige Nachweise: 123

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|

### Highlights

Das Rezept nennt keine.

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 10/10 (100 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 7/10 (70 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 0/10 (0 %)
- Familien ohne Volksnamen `de`: 8/8 (100 %): *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Oculinidae*, *Plerogyridae*, *Pocilloporidae*
- Familien ohne Volksnamen `en`: 8/8 (100 %): *Dendrophylliidae*, *Euphylliidae*, *Faviidae*, *Fungiidae*, *Lobophylliidae*, *Oculinidae*, *Plerogyridae*, *Pocilloporidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

Keine.

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `en` „Bubble coral“: *Plerogyra sinuosa*, *Physogyra lichtensteini*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Diploastrea heliopora* | 76 | 16 | – | Meer | Hexacorallia |
| 2 | *Plerogyra sinuosa* | 59 | 10 | native ×2 | Meer | Hexacorallia |
| 3 | *Galaxea fascicularis* | 57 | 14 | native ×1 | Meer | Hexacorallia |
| 4 | *Tubastraea micranthus* | 39 | 13 | – | Meer | Hexacorallia |
| 5 | *Physogyra lichtensteini* | 38 | 4 | native ×2 | Meer | Hexacorallia |
| 6 | *Lobophyllia rowleyensis* | 27 | – | native ×2 | Meer | Hexacorallia |
| 7 | *Fimbriaphyllia ancora* | 26 | 2 | native ×1 | Meer | Hexacorallia |
| 8 | *Herpolitha limax* | 25 | 22 | – | Meer | Hexacorallia |
| 9 | *Pocillopora damicornis* | 25 | 17 | native ×2 | Meer | Hexacorallia |
| 10 | *Fungia fungites* | 22 | 19 | native ×1 | Meer | Hexacorallia |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 1 | *Diploastrea heliopora* | 76 | 16 | – | Meer | Hexacorallia | ja |
| 2 | *Plerogyra sinuosa* | 59 | 10 | native ×2 | Meer | Hexacorallia | ja |
| 3 | *Galaxea fascicularis* | 57 | 14 | native ×1 | Meer | Hexacorallia | ja |
| 4 | *Tubastraea micranthus* | 39 | 13 | – | Meer | Hexacorallia | ja |
| 5 | *Physogyra lichtensteini* | 38 | 4 | native ×2 | Meer | Hexacorallia | ja |
| 6 | *Lobophyllia rowleyensis* | 27 | – | native ×2 | Meer | Hexacorallia | ja |
| 7 | *Fimbriaphyllia ancora* | 26 | 2 | native ×1 | Meer | Hexacorallia | ja |
| 8 | *Herpolitha limax* | 25 | 22 | – | Meer | Hexacorallia | ja |
| 9 | *Pocillopora damicornis* | 25 | 17 | native ×2 | Meer | Hexacorallia | ja |
| 10 | *Fungia fungites* | 22 | 19 | native ×1 | Meer | Hexacorallia | ja |
| | **Grenze** | | | | | | |

### Nicht aufgelöste Namen

<details><summary>3 Namen</summary>

*Plesiastrea peroni* (4), *Favites valenciennesi* (2), *Platygyra* (2)

</details>

## Subdeck `invertebrates` (40)

Eigene Taxa, Größe und Filter, Reihenfolge-Quelle und Region des Rezepts. Arten, die schon in einem Level oder einem früheren Subdeck stehen, bleiben draußen; die Führer werden nicht abgeglichen.

- iNaturalist: 1235 Taxa (Seiten: 3)
- OBIS: 5662 Arten mit Nachweisen außer iNaturalist
- ausgeschlossen: 627
  - zu wenige Nachweise: 589
  - von Hand ausgeschlossen: 18
  - schon in einem anderen Subdeck: 10
  - kein Meeresfisch: 9
  - nur tiefer als die Tauchgrenze: 1

### iNaturalist-Namen zugeordnet

Keine (`recipes/inat_names.json`).

### Von Hand ausgeschlossen

| Art | iNat | Grund |
|---|---|---|
| *Coenobita rugosus* | 858 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Coenobita violascens* | 383 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Grapsus albolineatus* | 368 | Felsenkrabbe der Spritzwasserzone, läuft über dem Wasser auf den Uferfelsen. |
| *Coenobita brevimanus* | 135 | Landeinsiedlerkrebs, lebt an Land und geht nur zur Eiablage ans Meer. |
| *Acanthopleura gemmata* | 92 | Käferschnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Dotilla myctiroides* | 82 | Soldatenkrabbe, lebt bei Ebbe auf den Sandflächen am Strand. |
| *Eriphia sebana* | 72 | Felsenkrabbe der Gezeitenzone, sitzt bei Ebbe in Felsspalten über dem Wasser. |
| *Gecarcoidea humei* | 66 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Lepas anserifera* | 65 | Entenmuschel auf Treibgut im offenen Meer, fast nur angespült am Strand beobachtet. |
| *Nerita costata* | 65 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Matuta victor* | 61 | Mondkrabbe, gräbt sich in der Brandung des Sandstrands ein. |
| *Nerita chamaeleon* | 57 | Schnecke der Felsküste, sitzt in der Gezeitenzone über dem Wasser. |
| *Episesarma versicolor* | 53 | Mangrovenkrabbe, lebt im Wurzelwerk und Schlick über dem Wasser. |
| *Porpita porpita* | 52 | Treibt an der Oberfläche der Hochsee und wird vor allem angespült am Strand beobachtet, keine Begegnung am Riff. |
| *Cardisoma carnifex* | 44 | Landkrabbe, lebt an Land und geht nur zum Laichen ans Meer. |
| *Tonna dolium* | 44 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 12 von 15 Beobachtungen mit Angabe „tot“). |
| *Portunus sanguinolentus* | 39 | Schwimmkrabbe der Lagunen und Flussmündungen, vor allem als Fang auf Märkten beobachtet. |
| *Hecuba scortum* | 31 | Fast nur als leere Schale am Strand beobachtet (iNaturalist: 5 von 5 Beobachtungen mit Angabe „tot“). |

### Highlights

| Highlight | Begründung | Rang | Belege | Status |
|---|---|---|---|---|
| *Odontodactylus scyllarus* | Der Pfauenfangschreckenkrebs schlägt mit seinen Keulen so schnell zu, dass Wasser verdampft; Taucher suchen ihn gezielt. | 42 | Reihenfolge-Quelle, Verbreitung | invertebrates |
| *Hymenocera picta* | Die Harlekingarnele frisst nur Seesterne und ist einer der begehrtesten Funde für Unterwasserfotografen. | 139 | Reihenfolge-Quelle, OBIS | invertebrates |

### Prüfung

- Nachweis aus zwei unabhängigen Quellen (Reihenfolge-Quelle und OBIS ohne iNaturalist oder Verbreitung): 38/40 (95 %)
- Endemisch in einer Rezept-Region laut FishBase/SeaLifeBase: 0
- Arten ohne Volksnamen `de` in der Referenz-DB: 23/40 (58 %)
- Arten ohne Volksnamen `en` in der Referenz-DB: 2/40 (5 %)
- Familien ohne Volksnamen `de`: 25/25 (100 %): *Acanthasteridae*, *Archasteridae*, *Cardiidae*, *Chromodorididae*, *Diadematidae*, *Diogenidae*, *Echinometridae*, *Facelinidae*, *Gonodactylidae*, *Holothuriidae*, *Odontodactylidae*, *Ophidiasteridae*, *Ophiocomidae*, *Oreasteridae*, *Palaemonidae*, *Palinuridae*, *Pectinidae*, *Petrosiidae*, *Phyllidiidae*, *Plakobranchidae*, *Porcellanidae*, *Rhynchocinetidae*, *Stenopodidae*, *Stichopodidae*, *Synaptidae*
- Familien ohne Volksnamen `en`: 13/25 (52 %): *Archasteridae*, *Chromodorididae*, *Diadematidae*, *Echinometridae*, *Facelinidae*, *Ophidiasteridae*, *Ophiocomidae*, *Oreasteridae*, *Petrosiidae*, *Phyllidiidae*, *Plakobranchidae*, *Stichopodidae*, *Synaptidae*

Volksnamen wie die App sie wählt (ohne Landesbezug; zur Laufzeit kann die App Namen aus iNaturalist ergänzen). Im Lernmodus Familie fragt die App den Familiennamen ab und fällt ohne Namen in der App-Sprache auf Englisch, dann auf den wissenschaftlichen Namen zurück.

**Arten ohne zweite, unabhängige Quelle:**

- *Stenopus hispidus*: Reihenfolge-Quelle
- *Neopetrolisthes maculatus*: Reihenfolge-Quelle

**Eine Art unter zwei Einträgen?** Deck-Arten mit gleichem Volksnamen oder gemeinsamem wissenschaftlichem Namen:

- gleicher Volksname `de` „Nacktschnecke“: *Pteraeolidia semperi*, *Phyllidia elegans*

### Arten

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse |
|---|---|---|---|---|---|---|
| 1 | *Tridacna crocea* | 313 | 12 | native ×2 | Meer | Bivalvia |
| 2 | *Acanthaster planci* | 213 | 32 | native ×1 | Meer | Asteroidea |
| 3 | *Diadema setosum* | 213 | 8 | – | Meer | Echinoidea |
| 4 | *Linckia laevigata* | 213 | 53 | – | Meer | Asteroidea |
| 5 | *Pteraeolidia semperi* | 161 | 26 | – | Meer | Gastropoda |
| 6 | *Phyllidia varicosa* | 157 | 38 | native ×1 | Meer | Gastropoda |
| 7 | *Holothuria atra* | 154 | 2 | native ×2 | Meer | Holothuroidea |
| 8 | *Holothuria leucospilota* | 151 | 11 | native ×2 | Meer | Holothuroidea |
| 9 | *Echinothrix calamaris* | 148 | 12 | – | Meer | Echinoidea |
| 10 | *Pearsonothuria graeffei* | 140 | 1 | native ×2 | Meer | Holothuroidea |
| 11 | *Culcita schmideliana* | 125 | 13 | – | Meer | Asteroidea |
| 12 | *Xestospongia testudinaria* | 121 | 6 | native ×1 | Meer | Demospongiae |
| 13 | *Panulirus versicolor* | 114 | 1 | native ×2 | Meer | Malacostraca |
| 14 | *Tridacna maxima* | 113 | 17 | native ×3 | Brack/Meer | Bivalvia |
| 15 | *Archaster typicus* | 108 | 20 | native ×1 | Meer | Asteroidea |
| 16 | *Plakobranchus ocellatus* | 104 | 5 | native ×1 | Meer | Gastropoda |
| 17 | *Tridacna squamosa* | 90 | 10 | native ×2 | Meer | Bivalvia |
| 18 | *Stichopus chloronotus* | 85 | 5 | native ×2 | Meer | Holothuroidea |
| 19 | *Hypselodoris pulchella* | 81 | 42 | native ×1 | Meer | Gastropoda |
| 20 | *Actinopyga mauritiana* | 65 | 4 | native ×2 | Meer | Holothuroidea |
| 21 | *Ophiocoma scolopendrina* | 63 | 11 | – | Meer | Ophiuroidea |
| 22 | *Pedum spondyloideum* | 59 | 5 | – | Meer | Bivalvia |
| 23 | *Phyllidiella nigra* | 59 | 15 | native ×1 | Meer | Gastropoda |
| 24 | *Stenopus hispidus* | 58 | – | – | Meer | Malacostraca |
| 25 | *Neopetrolisthes maculatus* | 55 | – | – | Meer | Malacostraca |
| 26 | *Phyllidiella zeylanica* | 54 | 46 | native ×1 | Meer | Gastropoda |
| 27 | *Goniobranchus annulatus* | 53 | 28 | – | Meer | Gastropoda |
| 28 | *Protoreaster nodosus* | 53 | 6 | native ×1 | Meer | Asteroidea |
| 29 | *Dardanus megistos* | 52 | 1 | native ×2 | Meer | Malacostraca |
| 30 | *Echinometra mathaei* | 52 | 7 | – | Meer | Echinoidea |
| 31 | *Phyllidia elegans* | 50 | 20 | – | Meer | Gastropoda |
| 32 | *Phyllidia coelestis* | 49 | 13 | – | Meer | Gastropoda |
| 33 | *Goniobranchus geminus* | 47 | 33 | – | Meer | Gastropoda |
| 34 | *Gonodactylus chiragra* | 44 | 1 | native ×1 | Meer | Malacostraca |
| 35 | *Rhynchocinetes durbanensis* | 44 | 4 | – | Meer | Malacostraca |
| 36 | *Dardanus lagopodes* | 43 | – | native ×1 | Meer | Malacostraca |
| 37 | *Synapta maculata* | 42 | 1 | – | Meer | Holothuroidea |
| 38 | *Phyllidia ocellata* | 41 | 47 | native ×1 | Meer | Gastropoda |
| 42 | *Odontodactylus scyllarus* (Highlight; 33 Beobachter) | 39 | – | native ×1 | Meer | Malacostraca |
| 139 | *Hymenocera picta* (Highlight; 11 Beobachter) | 13 | 4 | – | Meer | Malacostraca |

### Grenzfälle

Je 10 Arten vor und nach der Grenze (Highlights übersprungen).

| Rang | Art | iNat | OBIS ohne iNat | FishBase/SLB im Gebiet | Wasser | Klasse | Im Subdeck |
|---|---|---|---|---|---|---|---|
| 29 | *Dardanus megistos* | 52 | 1 | native ×2 | Meer | Malacostraca | ja |
| 30 | *Echinometra mathaei* | 52 | 7 | – | Meer | Echinoidea | ja |
| 31 | *Phyllidia elegans* | 50 | 20 | – | Meer | Gastropoda | ja |
| 32 | *Phyllidia coelestis* | 49 | 13 | – | Meer | Gastropoda | ja |
| 33 | *Goniobranchus geminus* | 47 | 33 | – | Meer | Gastropoda | ja |
| 34 | *Gonodactylus chiragra* | 44 | 1 | native ×1 | Meer | Malacostraca | ja |
| 35 | *Rhynchocinetes durbanensis* | 44 | 4 | – | Meer | Malacostraca | ja |
| 36 | *Dardanus lagopodes* | 43 | – | native ×1 | Meer | Malacostraca | ja |
| 37 | *Synapta maculata* | 42 | 1 | – | Meer | Holothuroidea | ja |
| 38 | *Phyllidia ocellata* | 41 | 47 | native ×1 | Meer | Gastropoda | ja |
| | **Grenze** | | | | | | |
| 39 | *Thelenota ananas* | 41 | 1 | native ×2 | Meer | ? | nein |
| 40 | *Stylissa massa* | 40 | 5 | native ×1 | Meer | ? | nein |
| 41 | *Mauritia arabica* | 39 | 31 | native ×2 | Meer | ? | nein |
| 43 | *Spondylus varius* | 38 | – | – | Meer | ? | nein |
| 44 | *Versuriga anadyomene* | 38 | 1 | native ×1 | Meer | ? | nein |
| 45 | *Calappa hepatica* | 37 | 2 | native ×2 | Meer | ? | nein |
| 46 | *Comaster schlegelii* | 37 | 3 | – | Meer | ? | nein |
| 47 | *Choriaster granulatus* | 35 | 2 | – | Meer | ? | nein |
| 48 | *Gymnodoris striata* | 34 | 1 | – | Meer | ? | nein |
| 49 | *Cypraea tigris* | 33 | 14 | native ×2 | Meer | ? | nein |

### Nicht aufgelöste Namen

<details><summary>287 Namen</summary>

*Lissachatina fulica* (495), *Sarika siamensis* (276), *Austruca annulipes* (224), *Radianthus magnifica* (183), *Austruca bengali* (123), *Phricotelphusa limula* (81), *Gelasimus tetragonon* (65), *Tubuca rosea* (52), *Tubuca forcipata* (48), *Ancylocaris brevicarpalis* (36), *Thranita crenata* (35), *Phyllidia marindica* (33), *Perisesarma dusumieri* (29), *Halgerda stricklandi* (28), *Thranita prymna* (28), *Nerita balteata* (26), *Samla bicolor* (25), *Tuerkayana magnum* (25), *Pseudoceros concinnus* (24), *Valiguna siamensis* (24), *Sarika resplendens* (23), *Fromia nodosa* (21), *Halgerda indotessellata* (21), *Atergatis ocyroe* (20), *Demanietta renongensis* (19), *Aldisa erwinkoehleri* (18), *Parmarion martensi* (18), *Tubuca paradussumieri* (17), *Amphidromus atricallosus* (16), *Thuridilla coerulea* (16), *Leptopoma perlucidum* (14), *Amphimedon paraviridis* (13), *Metaplax crenulata* (13), *Reishia bitubercularis* (13), *Macrophthalmus pacificus* (12), *Pseudoceros meenae* (12), *Hyalimax andamanica* (11), *Scopalina rubra* (11), *Haliclona nematifera* (10), *Reticulidia suzanneae* (10), *Thuridilla moebii* (10), *Caloria militaris* (9), *Coenobita lila* (9), *Cryptoplax oculata* (9), *Goniobranchus gleniei* (9), *Haliclona acoroides* (9), *Hemiplecta salangana* (9), *Sayamia sexpunctata* (9), *Terrapotamon longitarsus* (9), *Amphimedon queenslandica* (8), *Atyopsis moluccensis* (8), *Cerberilla annulata* (8), *Edwardsianthus pudicus* (8), *Ocypode sinensis* (8), *Paratectonatica tigrina* (8), *Pseudoceros prudhoei* (8), *Tubuca coarctata* (8), *Coryphellina exoptata* (7), *Emerita emeritus* (7), *Halgerda bacalusia* (7), *Laevicaulis alte* (7), *Naria lamarckii* (7), *Phyllidia alyta* (7), *Phyllidia multituberculata* (7), *Thranita spinimana* (7), *Dotilla intermedia* (6), *Echinodiscus andamanensis* (6), *Fasciarma fasciatum* (6), *Hemiplecta retrorsa* (6), *Leptopoma taivanum* (6), *Clarkcomanthus mirabilis* (5), *Costasiella usagi* (5), *Cycloporus venetus* (5), *Neosarmatium asiaticum* (5), *Ophiomastix pictum* (5), *Siphonaria radiata* (5), *Tubuca alcocki* (5), *Amphidromus andamanicus* (4), *Caridina sumatrensis* (4), *Hexabranchus lacer* (4), *Hypselodoris zebrina* (4), *Lysiosquilla lisa* (4), *Nemalecium caeruleus* (4), *Oxynoe jordani* (4), *Pila celebensis* (4), *Salangathelphusa anophrys* (4), *Sarika kawtaoensis* (4), *Taphrenalla alba* (4), *Tenellia puti* (4), *Thranita danae* (4), *Tortulosa tortuosa* (4), *Tytthosoceros lizardensis* (4), *Armina scotti* (3), *Bradybaena similaris* (3), *Circulium vitatum* (3), *Dermatobranchus caeruleomaculatus* (3), *Dermatobranchus gonatophorus* (3), *Desmaulus extinctorium* (3), *Dolomena vittata* (3), *Elysia aowthai* (3), *Goniobranchus conchyliatus* (3), *Goniobranchus trimarginatus* (3), *Hermania orca* (3), *Laevicaulis haroldi* (3), *Lamarcka avellana* (3), *Paracondylactis singaporensis* (3), *Paraleptuca crassipes* (3), *Phricotelphusa deharvengi* (3), *Plesiastrea peroni* (3), *Pseudobiceros splendidus* (3), *Pseudoceros goslineri* (3), *Pseudoceros magangensis* (3), *Pseudoceros paralaticlavus* (3), *Pseudoceros vishnui* (3), *Samla riwo* (3), *Sesarmops indicus* (3), *Tenellia viei* (3), *Terrapotamon abbotti* (3), *Tetraclita kuroshioensis* (3), *Zenopontonia soror* (3), *Agaronia gibbosa* (2), *Amphidromus leucoxanthus* (2), *Arakawania granulata* (2), *Austruca perplexa* (2), *Baeolidia moebii* (2), *Baptozius vinosus* (2), *Clibanarius boschmai* (2), *Cliona caesia* (2), *Cryptospira strigata* (2), *Cyerce basi* (2), *Diminovula kosugei* (2), *Doxander operosus* (2), *Elysia asbecki* (2), *Epidendrium billeeanum* (2), *Eubranchopsis virginalis* (2), *Eubranchus ocellatus* (2), *Euplexaura erecta* (2), *Favites valenciennesi* (2), *Filifusus filamentosus* (2), *Goniobranchus leopardus* (2), *Haloa aptei* (2), *Latona solida* (2), *Lissachatina immaculata* (2), *Longchaeus acus* (2), *Megaustenia siamensis* (2), *Melithaea variabilis* (2), *Mictyris thailandensis* (2), *Murex djarianensis* (2), *Palaemonella smiti* (2), *Pentaster hybridus* (2), *Phricotelphusa ranongi* (2), *Phricotelphusa sukreei* (2), *Phycocaris simulans* (2), *Platygyra* (2), *Produnga rubropunctata* (2), *Pseudoceros auranticrinis* (2), *Pseudoceros laingensis* (2), *Pseudoceros scintillatus* (2), *Rhodactis bryoides* (2), *Rhodactis inchoata* (2), *Salangathelphusa brevicarinata* (2), *Sarika bocourti* (2), *Satiella christinae* (2), *Scopimera proxima* (2), *Sheldonella lateralis* (2), *Siphopteron tigrinum* (2), *Tegillarca aequilatera* (2), *Thaksinthelphusa yongchindaratae* (2), *Thorunna horologia* (2), *Tylothais virgata* (2), *Aegires flores* (1), *Alpheus richardsoni* (1), *Alycaeus conformis* (1), *Amonovula piriei* (1), *Amphidromus areolatus* (1), *Amphimedon sulcata* (1), *Arestorides argus* (1), *Belocaulus angustipes* (1), *Berndtia purpurea* (1), *Bistolida hirundo* (1), *Cantharus tranquebaricus* (1), *Caridina macrophora* (1), *Cellana cylindrica* (1), *Chelidonura castanea* (1), *Chloeia incerta* (1), *Chloritis helferi* (1), *Chloritis wimberleyi* (1), *Clithon oualaniense* (1), *Conus nicobaricus* (1), *Conus renateae* (1), *Corymorpha tropica* (1), *Cryptosemelus tigrinus* (1), *Cubaris murina* (1), *Cyclophorus leai* (1), *Cyclophorus malayanus* (1), *Cyclotus setosus* (1), *Dendrodoris krusensternii* (1), *Diplommatina canaliculata* (1), *Dolomena turturella* (1), *Dosinia* (1), *Eclogavena interrupta* (1), *Elysia thompsoni* (1), *Enoplolambrus pransor* (1), *Ergaea walshi* (1), *Euthria aracanensis* (1), *Fromia armata* (1), *Goniosupradens obtusifrons* (1), *Gracidina gracillima* (1), *Gymnodoris feyae* (1), *Haloa constricta* (1), *Herviella albida* (1), *Hyalimax reinhardti* (1), *Hypselodoris ghardaqana* (1), *Hypselodoris juniperae* (1), *Ilyella gigas* (1), *Ilyoplax integra* (1), *Indianastra sarasini* (1), *Indoplanorbis exustus* (1), *Kabeiro rubroreticulata* (1), *Kermidaphnella pumila* (1), *Labuanium politum* (1), *Lamarcka ventricosa* (1), *Leptodius affinis* (1), *Leptopoma marginellus* (1), *Leptopoma roepstorffianum* (1), *Lysiosquilla sulcata* (1), *Lysmata rauli* (1), *Melampus* (1), *Myra hainanica* (1), *Nerita nigrita* (1), *Noumeaella rehderi* (1), *Okenia rhinorma* (1), *Oliva pacifica* (1), *Optediceros breviculum* (1), *Parasesarma ungulata* (1), *Parvioris fulvescens* (1), *Percnon sinense* (1), *Petrosia hebes* (1), *Phalium fimbria* (1), *Philyra granulosa* (1), *Phricotelphusa sirindhorn* (1), *Phyllodesmium undulatum* (1), *Phyllognathia simplex* (1), *Pillucina pisidium* (1), *Pirenella microptera* (1), *Placamen placidum* (1), *Plakortis badabaluensis* (1), *Planorbarius corneus* (1), *Platyzoanthus mussoides* (1), *Pleuropoma nicobarica* (1), *Polybranchia jannae* (1), *Primovula panthera* (1), *Prostheceraeus fuscolineatus* (1), *Pseudobiceros gloriosus* (1), *Pseudobiceros hymanae* (1), *Pseudoceros agattiensis* (1), *Pseudoceros depiliktabub* (1), *Pseudoceros monostichos* (1), *Quantula striata* (1), *Radianthus doreensis* (1), *Rhiostoma jalorense* (1), *Rhyssoplax peregrina* (1), *Ruditapes aspera* (1), *Scopalina hapalia* (1), *Sesarmops weberi* (1), *Siamthelphusa improvisa* (1), *Sinotaia quadrata* (1), *Siphonaria radians* (1), *Strigatella scutulata* (1), *Subulina octona* (1), *Tanychlamys kelantanensis* (1), *Taphrenalla corona* (1), *Taphrenalla diadema* (1), *Tenellia bughaw* (1), *Tenellia goniophaga* (1), *Tenellia nakapila* (1), *Terebra commaculata* (1), *Thalamita* (1), *Thuridilla ratna* (1), *Tomoberthella martensi* (1), *Trapania euryeia* (1), *Tubulophilinopsis lineolata* (1), *Unidentia sandramillenae* (1), *Verconia alboannulata* (1), *Verconia romeri* (1), *Vexillum woldemarii* (1), *Videna pseudosanis* (1)

</details>

## Nicht aufgelöste Namen der Reihenfolge-Quelle

Die Referenz-DB der App kennt diese Namen nicht; die App fände sie auch nicht.

| Name | iNat |
|---|---|
| *Valenciennea schlieweni* | 7 |
| *Aplocheilus armatus* | 4 |
| *Eviotops mikiae* | 3 |
| *Acanthosepion aculeatum* | 2 |
| *Paracanthocobitis epimekes* | 2 |
| *Pterygoplichthys* | 2 |
| *Doboatherina salangensis* | 1 |
| *Mystacoleucus obtusirostris* | 1 |
| *Tor* | 1 |
| *Valenciennea zaboae* | 1 |
