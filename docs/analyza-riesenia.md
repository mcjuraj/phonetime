# Nedostupnosť mobilnej linky počas FaceTime hovoru — analýza riešení

> Stav: analýza pred implementáciou. Žiadny kód zatiaľ nevznikol.
> Kontext: operátor **Orange SK**, cieľový zážitok volajúceho **vlastná nahrávka**,
> distribúcia **len vlastné zariadenie**.

---

## 1. Cieľ a hodnotiace kritériá

**Zadanie.** Keď na iPhone prebieha FaceTime audio (alebo iný VoIP) hovor a niekto
v tom čase volá na mobilné číslo u operátora, nemá mu telefón normálne zvoniť.
Volajúci má namiesto toho dostať jasnú spätnú väzbu — vlastnú nahrávku, prípadne
možnosť nechať audio odkaz.

Riešenia v tomto dokumente hodnotím podľa siedmich kritérií:

| Kritérium | Prečo na ňom záleží |
| --- | --- |
| **Zážitok volajúceho** | Vlastná nahrávka je explicitná požiadavka zadania |
| **Ťuknutia na hovor** | Riešenie, ktoré si pýta tri ťuknutia pred každým hovorom, sa prestane používať |
| **Latencia prepnutia** | Ak sa prepnutie prejaví až o minútu, prvé hovory prejdú |
| **Cena** | Jednorazová vs. mesačná |
| **Závislosť na Wi-Fi** | Niektoré varianty odstavia mobilné dáta |
| **Riziko zabudnutia** | Presmerovanie, ktoré zostane zapnuté, znamená trvalú nedostupnosť |
| **Odolnosť voči iOS updatom** | Riešenia postavené na obchádzkach sú krehké |

---

## 2. Zhrnutie a odporúčanie

Deliaca čiara nevedie medzi prichádzajúcimi a odchádzajúcimi hovormi, ako sa na
prvý pohľad zdá. Vedie medzi **zariadením a sieťou**.

**Na zariadení sa prichádzajúci hovor riadiť nedá.** Appka, ktorá by zachytila
prichádzajúci operátorský alebo FaceTime hovor a zrušila ho, sa postaviť nedá —
systém ich tretej strane nesprístupňuje a nemení to ani rola predvolenej aplikácie
na telefonovanie. Bariér je viac naraz: detekcia hovoru nefunguje na pozadí,
Shortcuts nemajú trigger na hovor a MMI kódy sa nedajú vytočiť bez potvrdenia
(sekcia 3). Odchádzajúci hovor je výnimka — od iOS 18.2 preň existuje oficiálny
hook (sekcia 4.4).

**V sieti sa riadiť dá — a to úplne.** Ak sa ukončenie čísla presunie do vlastnej
cloudovej PBX, o každom prichádzajúcom hovore rozhoduje server v reálnom čase:
prehrá nahrávku, zloží, presmeruje. Žiadne obmedzenie Applu sa tam neuplatní,
lebo hovor na telefón prichádza ako VoIP z vlastnej ústredne (sekcia 4.5).

Tým odpadá aj problém so spúšťačom, ktorý blokoval všetky predchádzajúce varianty.
Server nepotrebuje zachytiť **udalosť** začiatku hovoru — čo iOS nedovolí. Stačí
mu poznať **stav** „som na hovore", a ten sa dá nastaviť viacerými spôsobmi.

**Odporúčanie:** cieľovým stavom je variant **F** (virtuálna PBX, sekcia 5). Ako
jediný pokrýva prichádzajúci FaceTime hovor a dáva skutočne vlastnú nahrávku
namiesto operátorskej odkazovky. Kým bude postavený, variant **A** (Shortcuts + MMI)
poslúži ako okamžité provizórium za nula eur.

Varianty **C** a **E** sú po zavedení variantu F nadbytočné — F rieši to isté
priamejšie a bez ich blokátorov.

---

## 3. Prečo natívna appka problém nevyrieši

Toto je jadro analýzy. Každý riadok je samostatný blokátor, nie odstrániteľná
prekážka.

| API / mechanizmus | Čo vie | Čo nevie — a prečo to bolí |
| --- | --- | --- |
| `CXCallObserver` | Vidí prebiehajúce hovory vrátane FaceTime aj operátorských | **Updaty dostáva len appka v popredí.** Na pozadí delegát mlčí. Appka teda nemá ako zistiť, že si práve začal FaceTime hovor, pokiaľ ju nemáš otvorenú na obrazovke |
| `CXCallDirectoryProvider` | Blokuje čísla zo statického zoznamu | Zoznam musí byť konečný a vzostupne zoradený. Neexistuje spôsob, ako povedať „blokuj všetkých" ani „blokuj podmienene". Blokované hovory navyše končia v odkazovke, nie obsadzovacím tónom |
| `tel:` URL scheme | Vytočí bežné číslo | Apple v `tel:` URL **zakazuje znaky `*` a `#`**, teda presne tie, z ktorých sa skladajú MMI kódy. Obchádzka cez percentové kódovanie (`%2a`, `%23`) funguje, ale systém zobrazí potvrdzovaciu lištu, ktorú treba ťuknúť |
| Shortcuts triggery | Wi-Fi, Bluetooth, Focus, Airplane Mode, otvorenie/zatvorenie appky, čas, poloha, nabíjačka | **Neexistuje trigger „keď začne hovor".** Toto je najzásadnejšia chýbajúca časť — bez nej niet čo automatizovať |
| CallKit + PushKit | Beh na pozadí pri príchode VoIP pushu | Platí len pre **vlastnú** VoIP appku a jej vlastné hovory. Nedá sa použiť na pozorovanie cudzích hovorov ako FaceTime |
| iOS 26 Call Screening, Hold Assist | Apple screenuje neznáme čísla a drží miesto vo fronte | Sú to funkcie systému, nie API. Tretia strana cez ne nevie odmietať bežné hovory |
| Default Calling App (`com.apple.developer.calling-app`) | Dostane `tel:` URL pri **odchádzajúcom** hovore a vie ho odovzdať systému | Prichádzajúcich hovorov sa nedotkne — pozri sekciu 4.4 |
| Default Dialer App (`com.apple.developer.dialing-app`) | Vlastný dialer, štartuje operátorské hovory cez LiveCommunicationKit | Opäť len **iniciovanie** hovoru — pozri sekciu 4.4 |

**Dôsledok.** Automatika typu „appka si všimne prichádzajúci hovor a zruší ho"
je mimo dosahu — prichádzajúce hovory sú výhradne doménou systému.

**Kde toto všetko prestáva platiť.** Celá tabuľka opisuje hovory prichádzajúce
z operátorskej siete. Ak hovor príde na telefón ako **VoIP z vlastnej ústredne**,
nič z uvedeného sa neuplatní — appka je jeho príjemcom, nie pozorovateľom, a
rozhodnutie o hovore navyše padne ešte pred tým, než sa telefónu dotkne
(sekcia 4.5). To je dôvod, prečo je variant F odporúčaný.

Pri **odchádzajúcich** hovoroch je to inak: rolou predvolenej aplikácie na
telefonovanie sa dá získať oficiálny, dokumentovaný hook na začiatok hovoru
(sekcia 4.4). To je jediná cesta, ako sa dostať k automatike bez ťuknutia
používateľa — a preto je variant D nižšie plnohodnotná možnosť, nie len pohodlie.

---

## 4. Mechanizmy, ktoré naozaj fungujú

Stavebné kamene, z ktorých sa dajú skladať varianty.

### 4.1 GSM presmerovania Orange

Overené priamo v dokumentácii Orange. Sufix `*11` je selektor základnej služby —
znamená *hlasová telefónia*, takže presmerovanie sa nedotkne SMS ani dát.

| Situácia | Kód |
| --- | --- |
| Bezpodmienečné — každý hovor | `*21*<číslo>*11#` |
| Pri obsadení linky | `*67*<číslo>*11#` |
| Pri nezdvihnutí (30 s) | `*61*<číslo>*11#` |
| Pri nedostupnosti | `*62*<číslo>*11#` |
| Zrušenie všetkých presmerovaní | `##002#` |
| Kontrola stavu | `*#61#` |

**Odkazová schránka Orange má číslo `555`.** Presmerovanie všetkého do odkazovky
je teda `*21*555*11#`, zrušenie `##002#`.

> **Kritické obmedzenie.** Orange v podmienkach uvádza, že cieľom presmerovania musia
> byť *zákaznícke čísla pevnej alebo mobilnej siete v rámci SR*, pričom **VoIP čísla
> sú výslovne vylúčené** (rovnako ako 0900/097/098). Čísla v rámci EU sú povolené.
> Toto priamo ohrozuje variant C — pozri bod T6 v testovacej matici.

### 4.2 Čo vedia Shortcuts

- **Airplane Mode** sa dá prepnúť akciou aj použiť ako trigger.
- **Focus** on/off je plnohodnotný trigger automatizácie.
- **Get Contents of URL** vie zavolať webhook na pozadí.
- **Otvorenie appky** je trigger — a FaceTime je appka.

### 4.3 Čo vie natívna appka (iOS 18+)

Cez `ControlWidget` + `AppIntent` vie appka pridať vlastný prepínač do **Control
Centra**, na **uzamknutú obrazovku** a na **Action Button**. To je najbližšie k
„jednému gestu", aké sa dá dosiahnuť bez toho, aby bola appka predvolená.

### 4.4 Predvolená aplikácia na telefonovanie (iOS 18.2+)

Od iOS 18.2 sa dá v *Nastavenia → Aplikácie → Predvolené aplikácie* zvoliť iná
appka než Phone. Apple na to má **dva odlišné entitlements** a rozdiel medzi nimi
je podstatný.

| | Default **Calling** App | Default **Dialer** App |
| --- | --- | --- |
| Entitlement | `com.apple.developer.calling-app` | `com.apple.developer.dialing-app` |
| Framework | CallKit alebo LiveCommunicationKit | LiveCommunicationKit |
| Rola | Rieši VoIP hovory; `tel:` URL vie odovzdať ďalej | Vlastné dialer UI, štartuje operátorské hovory |
| Potvrdzovací dialóg | Áno pri páde na systém | **Nie** |
| Prístup k histórii hovorov | Nie | Áno, od momentu nastavenia ako predvolenej |
| Región | — | Developer účet **registrovaný v EU** a testovacie zariadenie v EU |

**Ako to funguje.** Keď je appka nastavená ako predvolená, systém jej posiela
`tel:` URL — napríklad pri ťuknutí na číslo v kontakte. Appka sa potom rozhodne,
čo s hovorom: spracuje ho ako vlastný VoIP, alebo ho **odovzdá späť systému cez
URL schému `telephony:`**, ktorý ho vybaví ako bežný operátorský hovor. Presne
toto je „router", ktorý dáva zmysel postaviť.

**Čo to nevie — a je to zásadné.** Formulácia v Apple dokumentácii, že default
calling app rieši *„incoming and outgoing VoIP conversations"*, sa vzťahuje na
prichádzajúce **VoIP hovory samotnej appky**, nie na hovory z operátorskej siete.
Default dialer app je definovaný ako appka, ktorá *„focuses on presenting a dialer
interface as the default way for **initiating** cellular network conversations"* —
teda výlučne iniciovanie.

Z toho plynie:

- ❌ Prichádzajúci operátorský hovor **sa nedá zachytiť, presmerovať ani zrušiť**.
- ❌ Prichádzajúci FaceTime hovor **sa nedá zachytiť ani preposlať**.
- ✅ Odchádzajúci hovor **prejde cez appku** a tá ho vie smerovať a načasovať.

**Prečo to napriek tomu mení analýzu.** Sekcia 3 uzavrela, že chýba spúšťač na
začiatok hovoru. Rola predvolenej aplikácie ho dodáva — pre odchádzajúce hovory.
Appka stihne prehodiť presmerovanie u operátora a až potom hovor odovzdať ďalej.

**Praktické obmedzenie.** Ide o *managed capabilities* — Apple ich prideľuje účtu
a pri obmedzených entitlementoch je potrebný platený developer účet. Nie je
overené, či sa dajú použiť pri inštalácii len na vlastné zariadenie, ani aké
minimálne funkcie musí appka mať, aby na ne mala nárok; príslušná otázka na Apple
Developer Forums zostala bez odpovede. Pozri body T9–T12.

### 4.5 Virtuálna PBX pred číslom (Zadarma)

Toto je jediný mechanizmus v dokumente, ktorý dáva kontrolu nad **prichádzajúcimi**
hovormi. Princíp: mobilné číslo sa bezpodmienečne presmeruje na virtuálne slovenské
číslo v cloudovej PBX, a tá o každom hovore rozhodne skôr, než sa dostane k telefónu.

**Riadenie hovoru v reálnom čase.** PBX posiela na zadaný webhook udalosti
`NOTIFY_START`, `NOTIFY_INTERNAL`, `NOTIFY_ANSWER`, `NOTIFY_END`, `NOTIFY_OUT_START`,
`NOTIFY_OUT_END`, `NOTIFY_IVR` a `NOTIFY_RECORD`. Na `NOTIFY_START` a `NOTIFY_IVR`
sa dá **odpovedať** a tým zmeniť scenár prebiehajúceho hovoru. Dostupné akcie podľa
oficiálnej knižnice `zadarma/user-api-v1` (`lib/Webhook/Request.php`):

| Akcia | Účinok |
| --- | --- |
| `ivr_play` | Prehrá nahratý zvukový súbor podľa `file_id` |
| `hangup` | Zloží hovor |
| `redirect` + `return_timeout` | Presmeruje na klapku s časovým limitom |
| `wait_dtmf` | Vyžiada voľbu od volajúceho |
| `ivr_saydigits`, `ivr_saynumber`, `ivr_saypopular` | Nadiktuje číslice alebo číslo |
| `caller_name` | Prepíše zobrazené meno volajúceho |
| `language` | Jazyk syntézy |

Kombinácia `ivr_play` → `hangup` je presne požadované „prehraj moju nahrávku
a zlož". Ide o **dvojkrokový tok**: na `NOTIFY_START` sa odpovie `ivr_play`, a keď
prehrávanie skončí, PBX pošle `NOTIFY_IVR`, na ktorý sa odpovie `hangup`. Tento
vzor je priamo v oficiálnom príklade `examples/webhook.php`.

**Čo je v bezplatnej PBX.** IVR, nahrávanie hovorov, hlasová schránka, štatistiky
a API. Podmienkou zachovania bezplatnosti je dobitie účtu ľubovoľnou sumou aspoň
raz za tri mesiace. Úložisko nahrávok je limitované (od 200 MB).

**Slovenské číslo.** Dostupné pre 24 miest vrátane Bratislavy (02), Košíc (055),
Banskej Bystrice (048), Žiliny (041), Prešova (051) a Nitry (037). V cene sú
2 súbežné linky, prichádzajúce hovory na DID sú zadarma. Pri objednávke treba
doklad totožnosti a adresu v krajine čísla.

> **Nezhoda v cene.** Anglická stránka Zadarmy uvádza $4 mesačne, resp. $2 pri
> ročnej platbe. Skúsenosť používateľa hovorí o ~1,60 € mesačne. Môže ísť o inú
> menu, lokalitu alebo zmenu cenníka — **overiť priamo v účte** (T18), nepovažovať
> za vyriešené.

**CallerID pri odchádzajúcich hovoroch.** Aby volanému nesvietilo virtuálne číslo,
ale mobilné, slúži `PUT /v1/sip/callerid/`. Vyžaduje overenie vlastníctva čísla.

---

## 5. Varianty riešenia

### Variant A — Shortcuts + MMI, bez servera **(odporúčaný začiatok)**

Dva Shortcuty na ploche alebo vo widgete:

1. **„Idem telefonovať"** → otvorí `tel:%2a21%2a555%2a11%23` → potvrdíš → všetky
   hovory idú do odkazovky s tvojím pozdravom.
2. **„Som späť"** → otvorí `tel:%23%23002%23` → potvrdíš → presmerovanie zrušené.

Vlastnú nahrávku nastavíš raz ako pozdrav odkazovej schránky Orange.

| | |
| --- | --- |
| Zážitok volajúceho | Tvoja nahrávka + možnosť nechať odkaz |
| Ťuknutia | 2 na začiatku, 2 na konci (spustenie + potvrdenie) |
| Latencia | Okamžitá, potvrdená sieťou |
| Cena | 0 € |
| Wi-Fi | Nepotrebné |
| Riziko | Zabudnuté zapnuté presmerovanie |

### Variant B — Airplane Mode + `*62*`

Jednorazovo nastavíš `*62*555*11#` (presmerovanie pri nedostupnosti). Potom počas
FaceTime stačí Shortcut, ktorý zapne Airplane Mode a hneď vráti Wi-Fi — linka je
pre sieť nedostupná, hovory padajú do odkazovky.

| | |
| --- | --- |
| Zážitok volajúceho | Tvoja nahrávka |
| Ťuknutia | 1, prípadne 0 pri automatizácii |
| Latencia | Okamžitá |
| Cena | 0 € |
| Wi-Fi | **Nutná** — bez nej padne aj FaceTime |
| Riziko | Počas hovoru neprídu SMS ani mobilné dáta; automatizácia Airplane Mode si môže pýtať potvrdenie (T3) |

### Variant C — Vlastná ústredňa + SIP appka **(zatiaľ neodporúčam)**

Cloud PBX (Asterisk/FreeSWITCH na VPS alebo Twilio) rozhoduje o každom hovore,
iOS appka je SIP klient cez CallKit/PushKit. Technicky najčistejšie: skutočné
obsadeno, vlastná nahrávka, vlastný odkazovač, stav sa dá prepínať webhookom
z Focus automatizácie úplne bez ťuknutia.

**Blokátor:** Orange nepovoľuje VoIP čísla ako cieľ presmerovania (sekcia 4.1).
Bez obídenia tohto bodu sa hovory do ústredne nedostanú. Navyše by riešenie
vyžadovalo druhé číslo alebo trvalé presmerovanie, mesačné náklady a výrazne
vyššiu údržbu.

### Variant D — Appka s prepínačom v Control Centre

Nadstavba nad variantom A. Natívna appka, ktorá pridá prepínač do Control Centra
a na Action Button, spustí rovnaké MMI, drží stav (odkedy je zapnuté) a
**upozorní ťa, ak presmerovanie zostalo aktívne** — čím rieši najväčšie riziko
variantu A.

Potvrdzovacie ťuknutie pri MMI ostáva, appka ho neobíde.

### Variant E — Router ako predvolená aplikácia na telefonovanie

Appka sa zaregistruje ako predvolená aplikácia na telefonovanie (sekcia 4.4) a
funguje ako medzičlánok: pri odchádzajúcom hovore dostane `tel:` URL, **stihne
prehodiť presmerovanie u Orange** a hovor odovzdá ďalej cez `telephony:` —
používateľ skončí v normálnej aplikácii Telefón a o medzikroku nevie.

Toto je jediná cesta k automatike **bez ťuknutia** používateľa.

Tri veci, ktoré treba mať na pamäti:

- **Kryje len odchádzajúce hovory.** Pôvodné zadanie hovorí o situácii „som na
  FaceTime, niekto mi volá" — tá je pokrytá len vtedy, ak si FaceTime hovor
  inicioval ty a prešiel cez appku. Prichádzajúci FaceTime hook nespustí.
- **Koniec hovoru je otvorená otázka.** Nádejná je história hovorov dostupná
  default dialer appke, prípadne callbacky LiveCommunicationKitu pri hovore, ktorý
  appka sama založila. Overiť (T11).
- **Entitlement nemusí byť dostupný** pre inštaláciu len na vlastné zariadenie (T9).

| | |
| --- | --- |
| Zážitok volajúceho | Tvoja nahrávka |
| Ťuknutia | 0 pri odchádzajúcom hovore |
| Latencia | Podľa siete, prepnutie prebehne pred hovorom |
| Cena | 0 €, ale platený developer účet |
| Wi-Fi | Nepotrebné |
| Riziko | Entitlement nemusí byť schválený; koniec hovoru sa nemusí dať zistiť |

### Variant F — Virtuálna PBX pred číslom **(odporúčaný cieľový stav)**

Mobilné číslo sa bezpodmienečne presmeruje na virtuálne slovenské číslo v Zadarme
a o každom prichádzajúcom hovore rozhoduje vlastný server (sekcia 4.5).

```
volajúci → mobilné číslo (Orange)
         → *21*<zadarma SK číslo>*11#
         → Zadarma DID → PBX → NOTIFY_START → náš server
              ├─ na hovore:  ivr_play(nahrávka) → NOTIFY_IVR → hangup
              └─ voľný:      redirect na SIP klapku → zvoní naša appka
```

Oproti variantu C, ktorý stroskotal na zákaze VoIP cieľov, je tu podstatný rozdiel:
číslo Zadarmy je **slovenské geografické** číslo v tvare pevnej linky, nie zjavné
VoIP číslo — a používateľ tento presmerovací reťazec v minulosti reálne prevádzkoval.
Napriek tomu ostáva bod T13 otvorený, lebo nevieme, či to bolo na Orangei a či sa
odvtedy podmienky nezmenili.

Detailný návrh je v samostatnom dokumente [`navrh-implementacie.md`](navrh-implementacie.md).

| | |
| --- | --- |
| Zážitok volajúceho | Skutočne tvoja nahrávka, nie operátorská odkazovka |
| Ťuknutia | 0 |
| Latencia | Rozhodnutie padne pred vyzvonením |
| Cena | Číslo mesačne + preposlaný úsek + hosting servera |
| Wi-Fi | Nepotrebné, ale **prichádzajúce hovory závisia od dát** |
| Riziko | PBX a server sú jediný bod zlyhania |

### Porovnanie

| | A — Shortcuts | B — Airplane | C — Ústredňa | D — Prepínač | E — Router | F — PBX |
| --- | --- | --- | --- | --- | --- | --- |
| Vlastná nahrávka | ✅ odkazovka | ✅ odkazovka | ✅ plná kontrola | ✅ odkazovka | ✅ odkazovka | ✅ plná kontrola |
| Ťuknutia | 2 + 2 | 1 | 0 | 1 + potvrdenie | 0 | 0 |
| Odchádzajúce hovory | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Prichádzajúci FaceTime | ✅ ručne | ✅ ručne | ✅ | ✅ ručne | ❌ | ✅ |
| Cena | 0 € | 0 € | mesačne | 0 € | platený účet | mesačne |
| Bez Wi-Fi | ✅ | ❌ | ✅ | ✅ | ✅ | ⚠️ dáta |
| Zložitosť | nízka | nízka | vysoká | stredná | vysoká | vysoká |
| Blokátor | — | — | ⚠️ VoIP cieľ | — | ⚠️ entitlement | ⚠️ T13 |

### Poznámka k formulácii hlášky

Systémovú hlášku *„volaný účastník práve telefonuje"* generuje **výhradne sieť
operátora** a z vlastnej infraštruktúry sa napodobniť nedá. Z vlastnej ústredne sa
dá poslať SIP `486 Busy Here` (väčšina sietí ho volajúcemu prevedie na obsadzovací
tón) alebo prehrať vlastnú nahrávku. Keďže zadanie žiada vlastnú nahrávku, je
odkazová schránka Orange s nahratým pozdravom najkratšia cesta k cieľu.

---

## 6. Odporúčaný postup

Postup je dvojkoľajný: provizórium hneď, cieľový stav paralelne.

**Hneď — variant A ako provizórium**

1. Nahrať vlastný pozdrav do odkazovej schránky Orange.
2. Postaviť dva Shortcuty (`*21*555*11#` / `##002#`), používať.

**Paralelne — variant F ako cieľ**

3. **Rozhodnúť T13 ako prvé.** Objednať slovenské číslo v Zadarme a skúsiť naň
   nastaviť presmerovanie z Orangeu. Ak to Orange odmietne, padá celý variant F
   a nemá zmysel stavať server — preto ide tento bod pred všetkým ostatným.
4. Overiť T14 (cena preposlaného úseku) a T18 (skutočná cena čísla). Obe môžu
   zmeniť ekonomiku riešenia.
5. Postaviť webhook server a appku podľa [`navrh-implementacie.md`](navrh-implementacie.md).
6. Po nasadení prepnúť presmerovanie z odkazovky na číslo Zadarmy a variant A
   ponechať ako núdzový režim.

Varianty **C** a **E** neotvárať — variant F rieši to isté priamejšie. Variant **D**
má zmysel len ak variant F padne na T13.

**Poznámka k pokrytiu.** Variant F je jediný, ktorý pokrýva aj prichádzajúci
FaceTime hovor. Vo všetkých ostatných pri ňom ostane ručné prepnutie.

---

## 7. Testovacia matica

Body, ktoré rešerš nevie uzavrieť a treba ich odklepnúť na reálnom zariadení.
Stĺpec *Výsledok* je zámerne prázdny — vyplní sa pri testovaní.

| # | Čo overiť | Ako | Očakávanie | Výsledok |
| --- | --- | --- | --- | --- |
| T1 | Spustí sa automatizácia „Keď sa otvorí FaceTime" aj pri odchádzajúcom FaceTime audio z Kontaktov a pri prichádzajúcom hovore? | Vytvoriť automatizáciu s notifikáciou, vyskúšať oba smery | Neisté — odchádzajúci hovor z Kontaktov nemusí appku „otvoriť" | |
| T2 | Beží Shortcuts automatizácia s „Get Contents of URL" na pozadí bez potvrdenia? | Automatizácia na Focus → webhook na vlastný endpoint | Malo by ísť bez potvrdenia | |
| T3 | Pýta si prepnutie Airplane Mode v automatizácii potvrdenie? | Automatizácia s akciou Set Airplane Mode | Neisté, zdroje naznačujú potvrdenie | |
| T4 | Koľko ťuknutí reálne stojí `tel:%2a21%2a555%2a11%23` na aktuálnom iOS? | Shortcut s Open URLs | 1 potvrdenie | |
| T5 | Za ako dlho Orange odovzdá hovor na odkazovku pri `*62*` + Airplane Mode? | Zapnúť Airplane Mode, dať si zavolať, merať | Do niekoľkých sekúnd | |
| T6 | Prijme Orange VoIP číslo ako cieľ presmerovania? | Skúsiť nastaviť, prípadne overiť na zákazníckej linke | Podľa podmienok **nie** | |
| T7 | Prežije nastavené presmerovanie reštart telefónu a prepnutie siete? | Nastaviť, reštartovať, skontrolovať `*#61#` | Malo by prežiť — je to na strane siete | |
| T8 | Vráti `CXCallObserver.calls` prebiehajúci FaceTime hovor pri prebudení cez PushKit? | Len ak by sa staval variant C | Neisté, zdroje si protirečia | |
| T9 | Je entitlement `com.apple.developer.calling-app` / `dialing-app` dostupný pre appku inštalovanú len na vlastné zariadenie, alebo si žiada schválenie a distribúciu cez App Store? | Skúsiť pridať capability v Xcode, prípadne požiadať Apple | Neisté — ide o managed capability, otázka na fórach zostala bez odpovede | |
| T10 | Pošle systém `tel:` URL predvolenej appke aj pri **FaceTime audio** z Kontaktov, alebo len pri bežnom hovore? | Appka s entitlementom, logovať prijaté URL | Pravdepodobne len bežný hovor — FaceTime má vlastný intent | |
| T11 | Dokáže sa appka dozvedieť o **konci** hovoru, ktorý odovzdala systému? | Skúsiť históriu hovorov default dialera a callbacky LiveCommunicationKitu | Neisté, kľúčové pre automatické zrušenie presmerovania | |
| T12 | Stačí na default dialer účet registrovaný na SR, a musí byť zariadenie fyzicky v EU aj pri bežnom používaní, či len pri testovaní? | Overiť u Apple | SR je EU, malo by stačiť | |
| T13 | **Prijme Orange presmerovanie na slovenské geografické číslo Zadarmy?** Rozhoduje o osude celého variantu F — overiť pred akýmkoľvek vývojom | Objednať číslo, nastaviť `*21*<číslo>*11#`, dať si zavolať | Skúsenosť používateľa hovorí áno; podmienky Orange vylučujú „niektoré VoIP čísla" | |
| T14 | Koľko stojí preposlaný úsek podľa aktuálneho paušálu? | Presmerovať, zavolať si, skontrolovať vyúčtovanie | Neisté — môže byť v paušále aj spoplatnené | |
| T15 | Zachová sa pri presmerovaní pôvodné číslo volajúceho v `caller_id`, alebo príde vlastné mobilné číslo? | Pozrieť webhook payload | Malo by prísť pôvodné, ale operátori sa líšia | |
| T16 | Aký je timeout webhooku `NOTIFY_START` — koľko času má server na odpoveď? | Umelo spomaliť odpoveď a merať | Neuvedené v dokumentácii | |
| T17 | Zopakuje Zadarma scenár po vypršaní `return_timeout`, aby sa dala prehrať nahrávka? | Odpovedať `redirect` s krátkym timeoutom a nezdvihnúť | Kritické pre zvolený spúšťač | |
| T18 | Skutočná cena slovenského čísla — rozpor $4 vs. ~1,60 € | Pozrieť v účte Zadarma | Nevyriešené | |

---

## 8. Riziká a otvorené otázky

- **Zabudnuté presmerovanie.** Najväčšie praktické riziko variantu A: ostaneš trvalo
  nedostupný a nevšimneš si to. Variant D to rieši upozornením; dovtedy pomáha zvyk
  skontrolovať `*#61#`.
- **Zmluvné obmedzenie Orange na VoIP ciele** (T6) rozhoduje o osude variantu C.
- **Krehkosť MMI obchádzky.** Percentové kódovanie v `tel:` URL je nezdokumentované
  správanie. Apple ho v minulosti sprísňoval (napr. zmena v iOS 15.4) a môže ho
  kedykoľvek zmeniť znova.
- **Spoľahlivosť Shortcuts automatizácií.** Historicky sa stáva, že sa automatizácia
  ticho nespustí. Pri variante B to znamená, že hovor prezvoní.
- **Airplane Mode odstaví aj SMS a dáta** — pri variante B prídeš počas hovoru
  o overovacie SMS.
- **Prichádzajúce hovory zostanú vždy ručné.** Systém ich tretej strane nesprístupní
  a žiadny entitlement to nemení. Automatika je možná len pri odchádzajúcich hovoroch.
- **Entitlement predvolenej aplikácie je managed capability** — Apple ho prideľuje
  účtu a môže ho odmietnuť. Celý variant E na ňom stojí a padá (T9).

Riziká špecifické pre variant F:

- **Cena preposlaného úseku.** Pri bezpodmienečnom presmerovaní platí preposlaný
  hovor **ten, kto presmerúva** — teda ty. Každý prichádzajúci hovor sa tým mení na
  odchádzajúci z mobilu na pevnú linku. Podľa paušálu môže byť zadarma alebo
  citeľná mesačná položka. Toto je najpravdepodobnejšia skrytá cena celého
  riešenia (T14).
- **Prichádzajúce hovory prestanú závisieť od GSM.** Všetko ide cez dáta a VoIP
  appku. Výpadok dát, slabý signál alebo zabitá appka znamenajú nedostupnosť —
  zásadná zmena spoľahlivosti oproti natívnej linke.
- **PBX a webhook server sú jediný bod zlyhania.** Ak spadne server, PBX nedostane
  scenár a hovor skončí neznámo ako. Server musí mať bezpečné predvolené správanie:
  pri chybe alebo timeoute **prepojiť hovor**, nie ho zložiť.
- **Bezplatnosť PBX má podmienku** — dobitie účtu aspoň raz za tri mesiace. Zabudnutie
  znamená stratu funkčnosti celého príchodzieho toku.

---

## 9. Zdroje

- [Orange SK — Presmerovanie hovorov](https://www.orange.sk/pomoc/volania-data-a-spravy/ostatne-sluzby/presmerovanie-hovorov) — MMI kódy, obmedzenie na cieľové čísla
- [Presmerovanie hovorov: kódy pre O2, Telekom, Orange, 4ka](https://agentka.sk/presmerovanie-hovorov) — porovnanie kódov naprieč operátormi
- [Ako zapnúť odkazovú schránku u operátorov](https://vosveteit.zoznam.sk/ako-zapnut-alebo-vypnut-odkazovu-schranku-u-operatorov-telekom-o2-a-orange/) — číslo odkazovky Orange `555`
- [Apple Developer — `CXCallObserver`](https://developer.apple.com/documentation/callkit/cxcallobserver) — referencia API
- [Detecting a call with CallKit](https://developer.onepagecrm.com/blog/ios-detect-call/) — obmedzenie na popredie
- [Apple Support — Setting triggers in Shortcuts](https://support.apple.com/guide/shortcuts/setting-triggers-apde31e9638b/ios) — zoznam dostupných triggerov
- [Call MMI code from iOS Shortcut (gist)](https://gist.github.com/jdgregson/a16b3dc069d2e85bca1c5f218ba25083) — obchádzka cez `%2a` / `%23` a potvrdzovacia lišta
- [Apple Developer Forums — USSD on iOS 15.4](https://developer.apple.com/forums/thread/701865) — sprísnenie správania `#` v dialeri
- [Apple Developer — Creating controls to perform actions across the system](https://developer.apple.com/documentation/widgetkit/creating-controls-to-perform-actions-across-the-system) — prepínače v Control Centre
- [MacRumors — iOS 26 Phone app](https://www.macrumors.com/guide/ios-26-phone-app/) — Call Screening a Hold Assist
- [Apple Developer — Preparing your app to be the default calling app](https://developer.apple.com/documentation/callkit/preparing-your-app-to-be-the-default-calling-app) — `tel:` URL, fallback cez `telephony:`, požiadavky na entitlement a `UIBackgroundModes`
- [Apple Developer — Preparing your app to be the default dialer app](https://developer.apple.com/documentation/livecommunicationkit/preparing-your-app-to-be-the-default-dialer-app) — rozdiel calling vs. dialer, história hovorov, podmienka EU
- [Apple Developer — Default Calling App entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.calling-app)
- [Apple Developer — Default Dialer App entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.dialing-app)
- [Apple Developer — Capability requests](https://developer.apple.com/help/account/capabilities/capability-requests/) — managed capabilities a proces schvaľovania
- [Zadarma — API interface](https://zadarma.com/en/support/api/) — zoznam metód a webhook udalostí
- [`zadarma/user-api-v1` — `lib/Webhook/Request.php`](https://github.com/zadarma/user-api-v1/blob/master/lib/Webhook/Request.php) — **autoritatívny zdroj akcií** `ivr_play`, `hangup`, `redirect`, `wait_dtmf`, `caller_name`
- [`zadarma/user-api-v1` — `examples/webhook.php`](https://github.com/zadarma/user-api-v1/blob/master/examples/webhook.php) — dvojkrokový tok `EVENT_START` → `EVENT_IVR`
- [`zadarma/user-api-v1` — `lib/Webhook/NotifyStart.php`](https://github.com/zadarma/user-api-v1/blob/master/lib/Webhook/NotifyStart.php) — polia udalosti a podpisový reťazec
- [Zadarma — virtuálne čísla Slovensko](https://zadarma.com/en/tariffs/numbers/slovakia/) — mestá, cena, počet liniek, doklady
- [Zadarma — bezplatná virtuálna PBX](https://zadarma.com/en/support/instructions/pbx/) — rozsah bezplatných funkcií
- [Zadarma — IVR on webhook](https://zadarma.com/en/blog/ivr-webhook/) — princíp riadenia scenára cez webhook
