# Controlerapport Boodje

Controle van **2026-12-23**. Gemaakt door `tools/audit.cjs` en `tools/audit_report.cjs`; maatstaf in `tools/AUDIT.md`.

## Samenvatting

- **384 fouten** in deze controle, waarvan **24 nieuw** (23 bij aanbiedingen, 1 bij productkeuzes).
- Aanbiedingen: 470 getoond bij 246 controleregels, 92 fout (20%).
- Productkeuzes: 2525 gekozen, 292 fout (12%); 181 keer niets gevonden.
- Datacontrole aanbiedingen: 136 meldingen (136 bij aanbiedingen die nu in de app staan).

- Vaste prijzen mogelijk verouderd bij: **ah, dekamarkt** (zie Versheid).

## Versheid vaste prijzen

Folder = normale prijs die de folder noemt bij een aanbieding, vergeleken met de vaste prijs in de app voor precies dezelfde productnaam. Laatste wijziging = laatste peildatum waarop de bron voor die winkel nog iets veranderde (data/db/snapshots.tsv).

| winkel | bron vaste prijzen | vergeleken | wijkt af | laatste wijziging in database |
|---|---|---:|---:|---|
| ah ⚠️ | Checkjebon open data + prijsgeheugen: 2324 prijzen bijgewerkt, 0 toegevoegd (6090 bekend) | 986 | 65 (7%) | nooit sinds 2025-11-24 |
| aldi | aldi.nl 2026-12-23 | 6 | 3 (50%) | 2026-12-23 |
| dekamarkt ⚠️ | www.dekamarkt.nl 2026-12-23 | 155 | 66 (43%) | 2026-12-23 |
| dirk | www.dirk.nl 2026-12-23 | 6 | 6 (100%) | 2026-12-23 |
| hoogvliet | hoogvliet.nl 2026-12-23 | 222 | 45 (20%) | 2026-12-23 |
| jumbo | Checkjebon open data | 626 | 111 (18%) | 2026-12-14 |
| lidl | Checkjebon open data (via boodschaapje.nl) + prijsgeheugen: 24 prijzen bijgewerkt, 26 toegevoegd (105 bekend) | 5 | 0 (0%) | 2026-12-14 |
| plus | plus.nl 2026-12-22 | 1139 | 142 (12%) | 2026-12-23 |
| poiesz | Checkjebon open data | 136 | 5 (4%) | 2026-12-14 |
| spar | Checkjebon open data | 2 | 2 (100%) | 2026-12-14 |
| vomar | Checkjebon open data | 0 | – | 2026-12-09 |

## Per winkel

| winkel | aanbiedingen getoond | fout | productkeuzes | fout |
|---|---:|---:|---:|---:|
| ah | 54 | 20 | 246 | 14 |
| aldi | 38 | 5 | 230 | 27 |
| dekamarkt | 41 | 8 | 245 | 20 |
| dirk | 28 | 3 | 246 | 20 |
| hoogvliet | 65 | 9 | 244 | 17 |
| jumbo | 43 | 8 | 246 | 20 |
| lidl | 30 | 5 | 243 | 13 |
| plus | 71 | 12 | 245 | 14 |
| poiesz | 68 | 19 | 184 | 72 |
| spar | 6 | 0 | 245 | 19 |
| vomar | 26 | 3 | 151 | 56 |

## Nieuwe fouten bij aanbiedingen

| winkel | regel | aanbieding | reden |
|---|---|---|---|
| poiesz | 1 kg sinaasappel | Appel Mango Sinaasappel (1+1 gratis, €1,40) | vruchtensap bij sinaasappels |
| poiesz | 500 g aardbeien | Smootie Aardbei-banaan (1+1 gratis, €1,45) | smoothie bij aardbeien |
| dekamarkt | 1 mango | Sinaasappel Mango (1+1 GRATIS, €2,00) | sap sinaasappel-mango bij mango |
| poiesz | 1 mango | Appel Mango Sinaasappel (1+1 gratis, €1,40) | vruchtensap bij mango |
| poiesz | 1 kiwi | Sinaasappel - Kiwi (1+1 gratis, €1,40) | sap sinaasappel-kiwi bij kiwi |
| jumbo | 1 pak crackers | Party crackers 6 Stuks (1+1 gratis, €1,50) | party crackers (knalbonbons) zijn non-food, geen crackers |
| poiesz | 1 l appelsap | Sinaasappelsap (1+1 gratis, €1,34) | sinaasappelsap bij appelsap |
| plus | 100 g salami | PLUS Pinsa salami (2 voor 1.49, €0,74) | pinsa salami is een gerecht, geen salami |
| plus | 4 tomaten | Mutti Kers Tomaten (2+1 gratis, €1,66) | Mutti kerstomaten in blik bij verse tomaten |
| plus | 1 blik mais | La Morena Tortilla mais (2e halve prijs, €2,17) | tortilla's/chips bij blik mais |
| poiesz | 4 tomaten | Gemarineerde tomaten (3 voor 6.00, €2,00) | gemarineerde tomaten (tapas) zijn geen verse tomaten |
| poiesz | 1 pot mosterd | Kaasblokjes mosterd (3 voor 6.00, €2,00) | kaasblokjes mosterd zijn geen mosterd |
| poiesz | 1 tl komijn | Kaasblokjes komijn (3 voor 6.00, €2,00) | kaasblokjes komijn zijn geen komijn |
| poiesz | 1 bakje verse basilicum | Kaasblokjes tomaat-basilicum (3 voor 6.00, €2,00) | kaasblokjes tomaat-basilicum zijn geen verse basilicum |
| poiesz | 1 broccoli | Quiche Broccoli Kaas (voor 6,99, €6,99) | quiche met broccoli is geen broccoli |
| poiesz | 200 g sperziebonen | Ovenschotel Sperziebonen met spek (voor 4,00, €4,00) | ovenschotel is geen sperziebonen |
| poiesz | 1 stukje gember | Roomkaas Gember (voor 2,39, €2,39) | roomkaas met gember is geen gember |
| dekamarkt | 1 kg appels | Feestbubbels appel & aardbei (voor 1,99, €1,99) | kinderchampagne appel-aardbei is geen appels |
| poiesz | 1 kg appels | Flevosap Appel (voor 2,50, €2,50) | appelsap bij appels |
| poiesz | 500 g druiven | Healthy Hand choco druiven wit (voor 3,00, €3,00) | chocoladedruiven zijn snoep, geen druiven |
| poiesz | 500 g kipfilet | Ovengebakken Kipfilet (voor 2,50, €2,50) | ovengebakken kipfilet is vleeswaren, geen vers vlees |
| poiesz | 500 g gehakt | Govega rulgehakt (voor 1,99, €1,99) | vegetarisch rulgehakt bij gehakt |
| poiesz | 1 kg suiker | Kaneelsuiker (voor 2,00, €2,00) | kaneelsuiker bij kristalsuiker |

## Nieuwe fouten bij productkeuzes

| winkel | regel | gekozen | reden |
|---|---|---|---|
| aldi | 1 tl chilivlokken | Speculaasbrokken 4 stuks. 500 g €1,39 | speculaasbrokken bij chilivlokken |

## Alle fouten in deze controle

### Aanbiedingen (92)

| winkel | regel | aanbieding | reden |
|---|---|---|---|
| ah | 1 kg zoete aardappel | AH Pureersoep zoete aardappel paprika (2 voor 7.00, €3,50) | pureersoep is geen zoete aardappel |
| jumbo | 1 kg zoete aardappel | Jumbo Frietjes Zoete Aardappel 400 g (voor 2,19, €2,19) | diepvriesfrietjes zijn geen verse zoete aardappel |
| ah | 1 ui | AH Rauwkost Amsterdamse ui (2 voor 4.00, €2,00) | ingelegde rauwkost-uitjes zijn geen ui |
| hoogvliet | 3 teentjes knoflook | Feestelijk Monkey bread kaas knoflook (voor 2,49, €2,49) | monkey bread kaas knoflook is brood, geen knoflook |
| plus | 3 teentjes knoflook | Maretti Bruschette Knoflook (2 voor 2.99, €1,50) | bruschette (snack) is geen knoflook |
| ah | 500 g wortels | AH 75% Groentesmoothie wortel mango (3 voor 5.00, €1,67) | groentesmoothie is geen verse wortel |
| ah | 1 bos wortelen | AH 75% Groentesmoothie wortel mango (3 voor 5.00, €1,67) | groentesmoothie is geen bos wortelen |
| ah | 1 broccoli | AH Slaverrijker broccoli/paprika (3 voor 6.00, €2,00) | slaverrijker (saladetopping) is geen verse broccoli |
| poiesz | 1 broccoli | Quiche Broccoli Kaas (voor 6,99, €6,99) | quiche met broccoli is geen broccoli |
| ah | 1 courgette | AH Terra Pureersoep courgette (2 voor 7.00, €3,50) | pureersoep, geen courgette |
| ah | 1 aubergine | AH Terra Uit eigen keuken miso aubergine (2 voor 12.00, €6,00) | kant-en-klaar misogerecht is geen aubergine |
| ah | 1 komkommer | AH Rauwkost komkommer (2 voor 4.00, €2,00) | zoetzure rauwkost in pot is geen verse komkommer |
| hoogvliet | 4 tomaten | Heinz Gepelde tomaten (voor 0,99, €0,99) | gepelde tomaten in blik bij verse tomaten |
| jumbo | 4 tomaten | Mutti Gepelde Tomaten 400g (2e halve prijs, €1,49) | gepelde tomaten in blik bij verse tomaten |
| plus | 4 tomaten | Mutti Kers Tomaten (2+1 gratis, €1,66) | Mutti kerstomaten in blik bij verse tomaten |
| poiesz | 4 tomaten | Gemarineerde tomaten (3 voor 6.00, €2,00) | gemarineerde tomaten (tapas) zijn geen verse tomaten |
| ah | 1 pompoen | AH Liefde & Passie Desem pompoen (1+1 gratis, €1,65) | desembrood pompoen is geen pompoen |
| dekamarkt | 1 pompoen | DekaVers Batard desem pompoen (voor 1,49, €1,49) | pompoenbrood is geen pompoen |
| poiesz | 200 g sperziebonen | Ovenschotel Sperziebonen met spek (voor 4,00, €4,00) | ovenschotel is geen sperziebonen |
| poiesz | 1 stukje gember | Roomkaas Gember (voor 2,39, €2,39) | roomkaas met gember is geen gember |
| ah | 2 bieten | AH 75% Groentesmoothie rode biet aardbei (3 voor 5.00, €1,67) | groentesmoothie rode biet is geen biet |
| dekamarkt | 1 kg appels | Feestbubbels appel & aardbei (voor 1,99, €1,99) | kinderchampagne appel-aardbei is geen appels |
| lidl | 1 kg appels | Pers-sinaasappels (voor 1,89, €1,89) | pers-sinaasappels zijn geen appels |
| poiesz | 1 kg appels | Flevosap Appel (voor 2,50, €2,50) | appelsap bij appels |
| vomar | 1 kg appels | Gevulde Aardappels (voor 3,99, €3,99) | gevulde aardappels zijn geen appels |
| ah | 1 kg sinaasappel | AH Excellent gedroogde schijfjes Aardbei, citroen of sinaasappel (voor 2,49, €2,49) | gedroogde fruitschijfjes zijn geen sinaasappels |
| poiesz | 1 kg sinaasappel | Appel Mango Sinaasappel (1+1 gratis, €1,40) | vruchtensap bij sinaasappels |
| ah | 500 g aardbeien | Verkade Kids&Co Prinses Aardbei (2 voor 3.99, €2,00) | koekjes met aardbeismaak zijn geen aardbeien |
| dekamarkt | 500 g aardbeien | Trifle Aardbei (voor 2,99, €2,99) | trifle aardbei is een toetje, geen aardbeien |
| plus | 500 g aardbeien | Bonne Maman Aardbeien & frambozen (voor 2,92, €2,92) | Bonne Maman aardbeien & frambozen is jam, geen verse aardbeien |
| poiesz | 500 g aardbeien | Smootie Aardbei-banaan (1+1 gratis, €1,45) | smoothie bij aardbeien |
| poiesz | 500 g druiven | Healthy Hand choco druiven wit (voor 3,00, €3,00) | chocoladedruiven zijn snoep, geen druiven |
| ah | 1 mango | AH Roomkaasbal mango-perzik (2+1 gratis, €1,99) | roomkaasbal mango is geen mango |
| dekamarkt | 1 mango | Sinaasappel Mango (1+1 GRATIS, €2,00) | sap sinaasappel-mango bij mango |
| poiesz | 1 mango | Appel Mango Sinaasappel (1+1 gratis, €1,40) | vruchtensap bij mango |
| plus | 1 kiwi | Healthy People Boosting golden kiwi (voor 2,49, €2,49) | kiwi-drankje/shot is geen kiwi |
| poiesz | 1 kiwi | Sinaasappel - Kiwi (1+1 gratis, €1,40) | sap sinaasappel-kiwi bij kiwi |
| dirk | 500 g kipfilet | Roasted kipfilet (voor 1,99, €1,99) | roasted kipfilet is beleg, geen vers vlees |
| hoogvliet | 500 g kipfilet | Gegrilde kipfilet (voor 2,19, €2,19) | gegrilde kipfilet is vleeswaren, geen verse kipfilet |
| poiesz | 500 g kipfilet | Ovengebakken Kipfilet (voor 2,50, €2,50) | ovengebakken kipfilet is vleeswaren, geen vers vlees |
| vomar | 500 g kipfilet | Slagers Ambacht Versgesneden Ovenbakken Kipfilet (voor 2,29, €2,29) | versgesneden kipfilet is beleg, geen vers vlees |
| aldi | 500 g kipfilet | Kipfilet (-10%, €5,65) | €0,99 voor kipfilet onwaarschijnlijk (waarschijnlijk per 100 g) |
| plus | 500 g gehakt | PLUS Plantaardig gehakt (voor 2,24, €2,24) | plantaardig gehakt bij gehakt |
| poiesz | 500 g gehakt | Govega rulgehakt (voor 1,99, €1,99) | vegetarisch rulgehakt bij gehakt |
| jumbo | 4 hamburgers | Mini broodje hamburger (2+1 gratis, €4,66) | mini broodjes hamburger zijn een snack |
| vomar | 500 g varkenshaas | Ovenschotel Varkenshaas (voor 6,99, €6,99) | ovenschotel is een gerecht, geen varkenshaas |
| plus | 200 g spekjes | PLUS Plantaardige spekjes (voor 1,27, €1,27) | plantaardige spekjes bij spekjes |
| ah | 200 g gerookte zalm | Excellent gerookte zalm (voor 1.199,00, €1,19) | prijs onzin (1.199,00 gelezen als 1,19) |
| lidl | 300 g garnalen | DELUXE Tempura garnalen (voor 4,49, €4,49) | tempura garnalen zijn een snack |
| dekamarkt | 100 g salami | Wagner Piccolinis salami, 9 stuks (voor 1,99, €1,99) | mini-pizza's met salami zijn geen salami |
| plus | 100 g salami | PLUS Pinsa salami (2 voor 1.49, €0,74) | pinsa salami is een gerecht, geen salami |
| hoogvliet | 500 g magere kwark | Optimel Magere Kwark Aardbei (voor 1,79, €1,79) | aardbeienkwark bij magere kwark naturel |
| dekamarkt | 125 g mozzarella | Wagner Piccolinis mozzarella tomaat 9 stuks (voor 1,99, €1,99) | mini-pizza's met mozzarella zijn geen mozzarella |
| poiesz | 125 g mozzarella | Ovenschotel pangasius-mozzarella (voor 4,50, €4,50) | ovenschotel pangasius is geen mozzarella |
| hoogvliet | 200 g geitenkaas | Daily Chef Quiche geitenkaas (voor 2,99, €2,99) | quiche geitenkaas is geen geitenkaas |
| aldi | 200 g geitenkaas | Gourmet Geitenkaas met spek (voor 2,99, €2,99) | geitenkaas met spek is een hapje, geen geitenkaas |
| dirk | 150 g roomkaas | Bits & Bites Hamrolletje aspergeroomkaas (voor 1,69, €1,69) | hamrolletje is geen roomkaas |
| ah | 1 pot honing | Dr. van der Hoog Peel off masker honing (2e halve prijs, €1,94) | peel-off gezichtsmasker is non-food, geen honing |
| jumbo | 1 pak crackers | Party crackers 6 Stuks (1+1 gratis, €1,50) | party crackers (knalbonbons) zijn non-food, geen crackers |
| ah | 200 g couscous | AH Slaverrijker couscous (3 voor 6.00, €2,00) | saladetopping, geen couscous |
| dekamarkt | 1 pot pesto | DekaVers Kip pesto (voor 2,29, €2,29) | kip pesto is vlees, geen pot pesto |
| jumbo | 1 blik mais | Baby Mais 150 g (voor 2,49, €2,49) | verse babymais bij blik mais |
| plus | 1 blik mais | La Morena Tortilla mais (2e halve prijs, €2,17) | tortilla's/chips bij blik mais |
| poiesz | 1 pot mosterd | Kaasblokjes mosterd (3 voor 6.00, €2,00) | kaasblokjes mosterd zijn geen mosterd |
| plus | 1 fles ketchup | Chio POM-BAR Ketchup (2 voor 2.99, €1,50) | chips, geen ketchup |
| ah | 1 kg suiker | AH Excellent Suikerspinsuiker, 200 g (voor 2,49, €2,49) | suikerspinsuiker 200 g bij gewone suiker |
| poiesz | 1 kg suiker | Kaneelsuiker (voor 2,00, €2,00) | kaneelsuiker bij kristalsuiker |
| aldi | 1 kg suiker | Home Sweet Home Poedersuiker (voor 0,89, €0,89) | poedersuiker is geen kristalsuiker |
| ah | 1 pak poedersuiker | AH Excellent Vormpjes poedersuiker (voor 1,49, €1,49) | decoratievormpjes, geen pak poedersuiker |
| ah | 200 g amandelen | AH Excellent meringuerol karamel en amandel (voor 5,99, €5,99) | meringuerol is geen amandelen |
| hoogvliet | 1 tl komijn | Koggelandse kaas belegen komijn plakken (voor 2,78, €2,78) | komijnekaas is geen komijn |
| poiesz | 1 tl komijn | Kaasblokjes komijn (3 voor 6.00, €2,00) | kaasblokjes komijn zijn geen komijn |
| jumbo | 1 tl kaneel | Tulband kaneel (voor 4,99, €4,99) | tulband (cake) is geen kaneel |
| lidl | 1 tl kaneel | Cronuts kaneel (voor 1,99, €1,99) | cronuts zijn geen kaneel |
| plus | 1 tl kaneel | Verkade Nizza kaneel (2 voor 2.99, €1,50) | Nizza kaneel is een koek, geen kaneel |
| ah | 1 tl oregano | AH Verse pureersoep tomaat oregano (2 voor 7.00, €3,50) | soep, geen oregano |
| poiesz | 1 bakje verse basilicum | Kaasblokjes tomaat-basilicum (3 voor 6.00, €2,00) | kaasblokjes tomaat-basilicum zijn geen verse basilicum |
| hoogvliet | peper | Rosbief naturel of peper (voor 2,99, €2,99) | rosbief is geen peper |
| aldi | peper | Gourmet Pittige pepers (50% korting € 3,00, €3,49) | pittige pepers (groente) zijn geen zwarte peper |
| dekamarkt | 1 l appelsap | Sinaasappelsap (voor 3,89, €3,89) | sinaasappelsap is geen appelsap |
| jumbo | 1 l appelsap | Jumbo Vers Geperste Sinaasappelsap 1 L (1+1 gratis, €1,98) | sinaasappelsap bij appelsap |
| plus | 1 l appelsap | Appelsientje Sinaasappelsap (2 voor 3.99, €2,00) | sinaasappelsap bij appelsap |
| poiesz | 1 l appelsap | Sinaasappelsap (1+1 gratis, €1,34) | sinaasappelsap bij appelsap |
| aldi | 1 l appelsap | Rio d'Oro sinaasappelsap (voor 1,99, €1,99) | sinaasappelsap bij appelsap |
| hoogvliet | 1,5 l cola | Bacardi Bacardi & Cola (voor 2,61, €2,61) | Bacardi-cola is alcohol |
| lidl | 1,5 l cola | Bacardi Coca-Cola (-25%, €2,02) | Bacardi-cola is alcohol |
| plus | 1,5 l cola | Malibu Cola (voor 1,72, €1,72) | Malibu Cola is een alcoholische mix |
| jumbo | 6 flessen water | Healthy People Hydrating Kokos Water 1 L (voor 1,99, €1,99) | kokoswater is geen flessenwater |
| poiesz | 6 flessen water | Rivella, 7-UP, Royal Club of Sourcy vitamin water (1+1 GRATIS, €1,20) | frisdrank (Rivella/7-UP) is geen water |
| lidl | 1 pak koffie | Feest bij de koffie (voor 12,00, €12,00) | feestgebak bij de koffie is geen koffie |
| dirk | 1 pak toiletpapier | Page vochtig toiletpapier (54% KORTING, €0,99) | vochtig toiletpapier is ander product |
| hoogvliet | 1 pak toiletpapier | Edet vochtig toiletpapier (voor 1,19, €1,19) | vochtig toiletpapier is geen toiletpapier |

### Productkeuzes (292)

| winkel | regel | gekozen | reden |
|---|---|---|---|
| jumbo | 1 ui | Jumbo Jus Ui 18 g 18 g €0,39 | Jumbo Jus Ui 18 g 18 g past niet bij '1 ui' |
| poiesz | 1 bloemkool | Verspakket ovenschotel bloemkool 1040 gram €5,50 | Verspakket ovenschotel bloemkool 1040 gram past niet bij '1 bloemkool' |
| ah | 2 rode paprika | AH Gegrilde rode paprika 295 g €2,25 | AH Gegrilde rode paprika 295 g past niet bij '2 rode paprika' |
| dekamarkt | 2 rode paprika | Paolo Rode paprika geroosterd 450 g €3,89 | Paolo Rode paprika geroosterd 450 g past niet bij '2 rode paprika' |
| dirk | 2 rode paprika | 1 de Beste Chips paprika 250 g €0,74 | 1 de Beste Chips paprika 250 g past niet bij '2 rode paprika' |
| plus | 2 rode paprika | PLUS Geroosterde rode paprika 295 g €2,25 | PLUS Geroosterde rode paprika 295 g past niet bij '2 rode paprika' |
| spar | 2 rode paprika | Baktat gegrilde rode paprika 650 gram €3,99 | Baktat gegrilde rode paprika 650 gram past niet bij '2 rode paprika' |
| vomar | 2 rode paprika | Epixs ribbelchips paprika €1,59 | Epixs ribbelchips paprika past niet bij '2 rode paprika' |
| dirk | 1 groene paprika | Zonnatura Groentespread paprika 135 g €2,95 | Zonnatura Groentespread paprika 135 g past niet bij '1 groene paprika' |
| spar | 1 groene paprika | Zonnatura groentespread paprika 135 gram €3,59 | Zonnatura groentespread paprika 135 gram past niet bij '1 groene paprika' |
| aldi | 1 groene paprika | Paprika- of naturelchips 50 g €0,50 | Paprika- of naturelchips 50 g past niet bij '1 groene paprika' |
| poiesz | 4 tomaten | Unox Soep Tomaten 300 milliliter €2,24 | Unox Soep Tomaten 300 milliliter past niet bij '4 tomaten' |
| jumbo | 250 g cherrytomaten | Heinz Pastasaus Zongerijpte Cherrytomaten & Basilicum 490g €3,79 | Heinz Pastasaus Zongerijpte Cherrytomaten & Basilicum 490g past niet bij '250 g cherrytomaten' |
| poiesz | 250 g cherrytomaten | Unox Soep Tomaten 300 milliliter €2,24 | Unox Soep Tomaten 300 milliliter past niet bij '250 g cherrytomaten' |
| poiesz | 250 g champignons | Unox Soep Champignon 800 milliliter €4,15 | Unox Soep Champignon 800 milliliter past niet bij '250 g champignons' |
| poiesz | 250 g kastanjechampignons | Unox Soep Champignon 800 milliliter €4,15 | Unox Soep Champignon 800 milliliter past niet bij '250 g kastanjechampignons' |
| vomar | 250 g kastanjechampignons | Cupasoup champignon €1,79 | Cupasoup champignon past niet bij '250 g kastanjechampignons' |
| ah | 1 bosje lente-uitjes | AH Gebakken uitjes 150 g €1,19 | AH Gebakken uitjes 150 g past niet bij '1 bosje lente-uitjes' |
| dekamarkt | 1 bosje lente-uitjes | G'woon Amsterdamse uitjes 320 g €0,64 | G'woon Amsterdamse uitjes 320 g past niet bij '1 bosje lente-uitjes' |
| dirk | 1 bosje lente-uitjes | 1 de Beste Amsterdamse uitjes 320 g €0,64 | 1 de Beste Amsterdamse uitjes 320 g past niet bij '1 bosje lente-uitjes' |
| hoogvliet | 1 bosje lente-uitjes | G'woon Amsterdamse uitjes 320 g €0,66 | G'woon Amsterdamse uitjes 320 gram past niet bij '1 bosje lente-uitjes' |
| jumbo | 1 bosje lente-uitjes | Jumbo Gebakken Uitjes 150 g 150 g €1,55 | Jumbo Gebakken Uitjes 150 g 150 g past niet bij '1 bosje lente-uitjes' |
| lidl | 1 bosje lente-uitjes | Gehaktmix met uitjes €0,69 | Gehaktmix met uitjes past niet bij '1 bosje lente-uitjes' |
| plus | 1 bosje lente-uitjes | PLUS Gebakken uitjes 150 g €1,49 | PLUS Gebakken uitjes 150 g past niet bij '1 bosje lente-uitjes' |
| poiesz | 1 bosje lente-uitjes | g'woon Amsterdamse Uitjes 370 milliliter €0,81 | g'woon Amsterdamse Uitjes 370 milliliter past niet bij '1 bosje lente-uitjes' |
| spar | 1 bosje lente-uitjes | g'woon Amsterdamse uitjes 320 gram €0,95 | g'woon Amsterdamse uitjes 320 gram past niet bij '1 bosje lente-uitjes' |
| vomar | 1 bosje lente-uitjes | Maggi jus met uitjes 21,4gr 21.4gr €0,79 | Maggi jus met uitjes 21,4gr 21.4gr past niet bij '1 bosje lente-uitjes' |
| aldi | 1 bosje lente-uitjes | Gebakken uitjes 280 g €2,89 | Gebakken uitjes 280 g past niet bij '1 bosje lente-uitjes' |
| dekamarkt | 150 g peultjes | Krieltjes 500 g €0,99 | Krieltjes 500 g past niet bij '150 g peultjes' |
| dirk | 150 g peultjes | 1 de Beste Krieltjes 500 g €0,99 | 1 de Beste Krieltjes 500 g past niet bij '150 g peultjes' |
| hoogvliet | 150 g peultjes | Krieltjes 500 g €1,09 | Krieltjes 500 gram past niet bij '150 g peultjes' |
| jumbo | 150 g peultjes | Jumbo Krieltjes 200 g 200 g €0,69 | Jumbo Krieltjes 200 g 200 g past niet bij '150 g peultjes' |
| lidl | 150 g peultjes | Kapperappeltjes 350 g €0,99 | Kapperappeltjes 350 g past niet bij '150 g peultjes' |
| poiesz | 150 g peultjes | Mini Krieltjes 200 gram €0,80 | Mini Krieltjes 200 gram past niet bij '150 g peultjes' |
| spar | 150 g peultjes | krieltjes 500 gram €1,25 | krieltjes 500 gram past niet bij '150 g peultjes' |
| aldi | 150 g peultjes | Krieltjes 500 g €0,99 | Krieltjes 500 g past niet bij '150 g peultjes' |
| plus | 1 rode peper | PLUS Witte peper 60 g €0,89 | PLUS Witte peper 60 g past niet bij '1 rode peper' |
| poiesz | 1 rode peper | Partjes peper - zeezout 450 gram €2,50 | Partjes peper - zeezout 450 gram past niet bij '1 rode peper' |
| aldi | 1 rode peper | Zwarte peper 50 g €0,88 | Zwarte peper 50 g past niet bij '1 rode peper' |
| jumbo | 1 stukje gember | Jumbo Kruidenthee Gember 15 x 2,5 g 15 x 2.5 g €1,19 | Jumbo Kruidenthee Gember 15 x 2,5 g 15 x 2.5 g past niet bij '1 stukje gember' |
| lidl | 1 stukje gember | Gember gemalen €0,99 | gemalen gember bij een stukje verse gember |
| poiesz | 1 stukje gember | Aardbei-Gember Shot 125 milliliter €1,29 | Aardbei-Gember Shot 125 milliliter past niet bij '1 stukje gember' |
| vomar | 1 bosje koriander | Aard anders knoflook 390gr 390gr €3,49 | Aard anders knoflook 390gr 390gr past niet bij '1 bosje koriander' |
| vomar | 1 zak spitskool | Thm houtskool 3kg 3kg €3,45 | Thm houtskool 3kg 3kg past niet bij '1 zak spitskool' |
| poiesz | 1 rodekool | Iglo Rode Kool met Appeltjes 450 gram €2,22 | Iglo Rode Kool met Appeltjes 450 gram past niet bij '1 rodekool' |
| poiesz | 2 bieten | Ambachtelijk Sap Bio Rode Biet 750 milliliter €3,59 | Ambachtelijk Sap Bio Rode Biet 750 milliliter past niet bij '2 bieten' |
| vomar | 2 bieten | Aviko oma's smulfrieten 750gr 750gr €2,75 | Aviko oma's smulfrieten 750gr 750gr past niet bij '2 bieten' |
| dekamarkt | 1 kg sinaasappel | Wicky Sinaasappel 6x20 cl 1.2 liter €2,25 | Wicky Sinaasappel 6x20 cl 1.2 liter past niet bij '1 kg sinaasappel' |
| dirk | 1 kg sinaasappel | 1 de Beste Limonadesiroop sinaasappel 1 liter €1,65 | 1 de Beste Limonadesiroop sinaasappel 1 liter past niet bij '1 kg sinaasappel' |
| jumbo | 1 kg sinaasappel | 1FRUIT Sinaasappel 200ml 200 ml €0,99 | 1FRUIT Sinaasappel 200ml 200 ml past niet bij '1 kg sinaasappel' |
| lidl | 1 kg sinaasappel | Sinaasappel 2L 2 l €2,59 | Sinaasappel 2L 2 l past niet bij '1 kg sinaasappel' |
| poiesz | 1 kg sinaasappel | Appelsientje Fruitdrink Sinaasappel 1 liter €2,59 | Appelsientje Fruitdrink Sinaasappel 1 liter past niet bij '1 kg sinaasappel' |
| vomar | 2 citroenen | G'woon allesreiniger citroen €0,69 | G'woon allesreiniger citroen past niet bij '2 citroenen' |
| plus | 1 limoen | Bacardi Limón 700 ml €18,99 | Bacardi Limón 700 ml past niet bij '1 limoen' |
| poiesz | 1 limoen | Optimel Drinkyoghurt limoen 0% vet 1000 milliliter €2,19 | Optimel Drinkyoghurt limoen 0% vet 1000 milliliter past niet bij '1 limoen' |
| spar | 1 limoen | Bacardi limon & lemonade blik 250 milliliter €2,85 | Bacardi limon & lemonade blik 250 milliliter past niet bij '1 limoen' |
| vomar | 1 limoen | Optimel drink limoen 1l 1l €2,15 | Optimel drink limoen 1l 1l past niet bij '1 limoen' |
| jumbo | 500 g aardbeien | Jumbo Aardbei Waterijsjes 12 Stuks 12 x 50 g €1,69 | waterijsjes zijn geen aardbeien |
| vomar | 125 g blauwe bessen | Fruti vr.wijn framb.bessen  1l 1l €3,85 | Fruti vr.wijn framb.bessen  1l 1l past niet bij '125 g blauwe bessen' |
| poiesz | 1 ananas | Ananas-Meloen-Mangosap 500 milliliter €2,79 | Ananas-Meloen-Mangosap 500 milliliter past niet bij '1 ananas' |
| hoogvliet | 2 peren | G'woon Fruitijsjes peren 12 st €1,45 | G'woon Fruitijsjes peren 12 stuks past niet bij '2 peren' |
| plus | 2 peren | PLUS Peren ijsjes 12 st €1,59 | PLUS Peren ijsjes 12 st past niet bij '2 peren' |
| poiesz | 2 peren | g'woon Peren Fruitijsjes 600 gram €1,58 | g'woon Peren Fruitijsjes 600 gram past niet bij '2 peren' |
| vomar | 1 granaatappel | Morgana appelen los €2,79 | Morgana appelen los past niet bij '1 granaatappel' |
| vomar | 1 meloen | Red bull watermelon 250ml st. 250ml €1,65 | Red bull watermelon 250ml st. 250ml past niet bij '1 meloen' |
| vomar | 500 g kipfilet | Slagers filet americain uien €2,99 | Slagers filet americain uien past niet bij '500 g kipfilet' |
| poiesz | 400 g kipdijfilet | Kalkoenfilet 100 gram €2,69 | Kalkoenfilet 100 gram past niet bij '400 g kipdijfilet' |
| vomar | 400 g kipdijfilet | Slagers filet americain uien €2,99 | Slagers filet americain uien past niet bij '400 g kipdijfilet' |
| hoogvliet | 4 kippendijen | Peijnenburg Parelkandij 4 st €2,26 | Peijnenburg Parelkandij 4 st past niet bij '4 kippendijen' |
| plus | 4 kippendijen | Peijnenburg Ontbijtkoekrepen Parelkandij 162 g €2,75 | Peijnenburg Ontbijtkoekrepen Parelkandij 162 g past niet bij '4 kippendijen' |
| vomar | 4 kippendijen | Peijnenburg parelkandij 348gr 348gr €2,09 | Peijnenburg parelkandij 348gr 348gr past niet bij '4 kippendijen' |
| aldi | 4 kippendijen | Luxe ontbijtkoek parelkandij 465 g €1,79 | Luxe ontbijtkoek parelkandij 465 g past niet bij '4 kippendijen' |
| lidl | 300 g kipreepjes | Vega kipreepjes €3,19 | Vega kipreepjes past niet bij '300 g kipreepjes' |
| poiesz | 300 g kipreepjes | Aviko Maaltijdpannetje Roerbak Runderreepjes zak 450 gram €4,49 | Aviko Maaltijdpannetje Roerbak Runderreepjes zak 450 gram past niet bij '300 g kipreepjes' |
| dirk | 1 hele kip | 1 de Beste Bouillonblokjes kip 12 stuks 120 g €0,54 | 1 de Beste Bouillonblokjes kip 12 stuks 120 g past niet bij '1 hele kip' |
| poiesz | 1 hele kip | Unox Soep Kip 300 milliliter €2,24 | Unox Soep Kip 300 milliliter past niet bij '1 hele kip' |
| aldi | 1 hele kip | Bouillonblokjes kip 120 g €0,54 | Bouillonblokjes kip 120 g past niet bij '1 hele kip' |
| poiesz | 500 g rundergehakt | Italiaans Gehakt 500 gram €5,50 | Italiaans Gehakt 500 gram past niet bij '500 g rundergehakt' |
| poiesz | 4 hamburgers | Oliehoorn Hamburgersaus 270 milliliter €2,82 | Oliehoorn Hamburgersaus 270 milliliter past niet bij '4 hamburgers' |
| ah | 2 biefstukken | Statesman Tonijn stukken in water 160 g €1,35 | Statesman Tonijn stukken in water 160 g past niet bij '2 biefstukken' |
| dekamarkt | 2 biefstukken | G'woon Appelcompote met stukken 570 g €1,29 | G'woon Appelcompote met stukken 570 g past niet bij '2 biefstukken' |
| dirk | 2 biefstukken | Belsun Ananas stukken 850 ml €1,79 | ananasstukken zijn geen biefstuk |
| jumbo | 2 biefstukken | KoRo Gevriesdroogde Mangostukken 30g €3,99 | KoRo Gevriesdroogde Mangostukken 30g past niet bij '2 biefstukken' |
| lidl | 2 biefstukken | Ananasstukken 567 g €1,99 | Ananasstukken 567 g past niet bij '2 biefstukken' |
| spar | 2 biefstukken | Vos Banket Spritsstukken Roomboter 300 gram €4,95 | Vos Banket Spritsstukken Roomboter 300 gram past niet bij '2 biefstukken' |
| dirk | 500 g runderlappen | Vleeschmeesters Varkenslappen mager 5 st. 875 g €9,49 | Vleeschmeesters Varkenslappen mager 5 st. 875 g past niet bij '500 g runderlappen' |
| hoogvliet | 500 g runderlappen | Appelflappen €1,90 | Appelflappen past niet bij '500 g runderlappen' |
| poiesz | 500 g runderlappen | Appelflappen 4 stuk €3,56 | Appelflappen 4 stuk past niet bij '500 g runderlappen' |
| spar | 500 g runderlappen | Spar hamlappen 2 stuks 300 gram €3,39 | Spar hamlappen 2 stuks 300 gram past niet bij '500 g runderlappen' |
| ah | 4 speklappen | AH Kersenflappen met room 4 stuks €4,49 | AH Kersenflappen met room 4 stuks past niet bij '4 speklappen' |
| dirk | 4 speklappen | Vleeschmeesters Varkenslappen mager 5 st. 875 g €9,49 | Vleeschmeesters Varkenslappen mager 5 st. 875 g past niet bij '4 speklappen' |
| poiesz | 4 speklappen | Appelflappen 4 stuk €3,56 | Appelflappen 4 stuk past niet bij '4 speklappen' |
| vomar | 4 speklappen | Csw ierse runderlappen 3st €10,19 | Csw ierse runderlappen 3st past niet bij '4 speklappen' |
| ah | 200 g spekjes | AH Terra Plantaardige spekjes 140 g €1,89 | AH Terra Plantaardige spekjes 140 g past niet bij '200 g spekjes' |
| jumbo | 200 g spekjes | Vivera Plantaardige Spekjes 175 g 175 g €3,99 | plantaardige spekjes bij spekjes |
| plus | 200 g spekjes | PLUS Plantaardige spekjes 160 g €1,69 | PLUS Plantaardige spekjes 160 g past niet bij '200 g spekjes' |
| poiesz | 200 g spekjes | Aviko Aardappelspecialiteit Lachebekjes 450 gram €2,96 | Aviko Aardappelspecialiteit Lachebekjes 450 gram past niet bij '200 g spekjes' |
| poiesz | 2 braadworsten | Boterhamworst 100 gram €1,59 | boterhamworst is geen braadworst |
| vomar | 2 braadworsten | Unox geld. rookworst 285gr 285gr €3,69 | Unox geld. rookworst 285gr 285gr past niet bij '2 braadworsten' |
| vomar | 8 knakworsten | Unox magnetron rookworst 100gr 100gr €1,89 | Unox magnetron rookworst 100gr 100gr past niet bij '8 knakworsten' |
| vomar | 200 g gerookte zalm | Ovenschotel zalm  300gr 300gr €7,99 | Ovenschotel zalm  300gr 300gr past niet bij '200 g gerookte zalm' |
| poiesz | 2 zalmfilets | Gerookte Atlantische Zalmfilet 200 gram €6,49 | Gerookte Atlantische Zalmfilet 200 gram past niet bij '2 zalmfilets' |
| spar | 2 zalmfilets | gerookte zalmfilet Atlantisch 200 gram €6,59 | gerookte zalmfilet Atlantisch 200 gram past niet bij '2 zalmfilets' |
| vomar | 2 zalmfilets | Slagers filet americain uien €2,99 | Slagers filet americain uien past niet bij '2 zalmfilets' |
| aldi | 300 g garnalen | Garnalen-, serranoham- of kaaskroketjes 6 stuks. 240 g €3,49 | Garnalen-, serranoham- of kaaskroketjes 6 stuks. 240 g past niet bij '300 g garnalen' |
| dirk | 2 blikjes tonijn | Salade tonijn 300 g €1,48 | Salade tonijn 300 g past niet bij '2 blikjes tonijn' |
| vomar | 200 g kibbeling | Elvive cremespoeling color €3,29 | Elvive cremespoeling color past niet bij '200 g kibbeling' |
| vomar | 4 visstick | Organix veggie sticks 15gr bio 15gr €1,09 | Organix veggie sticks 15gr bio 15gr past niet bij '4 visstick' |
| jumbo | 200 g gerookte makreel | Minerva Makreel Pate 75 g 75 g €2,49 | Minerva Makreel Pate 75 g 75 g past niet bij '200 g gerookte makreel' |
| ah | 300 g shoarmavlees | AH Rundersoepvlees ca. 315 g €7,69 | AH Rundersoepvlees ca. 315 g past niet bij '300 g shoarmavlees' |
| dekamarkt | 300 g shoarmavlees | Stoofpotje varkensvlees 300 g €3,19 | Stoofpotje varkensvlees 300 g past niet bij '300 g shoarmavlees' |
| dirk | 300 g shoarmavlees | Vleeschmeesters Draadjesvlees 300 g €5,99 | Vleeschmeesters Draadjesvlees 300 g past niet bij '300 g shoarmavlees' |
| jumbo | 300 g shoarmavlees | Jumbo Runderrookvlees 100 g 100 g €2,69 | Jumbo Runderrookvlees 100 g 100 g past niet bij '300 g shoarmavlees' |
| lidl | 300 g shoarmavlees | Runderrookvlees €3,49 | Runderrookvlees past niet bij '300 g shoarmavlees' |
| poiesz | 300 g shoarmavlees | Appelsientje Sinaasappel Extra Vruchtvlees 1 liter €3,11 | Appelsientje Sinaasappel Extra Vruchtvlees 1 liter past niet bij '300 g shoarmavlees' |
| spar | 300 g shoarmavlees | g'woon slaatje rundvlees 150 gram €0,79 | rundvleessalade bij shoarmavlees |
| vomar | 300 g shoarmavlees | Sum&sam boemboe rendang vlees €0,98 | Sum&sam boemboe rendang vlees past niet bij '300 g shoarmavlees' |
| aldi | 300 g shoarmavlees | Varkenstoofvlees 680 g €4,79 | Varkenstoofvlees 680 g past niet bij '300 g shoarmavlees' |
| ah | 150 g plakjes ham | AH Smeerkaas ham 15+ 200 g €1,39 | AH Smeerkaas ham 15+ 200 g past niet bij '150 g plakjes ham' |
| lidl | 150 g plakjes ham | Ham-kaashoorntje €0,99 | Ham-kaashoorntje past niet bij '150 g plakjes ham' |
| plus | 150 g plakjes ham | PLUS Ham-kaascroissant 1 st €0,99 | PLUS Ham-kaascroissant 1 st past niet bij '150 g plakjes ham' |
| aldi | 150 g plakjes ham | Ham-kaas knabbels 150 g €0,85 | Ham-kaas knabbels 150 g past niet bij '150 g plakjes ham' |
| spar | 2 vegaburgers | Hamburger 12 stuks €2,69 | Hamburger 12 stuks past niet bij '2 vegaburgers' |
| plus | 200 g vegetarische kipstukjes | PLUS Boerentrots Kipstukjes 300 g €3,99 | PLUS Boerentrots Kipstukjes 300 g past niet bij '200 g vegetarische kipstukjes' |
| poiesz | 1 blik kikkererwten | Unox Soep Erwt 300 milliliter €2,24 | Unox Soep Erwt 300 milliliter past niet bij '1 blik kikkererwten' |
| vomar | 1 blik kikkererwten | Unox erwten soep  800ml 800ml €2,99 | Unox erwten soep  800ml 800ml past niet bij '1 blik kikkererwten' |
| poiesz | 1 blik kidneybonen | Ella's Kitchen Kipkerrie met sperziebonen en kokos 10m+ 190 gram €3,09 | babyvoeding is geen kidneybonen |
| poiesz | 1 blik zwarte bonen | Ella's Kitchen Kipkerrie met sperziebonen en kokos 10m+ 190 gram €3,09 | babyvoeding is geen zwarte bonen |
| vomar | 1 blik zwarte bonen | Unox bruine bonensoep 800ml 800ml €3,95 | Unox bruine bonensoep 800ml 800ml past niet bij '1 blik zwarte bonen' |
| poiesz | 1 blik bruine bonen | Unox Stevige Bruine bonensoep 800 milliliter €4,52 | Unox Stevige Bruine bonensoep 800 milliliter past niet bij '1 blik bruine bonen' |
| vomar | 1 blik bruine bonen | Unox bruine bonensoep 800ml 800ml €3,95 | Unox bruine bonensoep 800ml 800ml past niet bij '1 blik bruine bonen' |
| poiesz | 1 blik witte bonen | Ella's Kitchen Kipkerrie met sperziebonen en kokos 10m+ 190 gram €3,09 | babyvoeding is geen witte bonen |
| vomar | 1 blik witte bonen | Unox bruine bonensoep 800ml 800ml €3,95 | Unox bruine bonensoep 800ml 800ml past niet bij '1 blik witte bonen' |
| ah | 200 g zure room | AH Kersenflappen met room 4 stuks €4,49 | AH Kersenflappen met room 4 stuks past niet bij '200 g zure room' |
| poiesz | 200 g zure room | Alpro Cuisine Variatie op Room 0.25 liter €1,98 | Alpro Cuisine Variatie op Room 0.25 liter past niet bij '200 g zure room' |
| vomar | 200 g zure room | Almhof roomyogh aardbei 500gr 500gr €2,39 | Almhof roomyogh aardbei 500gr 500gr past niet bij '200 g zure room' |
| aldi | 200 g zure room | Room saus 129 g €1,49 | Room saus 129 g past niet bij '200 g zure room' |
| vomar | 500 g Griekse yoghurt | Elinas griekse yoghurt aardbei €1,99 | Elinas griekse yoghurt aardbei past niet bij '500 g Griekse yoghurt' |
| vomar | 1 l magere yoghurt | Optimel yoghurt vanille 1l 1l €1,95 | Optimel yoghurt vanille 1l 1l past niet bij '1 l magere yoghurt' |
| poiesz | 250 g margarine | Odorex Marine Fresh 50 milliliter €4,57 | Odorex Marine Fresh 50 milliliter past niet bij '250 g margarine' |
| vomar | 250 g margarine | Odorex deoroller marine 50ml 50ml €2,65 | Odorex deoroller marine 50ml 50ml past niet bij '250 g margarine' |
| vomar | 6 eieren | Sum&sam chinese eiermie 250. €1,55 | Sum&sam chinese eiermie 250. past niet bij '6 eieren' |
| vomar | 10 eieren | Sum&sam chinese eiermie 250. €1,55 | Sum&sam chinese eiermie 250. past niet bij '10 eieren' |
| vomar | 400 g jong belegen kaas | Aardappelgratin kaas 500gr. 500gr €2,39 | Aardappelgratin kaas 500gr. 500gr past niet bij '400 g jong belegen kaas' |
| ah | 100 g Parmezaanse kaas | AH Truffelsalami met Parmezaanse kaas 60 g €3,29 | AH Truffelsalami met Parmezaanse kaas 60 g past niet bij '100 g Parmezaanse kaas' |
| dekamarkt | 100 g Parmezaanse kaas | Zuivelmeester Kaas 30+ geraspt 200 g €2,19 | Zuivelmeester Kaas 30+ geraspt 200 g past niet bij '100 g Parmezaanse kaas' |
| dirk | 100 g Parmezaanse kaas | 1 de Beste Crackers kaas 200 g €1,65 | 1 de Beste Crackers kaas 200 g past niet bij '100 g Parmezaanse kaas' |
| hoogvliet | 100 g Parmezaanse kaas | Daily Chef Pasta parmezaanse kaas en truffel 250 g €3,08 | Daily Chef Pasta parmezaanse kaas en truffel 250 g past niet bij '100 g Parmezaanse kaas' |
| poiesz | 100 g Parmezaanse kaas | Eru Cheddar 150 gram €2,00 | Eru Cheddar 150 gram past niet bij '100 g Parmezaanse kaas' |
| vomar | 100 g Parmezaanse kaas | Aardappelgratin kaas 500gr. 500gr €2,39 | Aardappelgratin kaas 500gr. 500gr past niet bij '100 g Parmezaanse kaas' |
| aldi | 100 g Parmezaanse kaas | Truffelsalami met Parmezaanse kaas 70 g €2,99 | Truffelsalami met Parmezaanse kaas 70 g past niet bij '100 g Parmezaanse kaas' |
| dekamarkt | 100 g blauwe kaas | Zuivelmeester Kaas 30+ geraspt 200 g €2,19 | Zuivelmeester Kaas 30+ geraspt 200 g past niet bij '100 g blauwe kaas' |
| dirk | 100 g blauwe kaas | 1 de Beste Crackers kaas 200 g €1,65 | 1 de Beste Crackers kaas 200 g past niet bij '100 g blauwe kaas' |
| hoogvliet | 100 g blauwe kaas | Zuivelmeester Belegen stuk 940 g €8,66 | Zuivelmeester Belegen stuk 940 gram past niet bij '100 g blauwe kaas' |
| plus | 100 g blauwe kaas | PLUS Cheddar 125 g €2,69 | PLUS Cheddar 125 g past niet bij '100 g blauwe kaas' |
| poiesz | 100 g blauwe kaas | Eru Cheddar 150 gram €2,00 | Eru Cheddar 150 gram past niet bij '100 g blauwe kaas' |
| vomar | 100 g blauwe kaas | Aardappelgratin kaas 500gr. 500gr €2,39 | Aardappelgratin kaas 500gr. 500gr past niet bij '100 g blauwe kaas' |
| poiesz | 1 volkorenbrood | Noordertrots Cranberry suikerbrood 1 stuk €2,50 | cranberry suikerbrood is geen volkorenbrood |
| dekamarkt | 6 krentenbollen | Vetbollen 6 stuks stuk €0,99 | Vetbollen 6 stuks stuk past niet bij '6 krentenbollen' |
| poiesz | 6 krentenbollen | Koopmans mix voor oliebollen 500 gram €1,89 | oliebollenmix bij krentenbollen |
| dirk | 4 pitabroodjes | 1 de Beste Saucijzenbroodjes 4 stuks 280 g €1,47 | 1 de Beste Saucijzenbroodjes 4 stuks 280 g past niet bij '4 pitabroodjes' |
| poiesz | 4 pitabroodjes | Italiaanse bol afbakbroodjes 5 stuk €2,00 | Italiaanse bol afbakbroodjes 5 stuk past niet bij '4 pitabroodjes' |
| vomar | 4 pitabroodjes | Vomar kaiserbroodjes 10 st. €1,95 | Vomar kaiserbroodjes 10 st. past niet bij '4 pitabroodjes' |
| ah | 2 stokbroden | AH Knäckebröd goudbruin 375 g €1,25 | AH Knäckebröd goudbruin 375 g past niet bij '2 stokbroden' |
| dekamarkt | 2 stokbroden | Fjord Knäckebröd volkoren 250 g €0,99 | Fjord Knäckebröd volkoren 250 g past niet bij '2 stokbroden' |
| dirk | 2 stokbroden | 1 de Beste Knäckebröd sesam 375 g €1,15 | 1 de Beste Knäckebröd sesam 375 g past niet bij '2 stokbroden' |
| hoogvliet | 2 stokbroden | Wasa knäckebröd €1,98 | Wasa knäckebröd past niet bij '2 stokbroden' |
| jumbo | 2 stokbroden | Jumbo Knäckebröd Sesam 5 x 5 Stuks 375 g €1,19 | Jumbo Knäckebröd Sesam 5 x 5 Stuks 375 g past niet bij '2 stokbroden' |
| plus | 2 stokbroden | PLUS Knackebrod Volkoren 375 g €1,15 | PLUS Knackebrod Volkoren 375 g past niet bij '2 stokbroden' |
| spar | 2 stokbroden | Fjord Knackerbrod Volkoren 250 gram €1,19 | Fjord Knackerbrod Volkoren 250 gram past niet bij '2 stokbroden' |
| aldi | 2 stokbroden | Knäckebröd sesam inhoud: 25 stuks. 375 g €1,15 | Knäckebröd sesam inhoud: 25 stuks. 375 g past niet bij '2 stokbroden' |
| aldi | 1 pot jam | Gran reserva of jamón serrano 80-100 g €2,49 | Gran reserva of jamón serrano 80-100 g past niet bij '1 pot jam' |
| jumbo | 1 pot honing | Jumbo Honing Pomelo €1,99 | Jumbo Honing Pomelo past niet bij '1 pot honing' |
| poiesz | 1 pot honing | Elephant Pretzel honing-mosterd 70 gram €2,03 | Elephant Pretzel honing-mosterd 70 gram past niet bij '1 pot honing' |
| vomar | 1 pot honing | Elinas griekse yoghurt honing €1,99 | Elinas griekse yoghurt honing past niet bij '1 pot honing' |
| hoogvliet | 1 pak muesli | Melkan Bifidusyoghurt muesli 530 g €1,89 | Melkan Bifidusyoghurt muesli 530 g past niet bij '1 pak muesli' |
| poiesz | 1 pak muesli | Activia Yoghurt Muesli 500 gram €3,09 | Activia Yoghurt Muesli 500 gram past niet bij '1 pak muesli' |
| spar | 1 pak muesli | Activia yoghurt muesli 4 stuks €3,39 | Activia yoghurt muesli 4 stuks past niet bij '1 pak muesli' |
| poiesz | 1 pak crackers | Snickers Gold ice cream caramel 204 gram €4,49 | Snickers Gold ice cream caramel 204 gram past niet bij '1 pak crackers' |
| poiesz | 500 g spaghetti | Golden Fresh Spaghetti Bolognese 1000 gram €4,99 | Golden Fresh Spaghetti Bolognese 1000 gram past niet bij '500 g spaghetti' |
| aldi | 300 g risottorijst | Zilvervliesrijst 1 kg €0,94 | Zilvervliesrijst 1 kg past niet bij '300 g risottorijst' |
| poiesz | 250 g mie | HG Mierenlokdoos voor binnen en / of buiten 2 stuks €8,64 | HG Mierenlokdoos voor binnen en / of buiten 2 stuks past niet bij '250 g mie' |
| poiesz | 250 g noedels | Yum Yum Instant Noedels Garnalen 60 gram €0,68 | Yum Yum Instant Noedels Garnalen 60 gram past niet bij '250 g noedels' |
| dekamarkt | 1 pak tacoschelpen | Jos Poell Suikerschelpen 6 stuks €2,45 | Jos Poell Suikerschelpen 6 stuks past niet bij '1 pak tacoschelpen' |
| ah | 1 zakje tacokruiden | AH Paneermeel kruiden 150 g €0,79 | AH Paneermeel kruiden 150 g past niet bij '1 zakje tacokruiden' |
| dekamarkt | 1 zakje tacokruiden | Silvo Patatkruiden 83 g €2,79 | Silvo Patatkruiden 83 g past niet bij '1 zakje tacokruiden' |
| dirk | 1 zakje tacokruiden | 1 de Beste Paneermeel kruiden 150 g €0,72 | 1 de Beste Paneermeel kruiden 150 g past niet bij '1 zakje tacokruiden' |
| hoogvliet | 1 zakje tacokruiden | Paturain Kruiden 90 g €1,92 | Paturain Kruiden 90 gram past niet bij '1 zakje tacokruiden' |
| jumbo | 1 zakje tacokruiden | Jumbo Kruiden Soepcroutons 75 g 75 g €0,79 | Jumbo Kruiden Soepcroutons 75 g 75 g past niet bij '1 zakje tacokruiden' |
| lidl | 1 zakje tacokruiden | Kerriekruiden 45 g €0,53 | Kerriekruiden 45 g past niet bij '1 zakje tacokruiden' |
| plus | 1 zakje tacokruiden | PLUS Kruiden paneermeel 150 g €0,89 | PLUS Kruiden paneermeel 150 g past niet bij '1 zakje tacokruiden' |
| poiesz | 1 zakje tacokruiden | Kaptein Smeerkaas Tuinkruiden 20+ 100 gram €1,29 | Kaptein Smeerkaas Tuinkruiden 20+ 100 gram past niet bij '1 zakje tacokruiden' |
| spar | 1 zakje tacokruiden | Verstegen inmaakkruiden 5 gram €1,99 | Verstegen inmaakkruiden 5 gram past niet bij '1 zakje tacokruiden' |
| aldi | 1 zakje tacokruiden | Verse kruiden 20-40 g €0,79 | verse kruiden bij tacokruiden |
| ah | 1 zakje nasikruiden | AH Pangasiusfilet tuinkruiden ca. 310 g €5,49 | AH Pangasiusfilet tuinkruiden ca. 310 g past niet bij '1 zakje nasikruiden' |
| dekamarkt | 1 zakje nasikruiden | Silvo Eikruiden 62 g €2,79 | Silvo Eikruiden 62 g past niet bij '1 zakje nasikruiden' |
| dirk | 1 zakje nasikruiden | Pangasiusfilet tuinkruiden 2 st. 300 g €5,25 | Pangasiusfilet tuinkruiden 2 st. 300 g past niet bij '1 zakje nasikruiden' |
| hoogvliet | 1 zakje nasikruiden | Paturain Kruiden 90 g €1,92 | Paturain Kruiden 90 gram past niet bij '1 zakje nasikruiden' |
| lidl | 1 zakje nasikruiden | Kerriekruiden 45 g €0,53 | Kerriekruiden 45 g past niet bij '1 zakje nasikruiden' |
| poiesz | 1 zakje nasikruiden | Kaptein Smeerkaas Tuinkruiden 20+ 100 gram €1,29 | Kaptein Smeerkaas Tuinkruiden 20+ 100 gram past niet bij '1 zakje nasikruiden' |
| spar | 1 zakje nasikruiden | Verstegen inmaakkruiden 5 gram €1,99 | Verstegen inmaakkruiden 5 gram past niet bij '1 zakje nasikruiden' |
| aldi | 1 zakje nasikruiden | Verse kruiden 20-40 g €0,79 | verse kruiden bij nasikruiden |
| hoogvliet | 150 ml teriyakisaus | Hoogvliet Kipballetjes in teriyakisaus 240 g €3,19 | kipballetjes in teriyakisaus is geen teriyakisaus |
| jumbo | 150 ml teriyakisaus | Boon Zwarte Bonen in Teriyakisaus 200 g 200 g €1,19 | Boon Zwarte Bonen in Teriyakisaus 200 g 200 g past niet bij '150 ml teriyakisaus' |
| aldi | 150 ml teriyakisaus | Chilisaus 700 ml €1,49 | Chilisaus 700 ml past niet bij '150 ml teriyakisaus' |
| hoogvliet | 1 pot rode currypasta | Honig pasta €1,95 | Honig pasta bij currypasta |
| plus | 1 pot rode currypasta | Smaakt Rode linzenpasta bio 200 g €3,79 | Smaakt Rode linzenpasta bio 200 g past niet bij '1 pot rode currypasta' |
| poiesz | 1 pot rode currypasta | Toko Lien Knoflookpasta 200 gram €2,60 | Toko Lien Knoflookpasta 200 gram past niet bij '1 pot rode currypasta' |
| vomar | 1 pot rode currypasta | Fl.brand trassi pasta 25gr 25gr €0,79 | Fl.brand trassi pasta 25gr 25gr past niet bij '1 pot rode currypasta' |
| aldi | 1 pot rode currypasta | Tandpasta 125 ml €0,62 | Tandpasta 125 ml past niet bij '1 pot rode currypasta' |
| hoogvliet | 150 g rijstvellen | Frikandellen 20 st €3,55 | Frikandellen 20 stuks past niet bij '150 g rijstvellen' |
| aldi | 150 g rijstvellen | Ovenfrikandellen inhoud: 5 stuks. 350 g €1,79 | Ovenfrikandellen inhoud: 5 stuks. 350 g past niet bij '150 g rijstvellen' |
| poiesz | 1 blik tomatenblokjes | Ananasblokjes 400 gram €3,75 | ananasblokjes zijn geen tomatenblokjes |
| vomar | 1 blik tomatenblokjes | Vanka satestokjes 18cm 100st €0,44 | Vanka satestokjes 18cm 100st past niet bij '1 blik tomatenblokjes' |
| poiesz | 1 blikje tomatenpuree | Verse aardappelpuree 500 gram €1,70 | Verse aardappelpuree 500 gram past niet bij '1 blikje tomatenpuree' |
| vomar | 1 blikje tomatenpuree | G'woon aardappelpuree 3x60gr. 60gr €0,56 | G'woon aardappelpuree 3x60gr. 60gr past niet bij '1 blikje tomatenpuree' |
| poiesz | 1 pot pastasaus | Yildriz Turkse Shoarmasaus 265 milliliter €2,64 | Yildriz Turkse Shoarmasaus 265 milliliter past niet bij '1 pot pastasaus' |
| ah | 1 blik mais | AH Terra Bonenmix maïs 200 g €1,19 | AH Terra Bonenmix maïs 200 g past niet bij '1 blik mais' |
| vomar | 1 blik mais | G'woon maisolie 1 liter 1 liter €2,99 | G'woon maisolie 1 liter 1 liter past niet bij '1 blik mais' |
| poiesz | 1 blik doperwten | Unox Soep Erwt 300 milliliter €2,24 | Unox Soep Erwt 300 milliliter past niet bij '1 blik doperwten' |
| vomar | 1 blik doperwten | Unox erwten soep  800ml 800ml €2,99 | Unox erwten soep  800ml 800ml past niet bij '1 blik doperwten' |
| poiesz | 1 pot kappertjes | Ambachtelijke Knappertjes 140 gram €1,87 | Ambachtelijke Knappertjes 140 gram past niet bij '1 pot kappertjes' |
| dekamarkt | 1 pot mosterd | DekaVers Kaasblokjes mosterd 100 g €2,29 | DekaVers Kaasblokjes mosterd 100 g past niet bij '1 pot mosterd' |
| jumbo | 1 fles ketchup | Zaanse Curry Ketchup 190ml €1,49 | Zaanse Curry Ketchup 190ml past niet bij '1 fles ketchup' |
| spar | 1 fles ketchup | Zaanse curry ketchup 190 ml 190 milliliter €1,69 | Zaanse curry ketchup 190 ml 190 milliliter past niet bij '1 fles ketchup' |
| ah | 1 pot mayonaise | AH Sriracha mayonaise 60 g €1,39 | AH Sriracha mayonaise 60 g past niet bij '1 pot mayonaise' |
| dekamarkt | 1 pot mayonaise | Saitaku Mayonaise wasabi 160 g €4,45 | Saitaku Mayonaise wasabi 160 g past niet bij '1 pot mayonaise' |
| dekamarkt | 1 fles zonnebloemolie | Pescamar Atun tonijn zonnebloemolie 240 g €3,95 | Pescamar Atun tonijn zonnebloemolie 240 g past niet bij '1 fles zonnebloemolie' |
| aldi | 1 el sesamolie | Zonnebloemolie 1 l €1,29 | Zonnebloemolie 1 l past niet bij '1 el sesamolie' |
| aldi | 1 fles azijn | Schoonmaakazijn 1 l €0,49 | Schoonmaakazijn 1 l past niet bij '1 fles azijn' |
| dekamarkt | 1 kg bloem | G'woon Allesreinigerdoekjes bloemen 80 stuks €0,86 | G'woon Allesreinigerdoekjes bloemen 80 stuks past niet bij '1 kg bloem' |
| poiesz | 1 kg bloem | Allesreinigersdoekjes bloemen 80 stuks €1,00 | Allesreinigersdoekjes bloemen 80 stuks past niet bij '1 kg bloem' |
| poiesz | 1 pak poedersuiker | g'woon Koekrepen 30% minder suiker 300 gram €1,87 | g'woon Koekrepen 30% minder suiker 300 gram past niet bij '1 pak poedersuiker' |
| vomar | 1 pak poedersuiker | Peijnenburg geen suiker gesn €2,09 | Peijnenburg geen suiker gesn past niet bij '1 pak poedersuiker' |
| poiesz | 1 zakje bakpoeder | Ecostyle stekpoeder 400 milliliter €5,99 | Ecostyle stekpoeder 400 milliliter past niet bij '1 zakje bakpoeder' |
| vomar | 1 zakje bakpoeder | Omo wit waspoeder 14sc €5,39 | Omo wit waspoeder 14sc past niet bij '1 zakje bakpoeder' |
| poiesz | 1 pakje bouillonblokjes | Ananasblokjes 400 gram €3,75 | ananasblokjes zijn geen bouillonblokjes |
| vomar | 1 pakje bouillonblokjes | Vanka satestokjes 18cm 100st €0,44 | Vanka satestokjes 18cm 100st past niet bij '1 pakje bouillonblokjes' |
| vomar | 1 pak kippenbouillon | Dhillon santen 198gr 198gr €2,19 | Dhillon santen 198gr 198gr past niet bij '1 pak kippenbouillon' |
| poiesz | 200 g walnoten | Epixs borrelnoten crunch 275 gram €1,99 | Epixs borrelnoten crunch 275 gram past niet bij '200 g walnoten' |
| vomar | 200 g walnoten | Noten vruchtenwijn 750ml 750ml €2,89 | Noten vruchtenwijn 750ml 750ml past niet bij '200 g walnoten' |
| poiesz | 200 g cashewnoten | Epixs borrelnoten crunch 275 gram €1,99 | borrelnoten bij cashewnoten |
| vomar | 200 g cashewnoten | Noten vruchtenwijn 750ml 750ml €2,89 | Noten vruchtenwijn 750ml 750ml past niet bij '200 g cashewnoten' |
| vomar | 100 g pijnboompitten | Bio+ zonnebloempitten 500gr 500gr €2,99 | Bio+ zonnebloempitten 500gr 500gr past niet bij '100 g pijnboompitten' |
| hoogvliet | 200 g amandelen | G'woon Amandel kerstkoeken 250 g €2,79 | amandelkerstkoeken zijn geen amandelen |
| jumbo | 1 zak rozijnen | Jumbo - Rozijnen Krentenbollen - 6 Stuks €1,49 | Jumbo - Rozijnen Krentenbollen - 6 Stuks past niet bij '1 zak rozijnen' |
| poiesz | 1 zak rozijnen | g'woon Koekrepen Rozijn 390 gram €1,42 | g'woon Koekrepen Rozijn 390 gram past niet bij '1 zak rozijnen' |
| vomar | 1 zak rozijnen | G'woon koekreep rozijn €1,20 | G'woon koekreep rozijn past niet bij '1 zak rozijnen' |
| poiesz | 1 blik ananas | Ananas-Meloen-Mangosap 500 milliliter €2,79 | Ananas-Meloen-Mangosap 500 milliliter past niet bij '1 blik ananas' |
| poiesz | 1 tl paprikapoeder | Ecostyle stekpoeder 400 milliliter €5,99 | Ecostyle stekpoeder 400 milliliter past niet bij '1 tl paprikapoeder' |
| dekamarkt | 1 tl komijn | DekaVers Kaasblokjes komijn 100 g €2,29 | DekaVers Kaasblokjes komijn 100 g past niet bij '1 tl komijn' |
| hoogvliet | 1 tl komijn | Hoogvliet Kaasblokjes komijn 100 g €2,29 | Hoogvliet Kaasblokjes komijn 100 g past niet bij '1 tl komijn' |
| poiesz | 1 tl komijn | Kaptein Smeerkaas Komijn 20+ 100 gram €1,29 | Kaptein Smeerkaas Komijn 20+ 100 gram past niet bij '1 tl komijn' |
| spar | 1 tl komijn | Melkan Kaas Komijn jong belegen plakken 190 gram €3,59 | Melkan Kaas Komijn jong belegen plakken 190 gram past niet bij '1 tl komijn' |
| aldi | 1 tl komijn | Goudse kaasstuk 48+ komijn 520 g €4,99 | komijnekaas is geen komijn |
| jumbo | 1 tl kerriepoeder | Jumbo Uienpoeder 30 g 30 g €1,79 | Jumbo Uienpoeder 30 g 30 g past niet bij '1 tl kerriepoeder' |
| lidl | 1 tl kerriepoeder | Paprikapoeder 50 g €0,76 | Paprikapoeder 50 g past niet bij '1 tl kerriepoeder' |
| poiesz | 1 tl kerriepoeder | Ecostyle stekpoeder 400 milliliter €5,99 | Ecostyle stekpoeder 400 milliliter past niet bij '1 tl kerriepoeder' |
| vomar | 1 tl kerriepoeder | Omo wit waspoeder 14sc €5,39 | Omo wit waspoeder 14sc past niet bij '1 tl kerriepoeder' |
| aldi | 1 tl kerriepoeder | Creatinepoeder 300 g €4,99 | Creatinepoeder 300 g past niet bij '1 tl kerriepoeder' |
| poiesz | 1 tl kaneel | Appel kaneel vlaai 1 stuk €6,99 | Appel kaneel vlaai 1 stuk past niet bij '1 tl kaneel' |
| spar | 1 tl kaneel | Hak Appelmoes Kaneel 355 gram €2,75 | Hak Appelmoes Kaneel 355 gram past niet bij '1 tl kaneel' |
| poiesz | 1 tl Italiaanse kruiden | Krieltjes met groene kruiden 450 gram €2,50 | Krieltjes met groene kruiden 450 gram past niet bij '1 tl Italiaanse kruiden' |
| vomar | 1 tl Italiaanse kruiden | G'woon koekreep kruidkoek €1,24 | G'woon koekreep kruidkoek past niet bij '1 tl Italiaanse kruiden' |
| aldi | 1 tl chilivlokken | Speculaasbrokken 4 stuks. 500 g €1,39 | speculaasbrokken bij chilivlokken |
| dekamarkt | 1 tl gemberpoeder | Mentholpoeder 75 g €3,95 | Mentholpoeder 75 g past niet bij '1 tl gemberpoeder' |
| dirk | 1 tl gemberpoeder | 1 de Beste Kaneelpoeder 40 g €0,55 | 1 de Beste Kaneelpoeder 40 g past niet bij '1 tl gemberpoeder' |
| hoogvliet | 1 tl gemberpoeder | G'woon Witte peperpoeder 50 g €0,89 | G'woon Witte peperpoeder 50 g past niet bij '1 tl gemberpoeder' |
| jumbo | 1 tl gemberpoeder | Jumbo Uienpoeder 30 g 30 g €1,79 | Jumbo Uienpoeder 30 g 30 g past niet bij '1 tl gemberpoeder' |
| lidl | 1 tl gemberpoeder | Glitterpoeder €2,99 | Glitterpoeder past niet bij '1 tl gemberpoeder' |
| plus | 1 tl gemberpoeder | PLUS Knoflookpoeder 65 g €0,59 | knoflookpoeder is geen gemberpoeder |
| poiesz | 1 tl gemberpoeder | Ecostyle stekpoeder 400 milliliter €5,99 | Ecostyle stekpoeder 400 milliliter past niet bij '1 tl gemberpoeder' |
| spar | 1 tl gemberpoeder | Verstegen uienpoeder 50 gram €3,49 | Verstegen uienpoeder 50 gram past niet bij '1 tl gemberpoeder' |
| vomar | 1 tl gemberpoeder | Omo wit waspoeder 14sc €5,39 | Omo wit waspoeder 14sc past niet bij '1 tl gemberpoeder' |
| aldi | 1 tl gemberpoeder | Chilipoeder 50 g €0,75 | Chilipoeder 50 g past niet bij '1 tl gemberpoeder' |
| poiesz | peper | Partjes peper - zeezout 450 gram €2,50 | Partjes peper - zeezout 450 gram past niet bij 'peper' |
| spar | peper | rode pepers 2 stuks €1,25 | rode pepers 2 stuks past niet bij 'peper' |
| lidl | 1 tl knoflookpoeder | Salmiakpoeder €1,99 | Salmiakpoeder past niet bij '1 tl knoflookpoeder' |
| poiesz | 1 tl knoflookpoeder | Ecostyle stekpoeder 400 milliliter €5,99 | Ecostyle stekpoeder 400 milliliter past niet bij '1 tl knoflookpoeder' |
| vomar | 1 tl knoflookpoeder | Omo wit waspoeder 14sc €5,39 | Omo wit waspoeder 14sc past niet bij '1 tl knoflookpoeder' |
| aldi | 1 tl knoflookpoeder | Chilipoeder 50 g €0,75 | Chilipoeder 50 g past niet bij '1 tl knoflookpoeder' |
| dekamarkt | 6 flessen water | Gedemineraliseerd water 1 liter €0,84 | Gedemineraliseerd water 1 liter past niet bij '6 flessen water' |
| dirk | 6 flessen water | Gedemineraliseerd water 1 liter €0,79 | Gedemineraliseerd water 1 liter past niet bij '6 flessen water' |
| jumbo | 1 pak toiletpapier | Jumbo Sensitive Vochtig Toiletpapier 40 Stuks €0,89 | Jumbo Sensitive Vochtig Toiletpapier 40 Stuks past niet bij '1 pak toiletpapier' |
| poiesz | 1 pak toiletpapier | Inpakpapier 200*70cm 1 stuks €1,00 | Inpakpapier 200*70cm 1 stuks past niet bij '1 pak toiletpapier' |
| aldi | 1 pak toiletpapier | Vochtig toiletpapier 80 doekjes €0,99 | Vochtig toiletpapier 80 doekjes past niet bij '1 pak toiletpapier' |
| poiesz | 1 rol keukenpapier | Inpakpapier 200*70cm 1 stuks €1,00 | Inpakpapier 200*70cm 1 stuks past niet bij '1 rol keukenpapier' |
| poiesz | 1 pak vuilniszakken | Ovengebakken gehakt 100 gram €2,29 | Ovengebakken gehakt 100 gram past niet bij '1 pak vuilniszakken' |
| vomar | 1 pak vuilniszakken | Fl.br. gebakken emping 80gr . g €1,99 | Fl.br. gebakken emping 80gr . g past niet bij '1 pak vuilniszakken' |
| dirk | 1 rol aluminiumfolie | 1 de Beste Olijfolie traditioneel 250 ml €2,99 | 1 de Beste Olijfolie traditioneel 250 ml past niet bij '1 rol aluminiumfolie' |
| poiesz | 1 rol aluminiumfolie | g'woon Olijfolie Traditioneel 250 milliliter €3,49 | g'woon Olijfolie Traditioneel 250 milliliter past niet bij '1 rol aluminiumfolie' |
| vomar | 1 rol aluminiumfolie | Biologische olijfolie €9,99 | Biologische olijfolie past niet bij '1 rol aluminiumfolie' |

## Datacontrole aanbiedingen

- dubbel met andere prijs: 134
- geen prijs en geen korting: 2

| winkel | aanbieding | actie | geldig | melding |
|---|---|---|---|---|
| ah | AH Excellent rundvlees* | 50% korting €1,74 (was €3,48) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | AH Excellent zalm en croûte | voor 5,99 €5,99 | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Biodermal Dag- & nachtcrème | 1+1 gratis €20,00 (was €39,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Supradyn Complex forte bruis multivitamine | 1+1 gratis €5,39 (was €10,79) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Sun Ultra power plus | 1+1 gratis €12,99 (was €25,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Sun Ultra power | 1+1 gratis €6,00 (was €11,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Celebrations Assortiments mix | 30% korting €3,28 (was €4,69) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Sun All-in-one citroen vaatwastabletten | 1+1 gratis €14,97 (was €29,95) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Jacob Hooy Essentiele olie lavendel | 1+1 gratis €7,50 (was €14,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Head & Shoulders Classic shampoo | 2+3 gratis €6,00 (was €14,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Head & Shoulders 2-in-1 Classic shampoo | 2+3 gratis €2,92 (was €7,29) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Head & Shoulders Classic shampoo | 2+3 gratis €4,00 (was €9,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Andrélon Levendige kleur conditioner | 1+1 gratis €2,75 (was €5,49) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Head & Shoulders Citrus fresh shampoo | 2+3 gratis €6,00 (was €14,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Sun Brilliant shine all-in-1 vaatwascapsules | 1+1 gratis €9,99 (was €19,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Sun Brilliant shine plus vaatwascapsules | 1+1 gratis €5,50 (was €10,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Leffe Blond abdijbier 6-pack | 25% korting €6,59 (was €8,79) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | AH Biologisch Zalmfilet | 25% korting €7,87 (was €10,49) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Dreft Platinum plus vaatwastabletten original | 60% korting €7,60 (was €19,00) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Hertog Jan Weizener 6-pack | 25% korting €6,14 (was €8,19) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| ah | Sun All-in-one citroen vaatwastabletten | 1+1 gratis €11,49 (was €22,99) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| jumbo | Gourmetmini's & Pizzarette Toppings | 5 VOOR 10.00 €2,00 (was €10,00) | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| jumbo | Jumbo's cheesecake | voor 3,49 €3,49 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| jumbo | Gourmetmini's & Pizzarette Toppings | voor 10,00 €10,00 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| jumbo | Jumbo's rustieke desembroodjes | voor 2,00 €2,00 | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| jumbo | Jumbo's Fruity Chai Noël | voor 2,29 €2,29 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| jumbo | Lenor Geurbooster 240g | 1+1 gratis €6,14 (was €12,29) | 2026-12-28 t/m 2027-01-03 | dubbel met andere prijs |
| jumbo | Trio Groenten | voor 10,00 €10,00 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| jumbo | Jumbo Mix voor Kruidenboter Truffel & Parmezaansmaak | voor 7,49 €7,49 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| jumbo | Jumbo's Fruity Chai Noël | voor 3,99 €3,99 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| jumbo | Roomijs sneeuwpoppetjes met vanillesmaak | voor 3,99 €3,99 | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| aldi | Golden Power Energydrink | -31% €0,89 | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| aldi | Blauwe bessen | voor 3,99 €3,99 | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| aldi | Lay's Max chips | 2 VOOR 4.50 €2,25 (was €4,50) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| aldi | Mandarijnen | 26% KORTING €1,69 (was €2,28) | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| aldi | La Forchetière Touraine | voor 6,99 €6,99 | 2026-12-23 t/m 2026-12-27 | dubbel met andere prijs |
| aldi | La Capelude Grande Réserve | voor 4,99 €4,99 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| dirk | Gourmet mini's | voor 3,49 €3,49 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Feestelijk PLUS Gourmet mini's | voor 3,49 €3,49 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | PLUS Boeketten | voor 9,99 €9,99 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | 25% KORTING | 25% | 2026-12-23 t/m 2026-12-26 | geen prijs en geen korting |
| plus | PLUS Boeketten | voor 19,99 €19,99 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Heineken Premium pilsener bier | voor 6,59 €6,59 | 2026-12-27 t/m 2027-01-02 | dubbel met andere prijs |
| plus | PLUS Boeketten | voor 9,99 €9,99 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | San Pellegrino Mineraalwater | voor 5,94 €5,94 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Feestelijk PLUS Vis gourmetschotel | voor 23,30 €23,30 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Heineken Premium pilsener bier blik | voor 1,15 €1,15 | 2026-12-27 t/m 2027-01-02 | dubbel met andere prijs |
| plus | Bacardi Coca Cola | voor 2,02 €2,02 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Honey Drop Chardonnay | voor 7,99 €7,99 | 2026-12-25 t/m 2026-12-31 | dubbel met andere prijs |
| plus | San Pellegrino Aranciata rossa light | voor 5,94 €5,94 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | San Pellegrino Pesca & clementina light | voor 0,99 €0,99 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Veltins Bier | voor 0,93 €0,93 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Leffe Blond Belgisch abdijbier | voor 6,59 €6,59 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | San Pellegrino Aranciata Rossa | voor 0,99 €0,99 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | San Pellegrino Limonata | voor 0,99 €0,99 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Duvel Bier | voor 1,72 €1,72 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Duvel 666 Blond | voor 6,59 €6,59 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Aarts Slierasperges geschild | voor 2,39 €2,39 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Duvel Tripel Hop IPA bier | voor 8,84 €8,84 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |
| plus | Hertog Jan Traditioneel natuurzuiver pilsener | voor 5,69 €5,69 | 2026-12-23 t/m 2026-12-26 | dubbel met andere prijs |

… en nog 76.

## Verloop

| datum | aanbiedingen | fout | productkeuzes | fout | nieuw fout |
|---|---:|---:|---:|---:|---:|
| 2026-11-25 | 309 | 60 | 2618 | 263 | 0 |
| 2026-11-30 | 427 | 77 | 2619 | 259 | 51 |
| 2026-12-01 | 324 | 51 | 2620 | 256 | 12 |
| 2026-12-06 | 423 | 64 | 2619 | 255 | 44 |
| 2026-12-08 | 319 | 54 | 2523 | 288 | 22 |
| 2026-12-14 | 437 | 76 | 2525 | 290 | 40 |
| 2026-12-15 | 381 | 62 | 2525 | 293 | 13 |
| 2026-12-20 | 414 | 72 | 2525 | 291 | 37 |
| 2026-12-23 | 470 | 92 | 2525 | 292 | 24 |
