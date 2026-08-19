# phonetime

Aplikácia pre iOS ktorá počas FaceTime hovoru zabezpečí obsadenie mobilnej telefónnej linky alebo presmerovanie na odkazovač

## Stav

Vo fáze návrhu — kód zatiaľ nevznikol.

Rešerš ukázala, že deliaca čiara nevedie medzi prichádzajúcimi a odchádzajúcimi
hovormi, ale medzi zariadením a sieťou. Na zariadení sa prichádzajúci hovor riadiť
nedá — iOS ho tretej strane nesprístupní. V sieti sa riadiť dá úplne: ak sa
ukončenie čísla presunie do vlastnej cloudovej PBX, o každom hovore rozhoduje
server v reálnom čase.

## Dokumenty

- **[Analýza riešení](docs/analyza-riesenia.md)** — limity iOS API, šesť variantov
  s porovnaním, odporúčaný postup a testovacia matica na overenie na reálnom
  zariadení.
- **[Návrh implementácie](docs/navrh-implementacie.md)** — detailný návrh
  odporúčaného variantu: virtuálna PBX pred mobilným číslom, webhook server
  a iOS aplikácia.
