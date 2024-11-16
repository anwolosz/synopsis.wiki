This page documents various inaccuracies of the sources we've noticed during development. These findings do not significantly impact the goals of [synopticus.org](https://www.synopticus.org).

## Findings

* 🔍 On [bible-researcher.com](https://www.bible-researcher.com/parallels3.html) in section 348. John citation is: 19.25-27. In Synopsis Quattuor Evangeliorum it is 19,24b-27.
* 🔍 [szentiras.hu API](https://szentiras.hu) sometimes contains an unnecessary white space in the end of "szoveg" field. Eg. [Jn1,36/KG](https://szentiras.hu/api/idezet/Jn1,36/KG), [Jn20,16/KNB](https://szentiras.hu/api/idezet/Jn20,16/KNB).
* 🔍 Wrong order of sentences in [szentiras.hu API](https://szentiras.hu) : [Jn19,24/KNB](https://szentiras.hu/api/idezet/Jn19,24/KNB)
* 🔍 [Mt19,4/KNB](https://szentiras.hu/api/idezet/Mt19,4/KNB) no white space after question mark: "<em>‘férfinak és nőnek alkotta őket’</em>?És így szólt:"
* 🔍 [Mk8,18/KNB](https://szentiras.hu/api/idezet/Mk8,18/KNB) no white space after question mark: "hallotok?Nem emlékeztek".
* 🔍 [Mt8,4/KNB](https://szentiras.hu/api/idezet/Mt8,4/KNB) no white space in "papnakés".
* 🔍 [Mk13,14/KNB](https://szentiras.hu/api/idezet/Mk13,14/KNB) no white space in "gyalázatott".
* 🔍 [Lk22,20/KNB](https://szentiras.hu/api/idezet/Lk22,20/KNB) no white space in "szövetségaz".
* 🔍 [Mt12,42/KNB](https://szentiras.hu/api/idezet/Mt12,42/KNB) no white space in "királynőjeföl".
* 🔍 [Lk11,31/KNB](https://szentiras.hu/api/idezet/Lk11,31/KNB) no white space in "királynőjefelkel".
* 🔍 [Jn19,32/KNB](https://szentiras.hu/api/idezet/Jn19,32/KNB) no white space in "keresztrefeszítettnek". Inaccuracy in physical book too.
* 🔍 [Lk21,21/KNB](https://szentiras.hu/api/idezet/Lk21,21/KNB) no white space in "ottlévők". Inaccuracy in physical book too.
* 🔍 [Mk10,17/KNB](https://szentiras.hu/api/idezet/Mk10,17/KNB) no white space in "térdreesett". Inaccuracy in physical book too.
* 🔍 [Lk1,25/KNB](https://szentiras.hu/api/idezet/Lk1,25/KNB) no white space in "rámtekintett". Inaccuracy in physical book too.
* 🔍 [Mt4,13/KNB](https://szentiras.hu/api/idezet/Mt4,13/KNB) no white space in "tengermenti". Inaccuracy in physical book too.
* 🔍 [Mt5,8/KNB](https://szentiras.hu/api/idezet/Mt5,8/KNB) no white space in "tisztaszívűek". Inaccuracy in physical book too.
* 🔍 [Mt5,20/KNB](https://szentiras.hu/api/idezet/Mt5,20/KNB) no white space in "igazvoltotok". Inaccuracy in physical book too.
* 🔍 [Mt6,1/KNB](https://szentiras.hu/api/idezet/Mt6,1/KNB) no white space in "igazvoltotokat". Inaccuracy in physical book too.
* 🔍 [Lk9,58/KNB](https://szentiras.hu/api/idezet/Lk9,58/KNB) typo in "odujuk". Inaccuracy in physical book too.
* 🔍 [Lk3,17/KNB](https://szentiras.hu/api/idezet/Lk3,17/KNB) typo in "magtárjába". Inaccuracy in physical book too.
* 🔍 [Mk1,26/KNB](https://szentiras.hu/api/idezet/Mk1,26/KNB) typo in "össze-vissza". Inaccuracy in physical book too.
* 🔍 [Mk9,26/KNB](https://szentiras.hu/api/idezet/Mk9,26/KNB) typo in "össze-vissza". Inaccuracy in physical book too.
* 🔍 [Lk9,42/KNB](https://szentiras.hu/api/idezet/Lk9,42/KNB) typo in "össze-vissza". Inaccuracy in physical book too.
* 🔍 [Mk2,17/KNB](https://szentiras.hu/api/idezet/Mk2,17/KNB) double white space between words "egészségeseknek" and "kell".
* 🔍 [Mk3,26/KNB](https://szentiras.hu/api/idezet/Mk3,26/KNB) double white space between words "a" and "sátán".
* 🔍 [Mt13,5/KNB](https://szentiras.hu/api/idezet/Mt13,5/KNB) double white space between words "helyre" and "estek".
* 🔍 [Lk18,29/KNB](https://szentiras.hu/api/idezet/Lk18,29/KNB) double white space between words "testvéreit" and "vagy".
* 🔍 [Jn11,11/KNB](https://szentiras.hu/api/idezet/Jn11,11/KNB) double white space between words "A" and "barátunk".
* 🔍 [Mt19,5/KNB](https://szentiras.hu/api/idezet/Mt19,5/KNB) unnacessary whitespace before ".".
* 🔍 [Lk21,9/KNB](https://szentiras.hu/api/idezet/Lk21,9/KNB) unnacessary whitespace before ";".
* 🔍 [Mt4,7/KNB](https://szentiras.hu/api/idezet/Mt4,7/KNB) "‘Ne kísértsd az Urat, Istenedet‘" should be closed with "’".
* 🔍 General recommendation to KNB on [szentiras.hu API](https://szentiras.hu): Do not considered xml tags as white space. Eg. if xml tags are white spaces [Mt19,5/KNB](https://szentiras.hu/api/idezet/Mt19,5/KNB) contains (not needed) double white space.
* 🔍 General recommendation to KNB on [szentiras.hu API](https://szentiras.hu): Integrate {} quotes from physical book consistently. Eg. [Lk1,48/KNB](https://szentiras.hu/api/idezet/Lk1,48/KNB) and [Mt8,4/KNB](https://szentiras.hu/api/idezet/Mt8,4/KNB) both contains {} quote in physical book, but only the first one does in API.
* 🔍 [Jn21,1/KNB](https://szentiras.hu/api/idezet/Jn21,1/KNB) "Tibériási". Should it be "Tibériás" or "tibériási"?
* 🔍 [Mk9,23/SZIT](https://szentiras.hu/api/idezet/Mk9,23/SZIT) "?…" presented in API instead of "…?" in physical book.
* 🔍 [Mk8,18/SZIT](https://szentiras.hu/api/idezet/Mk8,18/SZIT) typo in "hallottok". Inaccuracy in physical book too.
* 🔍 [Jn16,17/SZIT](https://szentiras.hu/api/idezet/Jn16,17/SZIT) typo in "taníványok". Inaccuracy in physical book too.
* 🔍 [Jn18,23/SZIT](https://szentiras.hu/api/idezet/Jn18,23/SZIT) typo in "bizonyonyítsd". Inaccuracy in physical book too.
* 🔍 [Lk10,33/SZIT](https://szentiras.hu/api/idezet/Lk10,33/SZIT) the only verse here "szamariai" written instead of "szamáriai".
* 🔍 [Jn13,13/KG](https://szentiras.hu/api/idezet/Jn13,13/KG) unnacessary whitespace before ".".
* 🔍 KG unify usage of Judea/Júdea. The ratio is ~3 : 43 to Júdea.
* 🔍 KG unify usage of Nátánael/Nátánáel. Based on the Greek script this name should be written similarly.
* 🔍 EU Mt9,6 the only verse what contains en dash. All other verses contains hyphen. Compare with EU Mk2,10.

## Legend
🔍 : Publisher not notified

⏳ : Publisher notified, but not responded

✔️ : Publisher responded, corrective actions taken

❌ : Publisher responded, rejection received