Regular expression arba regex yra simbolių seka, kurios pagalba kuriame paieškos tekste šablonus. Ši technika nėra išskirtinai susijusi su Python ar kuria kita kalba. Tuo pačiu tai yra greičiausias būdas sutikrinti, ar suvesta informacija atitinka standartus (pvz. email), surasti kažkokias atkarpas tekste ir pan pobūdžio užduotims vykdyti.
[www.pythex.org](http://www.pythex.org/) - svetainė, kurioje galima praktikuotis, tikrinti savo regex šablonus. Pvz. įvedus vieną raidę a, regex išgaudo visas raides tikrinamame tekste.
 
![image](https://user-images.githubusercontent.com/121509033/211146959-e949f080-d655-4cb9-8772-ac476270f05f.png)

įvedus žodį rodo, surandami visi žodžiai 'rodo':
![image](https://user-images.githubusercontent.com/121509033/211146971-6d473faf-27a6-4593-938f-6442080032cb.png)

 
regex'as turi savo sintaksę, kurios pagalba galime apsibrėžti pačias įvairiausias paieškos tekste užklausas.
•	\d skaičius
•	\D neskaičius
•	\s tuščias tarpas (whitespace) [ \t\n\r\f\v] (space, tab, newline, ir pan.)
•	\S ne tuščias tarpas - viskas, kas ne tarpas.
•	\w alphanumeric: [0-9a-zA-Z_] - skaičiai nuo 0 iki 9, didžiosios ir mažosios raidės A-Z, simbolis '_'. UTF simboliai nėra alphanumeric.
•	\W viskas, kas nėra prieš tai išvardintame punkte.
•	. bet koks simbolis išskyrus eilutėspabaigos simbolį
pabandykime tiesiog įvesti \w:
![image](https://user-images.githubusercontent.com/121509033/211146980-a2d38917-449b-4164-a655-2e00326dcd77.png)

 
Rezultate matome, kad išrinktos visos alphanumeric reikšmės. Deja, UTF-8 simboliai nepakliūna į šią kategoriją, todėl lietuviškos raidės neišgaudytos. Vėliau aptarsime, kaip šitą problemą apeiti. Tarpus galime išrankioti su \s, skaičius su \d. Jeigu norime išgaudyti ir tarpus ir skaičius, naudojame loginį 'arba' simbolį '|':
 
![image](https://user-images.githubusercontent.com/121509033/211146986-b3b5cf34-c316-4870-b14f-49f799b81bc5.png)

svarbi regex sintaksės dalis yra vadinami Quantifiers. Jų pagalba šablone nustatome, kiek kartų simbolis atsikartoja šablone:
•	+ Vieną ar daugiau kartų
•	{x} Lygiai x kartų
•	{x,y} Nuo x iki y kartų
•	{x,} x arba daugiau kartų
•	* Nulį ar daugiau kartų
•	? kartą, arba nei karto (optional)
Tarkime, iš duoto teksto norime ištraukti '(2017 m.)':
 
![image](https://user-images.githubusercontent.com/121509033/211146997-686d3389-874b-446a-affd-d9b63a4ba242.png)

•	Panagrinėkime - ( ištraukia skliaustelį, kadangi skliaustelis regex'o sintaksėje turi paskirtį, prieš jį naudojame escape simbolį '\'.
•	Toliau turim \d+. Reiškia skaičius gali atsikartoti vieną ir daugiau kartų.
•	Paskui eina tarpas - \s.
•	raidei m pagauti panaudojome \w.
•	'.)' kombinacija yra du NE alphanumerical simboliai, tiesiog panaudojome \W{2}
Turėkite omenyje, kad nėra vieno varianto šiai užduočiai atlikti, galime naudoti, pvz. \W\d{4}\s?m\W{1,2}. Arba tiesiog \(2017 m\.\). Viskas priklauso nuo to ar ieškome daugiau šablono (pattern), ar konkrečios atkarpos.
Arba, tarkime mums prireikė visų keturženklių skaičių. Atkreipkite dėmesį, metai užrašomi be tarpo, pvz. 2017, o kiti keturženkliai su pvz. 1 034.
 
![image](https://user-images.githubusercontent.com/121509033/211147030-e370651f-caf2-42d5-bd00-5c5fed94fbe4.png)

Laužtiniai skliaustai naudojami simbolių, kurie priklauso juose nurodytai grupei, paieškai. Tarkime [A-Za-z0-9] išrinks didžiąsias raides, mažąsias raides ir skaičius nuo 0 iki 9. [ąčęėįšųūž] išrankios lietuviškas raides, o, pvz, [\wąčęėįšųūž]+ išrinks visus žodžius ir skaičius lietuviškame tekste. (iš tiesų, Python'e paprasčiau su unicode simboliais, o šiame puslapyje geriau su angliškais tekstais praktikuotis).
 
![image](https://user-images.githubusercontent.com/121509033/211147045-4a57cf7b-e6d3-42c0-b425-6dc6aa92927c.png)

Dar šiek tiek sintaksės:
•	^ - ieško šablono tik iš eilutės pradžios (* Naudojamas laužtiniuose skliaustuose turi reikšmę NOT)
•	$ - ieško šablono tik iš eilutės pabaigos
•	\b - žodžio ribos simbolis
Pvz.:
 
![image](https://user-images.githubusercontent.com/121509033/211147060-3474d29b-b3de-4b39-8d25-94efe0e3a616.png)

Šiuo atveju mūsų regex'as pasigauna abudu keturženklius. Jeigu mes norėtumėm, kad pasigautų tik pirmąjį, kuris nesiriboja su kitais simboliais, prieš ir po naudotumėm \b:
 
![image](https://user-images.githubusercontent.com/121509033/211147072-ed563591-990f-4ae9-ba99-86103542e321.png)

Jeigu mums prireiktų atkarpos 'blablabla', tai tiesiog suvedus tai į šabloną, mums išrinks visas blablabla. Tačiau, prireikus tokios, kuri nesiriboja su jokiais kitais žodžiais, reikia daryti taip:
 
![image](https://user-images.githubusercontent.com/121509033/211147080-a4fa4f9a-026b-45a1-a475-68e47a45133d.png)

Jeigu mus domina žodis, kuriuo prasideda eilutė, rašome taip:
 
O simbolių kombinacijas eilutės pabaigoje išrenkame taip:
 
![image](https://user-images.githubusercontent.com/121509033/211147103-56436cce-d10e-4b80-8f68-d4b503d0e382.png)

![image](https://user-images.githubusercontent.com/121509033/211147090-ab2d90d3-861d-4b06-80fa-007f6d458385.png)

Paskutinė sintaksės porcija:
•	| - loginis 'arba'
•	() - grupavimas
Pvz.:
 
![image](https://user-images.githubusercontent.com/121509033/211147112-7ba93a81-2b8b-4043-b1d5-bff816ee69ea.png)

Panagrinėkime šabloną (Mr.|Mrs.)\s([A-Z\w]+\s[A-Z\w]+):
•	(Mr.|Mrs.) - ieško Mr. ARBA Mrs. Vienas iš dviejų.
•	\s - tarpas
•	([A-Z]\w+\s[A-Z]\w+) - Ieško dviejų žodžių, prasidedančių didžiąja raide, atskirtų vienu tarpu.
paveikslėlyje atkreipkite dėmesį į Match Captures skiltį. Matome, kad rezultatas išskirstytas į grupes, t.y. 1. kreipinys 2. Vardas Pavardė, nes jos išskirtos skliausteliuose. Programuojant Python aplinkoje galėsime skirstyti užklausos rezultatus pagal grupes.