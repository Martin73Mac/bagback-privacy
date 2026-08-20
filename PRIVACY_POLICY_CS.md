# Zásady ochrany soukromí BagBack

**Datum účinnosti:** 19. srpna 2026  
**Aplikace:** BagBack  
**Název balíčku:** `cz.martin.dogbagtracker`

BagBack je aplikace pro venčení psů, která pomáhá uživatelům označit místo, kde dočasně odložili sáček se psími exkrementy, a při cestě zpět ho znovu najít.

Tyto zásady ochrany soukromí vysvětlují, k jakým údajům BagBack přistupuje, jak je používá, co ukládá v zařízení a jaké informace mohou zpracovávat služby třetích stran nezbytné pro fungování aplikace.

## 1. Účty

BagBack nevyžaduje ani neposkytuje uživatelské účty, registraci nebo přihlášení.

## 2. Údaje o poloze

BagBack žádá o přístup k přesné poloze zařízení.

Přesná poloha se používá k:

- uložení polohy označeného sáčku se psími exkrementy;
- výpočtu vzdálenosti a směru k uloženým sáčkům;
- zjištění, kdy se uživatel během aktivní procházky vrací do blízkosti uloženého sáčku;
- zobrazení polohy uživatele a uložených míst sáčků na mapě.

Sledování polohy je spojeno s procházkou, kterou uživatel výslovně spustí. Během aktivní procházky BagBack používá službu určování polohy systému Android na popředí a zobrazuje trvalé oznámení.

BagBack neprovozuje server, který by přijímal nebo ukládal historii přesné polohy uživatele.

## 3. Údaje uložené místně v zařízení

BagBack ukládá data aplikace místně v zařízení uživatele, včetně:

- souřadnic uložených sáčků;
- času odložení sáčku a stavu vyzvednutí;
- záznamů souvisejících s procházkami;
- nastavení aplikace.

Nevyzvednuté sáčky mohou zůstat uložené i pro pozdější procházky, aby se k nim uživatel mohl vrátit.

BagBack tuto místní databázi neodesílá na server provozovaný službou BagBack.

Místní data aplikace lze odstranit vymazáním dat aplikace BagBack nebo odinstalováním aplikace. Data lze také odstranit nebo aktualizovat běžnými akcemi v aplikaci, pokud je taková funkce k dispozici.

## 4. Mapy a síťové požadavky

BagBack používá MapLibre k zobrazování map a OpenFreeMap k poskytování mapových stylů a mapových dat.

Po otevření mapy aplikace odesílá přes HTTPS požadavky na mapové zdroje odpovídající zobrazené zeměpisné oblasti. Stejně jako při běžné internetové komunikaci může mapová služba obdržet síťové informace, například IP adresu zařízení a informace o požadované oblasti mapy.

OpenFreeMap uvádí, že IP adresy běžně neukládá ve standardních serverových protokolech, dočasné protokolování však může být zapnuto z bezpečnostních důvodů.

Informace OpenFreeMap o ochraně soukromí: https://openfreemap.org/privacy/

MapLibre je software používaný aplikací BagBack k vykreslování map. BagBack nepoužívá MapLibre pro reklamu ani analytiku.

## 5. Služby Google Play

BagBack používá rozhraní Location API služeb Google Play na podporovaných zařízeních Android k získávání aktualizací polohy z operačního systému.

Služby Google Play poskytuje společnost Google a mohou zpracovávat údaje o zařízení nebo službě podle příslušných zásad ochrany soukromí společnosti Google a nastavení Androidu/Google uživatele.

Zásady ochrany soukromí společnosti Google: https://policies.google.com/privacy

## 6. Reklama a analytika

BagBack neobsahuje reklamy.

BagBack neobsahuje analytický systém ani systém sledování uživatelů provozovaný službou BagBack a nepoužívá údaje o poloze pro reklamu, marketing, profilování nebo behaviorální analytiku.

## 7. Sdílení údajů

BagBack uživatelská data neprodává.

BagBack nesdílí uživatelská data s inzerenty ani obchodníky s daty.

Informace mohou zpracovávat poskytovatelé služeb třetích stran pouze tehdy, pokud je to nezbytné pro fungování aplikace, například při získávání polohy zařízení prostřednictvím Androidu/služeb Google Play nebo při načítání mapových podkladů z OpenFreeMap.

## 8. Oprávnění

V závislosti na verzi Androidu a konfiguraci zařízení může BagBack požadovat:

- oprávnění k přesné a přibližné poloze;
- oprávnění k oznámením;
- oprávnění vyžadované systémem Android pro provoz služby určování polohy na popředí.

Uživatelé mohou oprávnění zamítnout nebo kdykoli odvolat v nastavení Androidu. Některé základní funkce BagBack vyžadují přesnou polohu a bez ní nebudou fungovat správně.

BagBack nepožaduje oprávnění Androidu k poloze na pozadí.

## 9. Zabezpečení údajů

BagBack používá HTTPS pro síťové požadavky na mapové podklady.

Vlastní záznamy BagBack o procházkách a sáčcích jsou uloženy v úložišti aplikace Android v zařízení uživatele a nejsou synchronizovány s cloudovou službou provozovanou BagBack.

Žádný způsob elektronického ukládání nebo přenosu nelze zaručit jako zcela bezpečný.

## 10. Soukromí dětí

BagBack je určen pro obecné použití dospělými a není navržen ani zaměřen speciálně na děti.

BagBack vědomě neposkytuje služby založené na účtech, jejichž účelem by bylo shromažďovat osobní údaje dětí.

## 11. Volby uživatele a odstranění dat

BagBack nevede uživatelské účty ani vzdálenou databázi uživatelů BagBack.

Uživatelé mohou ukončit aktivní sledování polohy ukončením aktivní procházky. Oprávnění Androidu lze kdykoli odvolat v nastavení zařízení.

Místní data BagBack lze odstranit vymazáním úložiště aplikace nebo odinstalováním aplikace BagBack.

## 12. Změny těchto zásad ochrany soukromí

Tyto zásady ochrany soukromí mohou být aktualizovány, pokud se změní funkce BagBack, služby třetích stran nebo právní požadavky.

Při významných změnách bude aktualizováno datum účinnosti uvedené v horní části této stránky.

## 13. Kontakt

V případě dotazů ohledně ochrany soukromí nebo podpory nás kontaktujte na adrese:

martin.cesky@gmail.com
