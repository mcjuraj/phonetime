# phonetime

Aplikácia pre iOS ktorá počas FaceTime hovoru zabezpečí obsadenie mobilnej telefónnej linky alebo presmerovanie na odkazovač

## Stav

Vo fáze analýzy — kód zatiaľ nevznikol.

Rešerš iOS API ukázala, že vec sa rozpadá na dve otázky s opačnými odpoveďami.
Prichádzajúci hovor — operátorský aj FaceTime — sa zachytiť ani zrušiť nedá,
systém ho tretej strane nesprístupní. Odchádzajúci hovor naopak áno: od iOS 18.2
sa appka môže stať predvolenou aplikáciou na telefonovanie a získať tak oficiálny
hook na začiatok hovoru. Samotné prepnutie dostupnosti v oboch prípadoch robí
presmerovanie na strane operátora.

**→ [Analýza riešení](docs/analyza-riesenia.md)** — limity iOS API, štyri varianty
riešenia s porovnaním, odporúčaný postup a testovacia matica na overenie na
reálnom zariadení.
