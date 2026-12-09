# TMÍ vöruráðgjafi

Einföld vefsíða (ein HTML skrá, engin uppsetning) sem tekur við lágmarksupplýsingum um viðskiptavin
(kennitala eða aldur, hjúskaparstaða, börn, laun, staða, nokkrir áhættuþættir) og raðar vörum eftir því
hversu vel þær henta, með rökum („Af hverju“) og atriðum til að athuga.

- Engin gögn eru vistuð eða send; allt reiknast í vafranum.
- Opnaðu `index.html` í Safari/Chrome, eða settu upp sem Mac forrit úr Claude artifact.

## Vörur
Í dag: Allianz — Líftrygging (Risiko Leben), Líftrygging með söfnun (Leben), Viðbótarlífeyrir,
Tilgreind séreign, Lífeyrisviðauki (Renten), Barnasparnaður. Reglurnar byggja á kynningarefni Allianz 2025.

## Bæta við vöru (AXIS, Vörður …)
Allar vörur eru í fylkinu `VORUR` í `index.html`. Afritaðu færslu, breyttu `nafn`, `thgf`, `veitandi`,
`undirt`, `solup` og skrifaðu reglurnar í `meta(c)`, sem skilar `{ s: 0–100, af: [...], ath: [...] }`
eða `{ burt: 'ástæða' }` ef varan á ekki við.
