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

**Appka, ktorá by počas FaceTime automaticky a ticho obsadila mobilnú linku, sa
s verejnými iOS API postaviť nedá.** Nejde o jednu chýbajúcu funkciu, ale o tri
nezávislé bariéry, z ktorých každá sama stačí na zablokovanie tejto predstavy:
detekcia hovoru nefunguje na pozadí, neexistuje trigger na začiatok hovoru,
a MMI kódy sa nedajú vytočiť bez potvrdenia používateľom. Detaily v sekcii 3.

Čo funguje, je **presmerovanie na strane operátora** — a otázka sa tým presúva
z „ako to appka spraví" na „čím sa prepnutie odpáli".

**Odporúčanie:** začať variantom **A** (Shortcuts + MMI, sekcia 5). Dá sa postaviť
za jedno popoludnie, nestojí nič, funguje aj bez Wi-Fi a splní požiadavku na vlastnú
nahrávku cez pozdrav odkazovej schránky Orange. Cenou je jedno potvrdzovacie ťuknutie
pri každom prepnutí. Až keď sa v reálnom používaní ukáže, že to prekáža, má zmysel
doplniť natívnu appku s prepínačom v Control Centre (variant **D**).

Variant **C** (vlastná ústredňa) odporúčam **zatiaľ nestavať** — naráža na zmluvné
obmedzenie Orange, ktoré treba najprv overiť (bod T6 v testovacej matici).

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

**Dôsledok.** Automatika typu „appka si všimne FaceTime a sama prehodí linku"
je mimo dosahu. Realizovateľné je len „používateľ jedným gestom prepne stav" —
prípadne „prepne ho niečo iné, čo Shortcuts vedia sledovať" (Focus, otvorenie appky).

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
„jednému gestu", aké sa dá dosiahnuť.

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

### Variant D — Hybrid: appka s prepínačom v Control Centre

Nadstavba nad variantom A. Natívna appka podpísaná tvojím Apple Developer účtom,
ktorá pridá prepínač do Control Centra a na Action Button, spustí rovnaké MMI,
drží stav (odkedy je zapnuté) a **upozorní ťa, ak presmerovanie zostalo aktívne** —
čím rieši najväčšie riziko variantu A.

Potvrdzovacie ťuknutie pri MMI ostáva, appka ho neobíde.

### Porovnanie

| | A — Shortcuts | B — Airplane | C — Ústredňa | D — Hybrid |
| --- | --- | --- | --- | --- |
| Vlastná nahrávka | ✅ odkazovka | ✅ odkazovka | ✅ plná kontrola | ✅ odkazovka |
| Ťuknutia | 2 + 2 | 1 | 0 | 1 + potvrdenie |
| Cena | 0 € | 0 € | mesačne | 0 € |
| Bez Wi-Fi | ✅ | ❌ | ✅ | ✅ |
| Zložitosť | nízka | nízka | vysoká | stredná |
| Blokátor | — | — | ⚠️ VoIP cieľ | — |

### Poznámka k formulácii hlášky

Systémovú hlášku *„volaný účastník práve telefonuje"* generuje **výhradne sieť
operátora** a z vlastnej infraštruktúry sa napodobniť nedá. Z vlastnej ústredne sa
dá poslať SIP `486 Busy Here` (väčšina sietí ho volajúcemu prevedie na obsadzovací
tón) alebo prehrať vlastnú nahrávku. Keďže zadanie žiada vlastnú nahrávku, je
odkazová schránka Orange s nahratým pozdravom najkratšia cesta k cieľu.

---

## 6. Odporúčaný postup

1. **Overiť testovaciu maticu** (sekcia 7) — najmä T4 a T7, od nich závisí, či je
   variant A vôbec použiteľný v praxi.
2. **Nahrať vlastný pozdrav** do odkazovej schránky Orange.
3. **Postaviť variant A** ako dva Shortcuty, používať týždeň.
4. **Vyhodnotiť**, či prekáža potvrdzovacie ťuknutie a či sa stáva, že presmerovanie
   zostane zapnuté.
5. **Podľa výsledku** doplniť variant D (appka s prepínačom a upozornením).

Variant C otvárať až po kladnom vyriešení T6.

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
