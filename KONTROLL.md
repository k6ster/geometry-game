

# CI kontrollimine

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|-------|-----------------|-----------------|----------|
| Korrektne programm | CI läbib kõik sammud. | CI läbis ja programm väljastas `Geometry Game is running!`. | Programm käivitub. |
| süntaksiviga | CI ebaõnnestub süntaksikontrollis ja rakendust ei käivitata. | `Check Python syntax` ebaõnnestus ja `Run application` jäi vahele, Python teatas `SyntaxError: expected ':'`. | funktsiooni definitsioonist puudus koolon. |
| käitusaegne viga | Süntaksikontroll läbib, aga rakenduse käivitamine ebaõnnestub. | Süntaksikontroll läbis ja `Run application` ebaõnnestus teatega `ZeroDivisionError: division by zero`. | jagamine nulliga on syntaktiliselt lubatud, kuid käivitamisel mitte. |
| loogikaviga | CI võib läbida, kuigi arvutuse tulemus on vale. | CI läbis kõik sammud ja programm väljastas `Rectangle area: 9`. | Kood liitis mõõtmed mitte ei korrutanud neid, oige pindala oleks 20. |

## Järeldused

1. CI tuvastab süntaksivea sammus `Check Python syntax` ja käitusaegse vea sammus `Run application`
2. CI ei tuvasta iseenesest loogikaviga, kui programm käivitub edukalt ega anna erindit, kuigi tulemus on vale.
3. Üksustestid kontrollivad arvutuste tulemusi oodatud väärtuste vastu. Näiteks test pindalaga 4 × 5 ootaks tulemust 20 ja tuvastaks vale valemi.

