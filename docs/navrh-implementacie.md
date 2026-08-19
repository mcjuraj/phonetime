# Návrh implementácie — variant F: virtuálna PBX pred mobilným číslom

> Nadväzuje na [`analyza-riesenia.md`](analyza-riesenia.md), sekcie 4.5 a variant F.
> Stav: návrh pred implementáciou. Kód zatiaľ nevznikol.

---

## 1. Účel

Počas prebiehajúceho FaceTime hovoru má volajúci na mobilné číslo dostať **vlastnú
nahrávku a hovor sa má zložiť**. Mimo hovoru má telefón zvoniť normálne.

Riešenie stojí na presunutí ukončenia čísla do cloudovej PBX. Tým sa obchádzajú
všetky obmedzenia iOS popísané v sekcii 3 analýzy — o hovore sa rozhodne skôr, než
sa dotkne telefónu.

## 2. Predpoklad, ktorý treba splniť ako prvý

**Bod T13: prijme Orange presmerovanie na slovenské číslo Zadarmy?**

Ak nie, celý tento dokument je bezpredmetný. Preto sa má overiť **pred napísaním
prvého riadku kódu** — stačí objednať číslo, nastaviť `*21*<číslo>*11#` a dať si
zavolať. Náklady overenia sú jedno mesačné poplatky za číslo; náklady preskočenia
sú celý vývoj do koša.

---

## 3. Architektúra

```
volajúci
   │
   ▼
mobilné číslo (Orange)  ──  *21*<zadarma SK číslo>*11#
   │
   ▼
Zadarma DID  →  cloudová PBX
   │
   ▼  NOTIFY_START (webhook)
náš server  ──────────────┐
   │                      │
   ├── stav "na hovore" ──┴─► {"ivr_play": "<file_id>"}
   │                             │
   │                             ▼  NOTIFY_IVR
   │                          {"hangup": 1}
   │
   └── stav "voľný" ─────────► {"redirect": "<klapka>", "return_timeout": N}
                                  │
                                  ▼
                            SIP klapka → naša appka na iPhone (CallKit)
```

Podstatné je poradie: **rozhodnutie padne na `NOTIFY_START`**, teda ešte pred
vyzvonením. Volajúci nikdy nepočuje vyzváňanie, ktoré by nemal počuť.

---

## 4. Konfigurácia Zadarmy

| Položka | Poznámka |
| --- | --- |
| Slovenské DID číslo | Mesto podľa preferencie; 2 súbežné linky v cene |
| SIP klapka | Cieľ presmerovania pre stav „voľný", registruje sa z appky |
| Zvukový súbor | Nahrať v sound manageri; v odpovediach sa používa jeho `file_id` |
| Webhook URL | Nastaviť v sekcii API a integrácie, zapnúť `NOTIFY_START` a `NOTIFY_IVR` |
| CallerID | `PUT /v1/sip/callerid/` — aby volanému svietilo mobilné číslo, nie virtuálne. Vyžaduje overenie vlastníctva čísla |
| Zostatok | Bezplatná PBX vyžaduje dobitie ľubovoľnou sumou aspoň raz za tri mesiace |

---

## 5. Webhook server

### 5.1 Endpointy

| Metóda | Cesta | Účel |
| --- | --- | --- |
| `POST` | `/zadarma/webhook` | Príjem udalostí PBX |
| `POST` | `/state` | Appka hlási `{"busy": true\|false}` |
| `GET` | `/health` | Kontrola behu |

### 5.2 Overenie podpisu — povinné

Bez neho vie hovory riadiť ktokoľvek, kto uhádne URL. Algoritmus podľa
`lib/Client.php` v oficiálnej knižnici:

```
Signature (hlavička) == base64( hex( HMAC_SHA1( signatureString, api_secret ) ) )
```

**Pozor na pascu:** PHP-ové `hash_hmac('sha1', …)` vracia v predvolenom nastavení
**hexadecimálny reťazec**, ktorý sa až potom kóduje do base64. Implementácia, ktorá
zakóduje surové bajty HMAC, vyprodukuje iný podpis a všetky hovory odmietne. Toto je
najpravdepodobnejšia chyba pri prepise do iného jazyka.

`signatureString` pre `NOTIFY_START` aj `NOTIFY_IVR` (dedí z `NotifyStart`) je
zreťazenie bez oddeľovačov:

```
caller_id + called_did + call_start
```

### 5.3 Rozhodovacia logika

| Udalosť | Stav | Odpoveď |
| --- | --- | --- |
| `NOTIFY_START` | na hovore | `{"ivr_play": "<file_id>"}` |
| `NOTIFY_START` | voľný | `{"redirect": "<klapka>", "return_timeout": 25}` |
| `NOTIFY_IVR` | — | `{"hangup": 1}` |
| akákoľvek | chyba, neznámy stav | `{"redirect": "<klapka>", "return_timeout": 25}` |

Dvojkrokový tok `ivr_play` → `NOTIFY_IVR` → `hangup` zodpovedá oficiálnemu príkladu
`examples/webhook.php`, kde sa na `EVENT_START` prehráva a na `EVENT_IVR` skladá.

### 5.4 Bezpečné predvolené správanie

**Pri akejkoľvek pochybnosti hovor prepojiť, nikdy nezložiť.** Chyba, timeout,
nedostupné úložisko stavu či neznáma udalosť musia viesť na `redirect`. Zlyhanie
smerom k „zložil som hovor, o ktorom neviem" je pre používateľa oveľa horšie než
zvonenie počas FaceTime.

Z toho plynie aj požiadavka na rýchlosť: odpoveď musí odísť v rámci timeoutu
webhooku (T16, nezdokumentovaný). Server preto **nesmie** pri rozhodovaní volať
telefón ani externé API — stav musí mať v pamäti.

### 5.5 Úložisko stavu

Minimalistické — jeden príznak s časovou platnosťou:

```json
{ "busy": true, "since": "2026-08-19T12:34:56Z", "expires_at": "2026-08-19T13:04:56Z" }
```

**Automatické vypršanie je poistka, nie detail.** Ak zlyhá vypnutie príznaku,
používateľ by inak zostal trvale nedostupný. Predvolene 30 minút, obnovuje sa
každým hlásením.

---

## 6. iOS aplikácia

SIP klient s CallKit a PushKit:

- registruje sa na SIP klapku Zadarmy, prijíma bežné hovory
- pri VoIP pushi sa prebudí na pozadí
- prečíta `CXCallObserver.calls` a zistí, či beží iný hovor
- ak áno, ohlási `busy` na `/state` a hovor odmietne
- pri prechode do popredia stav preverí a zosynchronizuje

---

## 7. Zvolený spúšťač a jeho slabina

Používateľ zvolil hlásenie stavu z appky ako **jediný** zdroj pravdy. Návrh to
rešpektuje, ale slabinu treba pomenovať priamo, lebo určuje mieru rizika.

**Poradie udalostí je proti tomuto riešeniu.** `NOTIFY_START` príde na server skôr,
než sa appka na telefóne vôbec prebudí. V momente rozhodovania teda appka ešte
nemá čo hlásiť — a práve vtedy sa rozhoduje.

### Obídenie: skúšobné presmerovanie

1. `NOTIFY_START` → server odpovie `redirect` na SIP klapku s **krátkym**
   `return_timeout` (~8 s).
2. PBX zavolá klapku → iPhone dostane VoIP push → appka sa prebudí.
3. Appka prečíta `CXCallObserver.calls`. Ak beží FaceTime hovor, pošle
   `busy = true` na `/state` a hovor odmietne.
4. Po vypršaní `return_timeout` sa scenár vráti na server, ktorý už stav pozná →
   `ivr_play` → `hangup`.

### Ceny tohto obídenia

- **Na telefóne krátko blikne prichádzajúci hovor.** Neodstrániteľné — iOS vyžaduje,
  aby každý VoIP push bol okamžite ohlásený CallKitu, inak systém appku ukončí.
- **Volajúci počuje pár sekúnd vyzváňania** predtým, než začne nahrávka.
- **Stojí na dvoch neoverených predpokladoch:**
  - **T8** — či je `CXCallObserver.calls` čitateľný v PushKit okne na pozadí.
    Zdroje si protirečia. Ak nie je, tento spúšťač nefunguje vôbec.
  - **T17** — či Zadarma po vypršaní `return_timeout` scenár skutočne zopakuje.
    Ak nie, hovor po odmietnutí jednoducho spadne a nahrávka sa neprehrá.

Oba body sa dajú overiť za jedno popoludnie a **treba ich overiť skôr, než sa
postaví appka** — nie až po nej.

---

## 8. Záložná cesta

Navrhnutá tak, aby jej zapnutie **nevyžadovalo zmenu servera**. Rovnaký endpoint
`/state`, len ho volá niekto iný:

| Zdroj | Ako | Cena |
| --- | --- | --- |
| Focus automatizácia | Shortcuts → „Get Contents of URL" na `/state` pri zapnutí a vypnutí režimu sústredenia | 0 ťuknutí, závisí od spoľahlivosti Shortcuts |
| Prepínač v appke | Control Center / Action Button → `AppIntent` → `/state` | 1 ťuknutie, úplne spoľahlivé |

Server sa nemení, mení sa len to, kto pípne. Vďaka tomu je prechod na zálohu
otázkou konfigurácie telefónu, nie prepisovania kódu — a preto sa oplatí postaviť
server ako prvý, nezávisle od výsledku T8 a T17.

---

## 9. Bezpečnosť

- **Overenie podpisu** na `/zadarma/webhook` je povinné (5.2).
- **`/state` chrániť zdieľaným tajomstvom** — kto naň dosiahne, vie ťa odstrihnúť
  od všetkých hovorov.
- **Iba HTTPS.** Webhook nesie čísla volajúcich, `/state` nesie tajomstvo.
- **API kľúč a secret Zadarmy** držať v premenných prostredia, nikdy v repozitári.
- **Nelogovať čísla volajúcich** dlhodobo bez dôvodu — sú to osobné údaje.

---

## 10. Otvorené body

| # | Otázka | Blokuje |
| --- | --- | --- |
| T13 | Prijme Orange presmerovanie na číslo Zadarmy? | **Celý variant** |
| T8 | Je `CXCallObserver.calls` čitateľný v PushKit okne? | Zvolený spúšťač |
| T17 | Zopakuje Zadarma scenár po `return_timeout`? | Zvolený spúšťač |
| T14 | Cena preposlaného úseku podľa paušálu | Ekonomiku |
| T15 | Zachová sa pôvodné číslo volajúceho v `caller_id`? | Logovanie, biele zoznamy |
| T16 | Timeout webhooku `NOTIFY_START` | Návrh servera |
| T18 | Skutočná cena čísla ($4 vs. ~1,60 €) | Ekonomiku |

## 11. Zdroje

- [Zadarma — API interface](https://zadarma.com/en/support/api/)
- [`lib/Webhook/Request.php`](https://github.com/zadarma/user-api-v1/blob/master/lib/Webhook/Request.php) — akcie odpovede
- [`lib/Webhook/NotifyStart.php`](https://github.com/zadarma/user-api-v1/blob/master/lib/Webhook/NotifyStart.php) — polia a podpisový reťazec
- [`lib/Webhook/AbstractNotify.php`](https://github.com/zadarma/user-api-v1/blob/master/lib/Webhook/AbstractNotify.php) — konštanty udalostí
- [`lib/Client.php`](https://github.com/zadarma/user-api-v1/blob/master/lib/Client.php) — `encodeSignature`
- [`lib/Api.php`](https://github.com/zadarma/user-api-v1/blob/master/lib/Api.php) — `getWebhookEvent`, overenie podpisu
- [`examples/webhook.php`](https://github.com/zadarma/user-api-v1/blob/master/examples/webhook.php) — dvojkrokový tok
- [Zadarma — virtuálne čísla Slovensko](https://zadarma.com/en/tariffs/numbers/slovakia/)
- [Zadarma — bezplatná virtuálna PBX](https://zadarma.com/en/support/instructions/pbx/)
