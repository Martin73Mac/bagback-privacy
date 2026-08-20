# Zásady ochrany osobných údajov BagBack

**Dátum účinnosti:** 19. augusta 2026  
**Aplikácia:** BagBack  
**Názov balíka:** `cz.martin.dogbagtracker`

BagBack je aplikácia na prechádzky so psom, ktorá pomáha používateľom označiť miesto, kde dočasne odložili vrecko so psími exkrementmi, a pri ceste späť ho znovu nájsť.

Tieto zásady ochrany osobných údajov vysvetľujú, ku ktorým údajom BagBack pristupuje, ako ich používa, čo sa ukladá v zariadení a aké informácie môžu spracúvať služby tretích strán potrebné na fungovanie aplikácie.

## 1. Účty

BagBack nevyžaduje ani neposkytuje používateľské účty, registráciu alebo prihlásenie.

## 2. Údaje o polohe

BagBack žiada o prístup k presnej polohe zariadenia.

Presná poloha sa používa na:

- uloženie polohy označeného vrecka so psími exkrementmi;
- výpočet vzdialenosti a smeru k uloženým vreckám;
- zistenie, keď sa používateľ počas aktívnej prechádzky vracia do blízkosti uloženého vrecka;
- zobrazenie polohy používateľa a uložených miest vreciek na mape.

Sledovanie polohy je spojené s prechádzkou, ktorú používateľ výslovne spustí. Počas aktívnej prechádzky BagBack používa službu určovania polohy systému Android v popredí a zobrazuje trvalé oznámenie.

BagBack neprevádzkuje server, ktorý by prijímal alebo ukladal históriu presnej polohy používateľa.

## 3. Údaje uložené lokálne v zariadení

BagBack ukladá údaje aplikácie lokálne v zariadení používateľa vrátane:

- súradníc uložených vreciek;
- času odloženia vrecka a stavu vyzdvihnutia;
- záznamov súvisiacich s prechádzkami;
- nastavení aplikácie.

Nevyzdvihnuté vrecká môžu zostať uložené aj pre neskoršie prechádzky, aby sa k nim používateľ mohol vrátiť.

BagBack túto lokálnu databázu neodosiela na server prevádzkovaný službou BagBack.

Lokálne údaje aplikácie možno odstrániť vymazaním údajov aplikácie BagBack alebo odinštalovaním aplikácie. Údaje možno tiež odstrániť alebo aktualizovať bežnými akciami v aplikácii, ak je taká funkcia k dispozícii.

## 4. Mapy a sieťové požiadavky

BagBack používa MapLibre na zobrazovanie máp a OpenFreeMap na poskytovanie mapových štýlov a mapových údajov.

Po otvorení mapy aplikácia odosiela cez HTTPS požiadavky na mapové zdroje zodpovedajúce zobrazenej geografickej oblasti. Rovnako ako pri bežnej internetovej komunikácii môže mapová služba získať sieťové informácie, napríklad IP adresu zariadenia a informácie o požadovanej oblasti mapy.

OpenFreeMap uvádza, že IP adresy bežne neukladá v štandardných serverových protokoloch, dočasné protokolovanie však môže byť zapnuté z bezpečnostných dôvodov.

Informácie OpenFreeMap o ochrane súkromia: https://openfreemap.org/privacy/

MapLibre je softvér používaný aplikáciou BagBack na vykresľovanie máp. BagBack nepoužíva MapLibre na reklamu ani analytiku.

## 5. Služby Google Play

BagBack používa rozhrania Location API služieb Google Play na podporovaných zariadeniach Android na získavanie aktualizácií polohy z operačného systému.

Služby Google Play poskytuje spoločnosť Google a môžu spracúvať informácie o zariadení alebo službe podľa príslušných zásad ochrany súkromia spoločnosti Google a nastavení Androidu/Google používateľa.

Zásady ochrany súkromia spoločnosti Google: https://policies.google.com/privacy

## 6. Reklama a analytika

BagBack neobsahuje reklamy.

BagBack neobsahuje analytický systém ani systém sledovania používateľov prevádzkovaný službou BagBack a nepoužíva údaje o polohe na reklamu, marketing, profilovanie alebo behaviorálnu analytiku.

## 7. Zdieľanie údajov

BagBack používateľské údaje nepredáva.

BagBack nezdieľa používateľské údaje s inzerentmi ani obchodníkmi s údajmi.

Informácie môžu spracúvať poskytovatelia služieb tretích strán iba vtedy, keď je to potrebné na fungovanie aplikácie, napríklad pri získavaní polohy zariadenia prostredníctvom Androidu/služieb Google Play alebo pri načítavaní mapových podkladov z OpenFreeMap.

## 8. Oprávnenia

V závislosti od verzie Androidu a konfigurácie zariadenia môže BagBack požadovať:

- oprávnenie na presnú a približnú polohu;
- oprávnenie na oznámenia;
- oprávnenie vyžadované systémom Android na prevádzku služby určovania polohy v popredí.

Používatelia môžu oprávnenia odmietnuť alebo kedykoľvek odvolať v nastaveniach Androidu. Niektoré základné funkcie BagBack vyžadujú presnú polohu a bez nej nebudú fungovať správne.

BagBack nepožaduje oprávnenie Androidu na polohu na pozadí.

## 9. Zabezpečenie údajov

BagBack používa HTTPS pre sieťové požiadavky na mapové podklady.

Vlastné záznamy BagBack o prechádzkach a vreckách sa ukladajú v úložisku aplikácie Android v zariadení používateľa a nesynchronizujú sa s cloudovou službou prevádzkovanou BagBack.

Žiadny spôsob elektronického ukladania alebo prenosu nemožno zaručiť ako úplne bezpečný.

## 10. Súkromie detí

BagBack je určený na všeobecné používanie dospelými a nie je navrhnutý ani zameraný špeciálne na deti.

BagBack vedome neposkytuje služby založené na účtoch, ktorých cieľom by bolo zhromažďovať osobné údaje detí.

## 11. Voľby používateľa a odstránenie údajov

BagBack nevedie používateľské účty ani vzdialenú databázu používateľov BagBack.

Používatelia môžu zastaviť aktívne sledovanie polohy ukončením aktívnej prechádzky. Oprávnenia Androidu možno kedykoľvek odvolať v nastaveniach zariadenia.

Lokálne údaje BagBack možno odstrániť vymazaním úložiska aplikácie alebo odinštalovaním aplikácie BagBack.

## 12. Zmeny týchto zásad ochrany osobných údajov

Tieto zásady ochrany osobných údajov môžu byť aktualizované, ak sa zmenia funkcie BagBack, služby tretích strán alebo právne požiadavky.

Pri významných zmenách bude aktualizovaný dátum účinnosti uvedený v hornej časti tejto stránky.

## 13. Kontakt

V prípade otázok týkajúcich sa ochrany súkromia alebo podpory nás kontaktujte na adrese:

martin.cesky@gmail.com
