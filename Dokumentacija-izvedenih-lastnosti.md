# 1. Iskanje podatkov
###  1. Iskanje podatkov za testne meritve:
* Namen: priprava podatkov za nadaljno uporabo pri ažuriranju posnetkov
* Zbirale smo zvočne posnetke gasilske, policijske in reševalne sirene, kakor tudi različne šume, ki so prisotni pri vožnji, iz javno dostopnih virov, te smo shranjevale v mapo na OneDrive, katere smo si lahko naložile in uporabljale za meritve

### 2. Iskanje podatkov za 2., 3. in 4. meritve
* Namen: pridobiti čim več podatkov za obdelavo
* Zbirale smo dodatne zvočne posnetke in testne podatke za vsako naslednjo fazo meritev, jih srhanile v OneDrive in jih uporabljale za meritve

***

# 2. Meritve
### Testne meritve
* Namen: iz pridobljenih podatkov ažuriramo različne posnetke, zadale smo si 10 različnih scenarijev:
1. Normalni dan (sončno vreme, brez vetra), normalni promet
1. Normalni dan (sončno vreme, brez vetra), gužva na cesti (hrup drugih avtomobilov, tovornjakov, hupanje itd.)
1. Normalni dan (sončno vreme, brez vetra), se pelješ po samotni cesti
1. Deževni dan, normalni promet
1. Deževni dan, gužva na cesti (hrup drugih avtomobilov, tovornjakov, hupanje itd.)
1. Deževni dan, se pelješ po samotni cesti
1. Vožnja skozi tunel 
1. Vožnja po avtocesti: normalna vožnja po avtocesti
1. Vožnja po avtocesti: kadar je velika kolona, čakamo
1. Čakanje v križišču in krožišču
1. Vožnja po avtocesti: deževen dan
1. Vožnja skozi mesto

* Uporabile smo zvočne posnetke in jih združile v aplikaciji Audacity na podlagi podanih scenarijev

### 2., 3. in 4. meritve
* V nadaljnih meritvah smo dodelale posnetke, uporabile različne posnetke siren in priredile čimvečje število na katerih se bo lahko nevronska mreža učila

***

# 3. Priprava podatkov za strojno učenje: analiza podatkov
### Pretvorba zvočnih posnetkov v MFCC obliko
* Namen: pretvoriti zvočne posnetke v MFFC obliko, saj je bolj primerno za učenje nevronske mreže
* Posnetke smo pretvorile v MFFC obliko s pomočjo kode 

### Zapis intervalov siren v zvočnih posnetkih
* Namen: zapis intervalov siren za lažje učenje nevronske mreže
* Za vsak posnetek posebej smo pribeležile od kdaj do kdaj traja sirena

### Pretvorba intervalov siren v binarno obliko
* Namen: pretvorba podatkov za binarno klasifikacijo z nevronsko mrežo
* Če je v označenem intervalu siren, smo to pretvorile v binarno obliko (prisotna ali ne)
* To smo uporabile za trening nevronske mreže

***

# 4. Priprava sistema za prepoznavo in analiza podatkov
### Posvetovanje in načrtovanje kako graditi CNN
* Namen: razviti načrt za gradnjo konvolucijske nevronske mreže za prepoznavo siren
* Posvetovale smo se kateri pristop bi bil najboljši za določitev arhitekture CNN

### Programiranje CNN
* Namen: implementirati CNN model za prepoznavo zvočnih signalov
* Razvijale smo CNN model z uporabo programskega jezika Python, katerega smo potem trenirale z meritvami za prepoznavo prisotnosti sirene

1.  CNN - dvo-razredna
* Namen: prepozanti ali je sirena prisotna

2.  CNN - štiri- oz. pet-razredna
* Namen: prepoznavati katera sirena je prisotna

### Testiranje CNN
* Namen: testiranje natačnosti CNN pri prepoznavanju siren
* Testirale smo na podatkih,, ki smo si jih pripravile na začetku in beležile natančnost

### Popravi oz. bolj natančno nauči CNN, da pravilno razpozna sirene
* Namen: izboljšati natančnost CNN modela
* Prilagodile smo model in ponovno trenirale, ter preverjale izboljšavo

###  Povezava z aplikacijo Spin (lokacije in čas nastanka intervencij)
* Namen: integracija s Spin-om za pridobitev gasilskih intervencij
* Razvoj API povezave s Spin sistemom, od katerega smo pridobivale informacije o intervencijah v bližini in jih prikazale na grafičnem vmesniku

###  Preverjanje strani sirene
* Namen: določitev smeri, iz katere prihaja zvok sirene
* Razvijale smo algoritem za analizo zvočnih signalov iz več mikrofonov za določitev smeri, ter prikazale na grafičnem vmesniku

***

# 5. Vzpostavitev skupnega okolja oz. arhitekture: priprava sistema za komunikacijo
###  Priprava grafičnega vmesnika
* Namen: uporabniku omogočiti enostaven dostop do informacij
* razvile smo uporabniku prijazen grafični vmesnik do katerega dostopajo preko svojega sistema v avtomobilu, kjer so prikazane vse relevantne informacije o zaznanih sirenah in intrevencijah