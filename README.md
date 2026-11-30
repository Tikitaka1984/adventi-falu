# Adventi falu

Bejárható, nagyítható 3D karácsonyi falu adventi naptárként, 24 házikóval. December 1-jétől minden nap egy újabb házikó ajtaja nyílik ki; bent pergamentekercsen olvasható egy rövid szöveg a karácsony történetéről, szokásairól és érdekességeiről.

## Használat

- Diákoknak: a fő link. A házak a szerver ideje szerint (Europe/Budapest) nyílnak, előre nem nyithatók ki.
- Tanári előnézet: a link végére `#tanar` kerül, ekkor megjelenik a „Tanári előnézet” gomb, amellyel minden ház kinyitható.
- Zene és hangok: a jobb felső gombbal kapcsolható be (közkincs dallamok, a böngészőben előállítva).

## Technikai adatok

- Egyetlen statikus fájl: `index.html` (three.js 0.128 a jsDelivr CDN-ről).
- Az elolvasott tekercseket a böngésző helyben tárolja (localStorage).
- Tesztidőszakhoz az `index.html`-ben a `TESZT` állandó `true` értékre állítható; ekkor az előnézet gomb mindenkinek látszik.
