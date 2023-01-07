Seaborn
•	Seaborn yra duomenų vizualizacijos biblioteka.
•	Ji sukurta Matplotlib pagrindu.
•	Stilistiškai kiek išbaigtesnė už Matplotlib.
•	Labai gerai veikia su pandas DataFrame'ais.
•	Labai plačiai naudojama duomenų analizėje.
•	Dokumentaciją rasite čia.
diegiasi conda install seaborn, arba pip install seaborn
In [2]:
import pandas as pd
import matplotlib as plt
import seaborn as sns
In [3]:
%matplotlib inline
Dažnai duomenų analizės bibliotekos turi integruotus dataset'us, demonstraciniams tikslams. Pasinaudokime vienu iš jų:
In [4]:
tips = sns.load_dataset('tips')
In [5]:
tips.head()
Out[5]:
	total_bill	tip	sex	smoker	day	time	size
0	16.99	1.01	Female	No	Sun	Dinner	2
1	10.34	1.66	Male	No	Sun	Dinner	3
2	21.01	3.50	Male	No	Sun	Dinner	3
3	23.68	3.31	Male	No	Sun	Dinner	2
4	24.59	3.61	Female	No	Sun	Dinner	4
In [6]:
tips.shape
Out[6]:
(244, 7)
Pasiskirstymo histogramos
Jų pagalba matysime, koks yra kokio nors vieno rodiklio pasiskirstymas.
In [7]:
sns.distplot(tips['total_bill'])
Out[7]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f4e1f0f3898>
 
'![image](https://user-images.githubusercontent.com/121509033/211155850-de9f0927-eddb-47cd-9f09-bc794c68da59.png)'

parametras kde gali nuimti lijiną, o parametras bins padidinti stulpelių skaičių.
In [8]:
sns.distplot(tips['total_bill'], kde=False, bins=20)
Out[8]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f4e1ed27518>
 
'![image](https://user-images.githubusercontent.com/121509033/211155867-f20e1d40-b989-4b47-b742-2aa4a6b56bee.png)'

Matome kad dažniausiai sąskaitos išrašomos tarp 10 ir 20$.
.jointplot()
In [9]:
sns.jointplot(x='total_bill', y='tip', data=tips)
Out[9]:
<seaborn.axisgrid.JointGrid at 0x7f4e1ed60278>
 
![image](https://user-images.githubusercontent.com/121509033/211155886-0a16218c-1076-4f70-a0ee-c0c3211b4a4c.png)

Matome, koks yra sąntykio tarp 'total_bill' ir 'tip' pasiskirstymas. Pagrindiniame lange yra sklaidos diagrama, o iš dešinės ir viršuje - tos pačios histogramos, iš kurių sukombinavome rezultatą.
Rezultatą galime koreguoti su parametru kind:
In [10]:
sns.jointplot(x='total_bill', y='tip', data=tips, kind='hex')
Out[10]:
<seaborn.axisgrid.JointGrid at 0x7f4e1eb9af28>
 
![image](https://user-images.githubusercontent.com/121509033/211155910-113cba77-a9d4-4e3e-9e78-a7cebf040955.png)

reikšmė 'reg' stengiasi nubrėžti mums liniją, kuri atspindėtų tendenciją.
In [11]:
sns.jointplot(x='total_bill', y='tip', data=tips, kind='reg')
Out[11]:
<seaborn.axisgrid.JointGrid at 0x7f4e1ea19828>
 
![image](https://user-images.githubusercontent.com/121509033/211155926-4910d31d-d78d-43b8-aba3-10c7ac01450e.png)

taip pat galime naudoti kind su 'kde' reikšme. Tokiu atveju matysime didžiausio tankio zonas:
In [12]:
sns.jointplot(x='total_bill', y='tip', data=tips, kind='kde')
Out[12]:
<seaborn.axisgrid.JointGrid at 0x7f4e1e02a160>
 
![image](https://user-images.githubusercontent.com/121509033/211155938-27994a39-8619-407b-9de8-f6b20a6f6c5b.png)

.scatterplot()
parametruose nurodžius ašis ir šaltinį, nubrėžia mums sklaidos diagramą.
In [13]:
sns.scatterplot('tip', 'total_bill', data=tips)
Out[13]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f4e1d1c39e8>
 
![image](https://user-images.githubusercontent.com/121509033/211155950-51056e67-d364-4098-8a27-23be24548245.png)

Parametruose taip pat galima nurodyti hue ir size reikšmes:
In [16]:
sns.scatterplot('tip', 'total_bill', data=tips, hue='sex', size='size')
Out[16]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f4e1cfe1898>
 
![image](https://user-images.githubusercontent.com/121509033/211155963-329fbdf8-cdbc-48c1-b360-24849d0f4d75.png)

.pairplot()
duoda mums visas įmanomas pasiskirstymo kombinacijas lentelėje:
In [20]:
sns.pairplot(tips)
Out[20]:
<seaborn.axisgrid.PairGrid at 0x7f2c0808f470>
 
![image](https://user-images.githubusercontent.com/121509033/211155976-214b6cfc-3978-4d8e-a119-33e762b3c496.png)

pvz, dešinys-apatinis grafikas yra ne kas kita, kaip:
In [17]:
sns.scatterplot(x='total_bill', y='size', data=tips)
Out[17]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f4e1d0067f0>
 
![image](https://user-images.githubusercontent.com/121509033/211155989-9dbb790c-6421-47b1-a5f4-f0f91a092d33.png)

parametras hue išskiria kategorines reikšmes, o diag_kind šiuo atveju nurodo, kad įstrižainėje norime matyti ne linijas, o histogramas pvz.:
In [21]:
sns.pairplot(tips, hue='sex', diag_kind='hist')
Out[21]:
<seaborn.axisgrid.PairGrid at 0x7f4e1c238b70>
 
![image](https://user-images.githubusercontent.com/121509033/211156001-1909e487-f6ac-4b06-a6a7-d9fb22dfeda0.png)

Turime skirtingų spalvų taškus, kur oranžinė spalva reprezentuoja moteris.
Kategorizavimo histogramos
.barplot() išskirsto kategorijas pagal kurį nors rodiklį ir leidžia tam rodikliui taikyi kokią nors funkciją:
In [36]:
sns.barplot(x='sex', y='total_bill', data=tips)
Out[36]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f2c0106e630>
 
![image](https://user-images.githubusercontent.com/121509033/211156023-58f45b3d-a603-406a-b407-580eb2fc859e.png)

Jeigu mes nenurodome, kokia ta funkcija, numatyta reikšmė yra vidurkis. Taigi šiame pavyzdyje matome sąskaitos vidurkių pasiskirstymą tarp lyčių. Jeigu norime nurodyti vidurkį, turime naudoti estimator parametrą, pvz.:
In [43]:
sns.barplot(x='sex', y='total_bill', data=tips, hue='day', estimator=sum)
Out[43]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f2c00e42198>
 
![image](https://user-images.githubusercontent.com/121509033/211156033-e4d3f550-ba21-4774-90ac-e93944d73aba.png)

Šiuo atveju matome bendras sumas. Taip pat panaudojome hue, tokiu būdu rezultatą išskirstydami savaitės dienomis. Nekreipkite dėmesio į juodas linijas, jos yra error bars, rodo statistinį skaičiavimo patikimumą, ir nėra mums aktualios. Norint jas išjungti, parametruose nurodykite ci=False
.countplot() tiesiog suskaičiuoja kategorijas:
In [45]:
sns.countplot(x='smoker', data=tips)
Out[45]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f2c00ddcf98>
 
![image](https://user-images.githubusercontent.com/121509033/211156044-637cba4a-2348-40b8-9134-528402c2d9eb.png)

In [49]:
tips.head()
Out[49]:
	total_bill	tip	sex	smoker	day	time	size
0	16.99	1.01	Female	No	Sun	Dinner	2
1	10.34	1.66	Male	No	Sun	Dinner	3
2	21.01	3.50	Male	No	Sun	Dinner	3
3	23.68	3.31	Male	No	Sun	Dinner	2
4	24.59	3.61	Female	No	Sun	Dinner	4
.boxplot() - stačiakampės diagramos
In [53]:
sns.boxplot(x='smoker', y='total_bill', data=tips)
Out[53]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f2c00a17860>
 
![image](https://user-images.githubusercontent.com/121509033/211156055-95999a8a-98b1-4b1d-9b06-5dfd468cfd46.png)

Kas yra boxplot (stačiakampė diagrama)? Iš esmės tai į ketvirtadalius sugrupuota informacija. Mūsų pavyzdyje matosi, kad rūkalių viršutinis ketvirtadalis maistui išleido nuo ~28 iki ~46, kai tuo tarpu nerūkančiųjų viršutinis ketvirtadalis išleido nuo ~24 iki ~37. Taškai viršuje yra išimtys. Jie pasitaiko per retai, kad būtų įtraukti į ketvirtadalius.
 
![image](https://user-images.githubusercontent.com/121509033/211156076-c2a06324-3885-4f34-bede-cbeb7526c436.png)

Šis paveikslėlis paaiškina boxplot atvaizdavimą.
.heatmap()
pandas turi metodą, kuris parodo skaičių koreliacijas lentelėje:
In [56]:
koreliacijos = tips.corr()
In [57]:
koreliacijos
Out[57]:
	total_bill	tip	size
total_bill	1.000000	0.675734	0.598315
tip	0.675734	1.000000	0.489299
size	0.598315	0.489299	1.000000
čia turime koreliacijų matricą. Ji rodo, kaip skirtingi kintamieji tarpusavyje koreliuoja. Kad būtų lengviau skaityti, atsispausdinkime vizualizaciją (mozaikinę diagramą):
In [81]:
sns.heatmap(koreliacijos, annot=True)
Out[81]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f2bf027e278>
 
![image](https://user-images.githubusercontent.com/121509033/211156096-57b6e941-7119-4709-b015-fd3b58b40e46.png)

.FacetGrid()
.FacetGrid() leidžia susikurti tinklelį, kurį vėliau reikės užpildytyi diagramomis. Pvz.:
In [22]:
sns.FacetGrid(data=tips, col='time', row ='smoker')
Out[22]:
<seaborn.axisgrid.FacetGrid at 0x7f4e1657e668>
 
![image](https://user-images.githubusercontent.com/121509033/211156116-c3de9884-bfa3-421e-9f1f-1f74e1e4dfde.png)

O pats užpildymas atrodo taip:
In [23]:
g = sns.FacetGrid(data = tips, col='time', row='sex')
g.map(sns.scatterplot, 'tip', 'total_bill')
Out[23]:
<seaborn.axisgrid.FacetGrid at 0x7f4e1657e400>
 
![image](https://user-images.githubusercontent.com/121509033/211156123-ab568fc7-555f-4aae-bc8c-70a289b2fe5d.png)

Taip išskirstėme atvaizdavimą į keturias diagramas. Vienoje pavaizduotos moterys per pietus, kitoje moterys per vakarienę ir t.t.
Stilius ir spalvos
.set_style()
Seaborn leidžia nustatyti stilių su .set_style() metodu. Į parametrus reikia įkelti vieną iš šių reikšmių - darkgrid, whitegrid, dark, white, ticks.
In [65]:
sns.set_style('darkgrid')
sns.barplot(x='sex', y='total_bill', data=tips, hue='day', estimator=sum)
Out[65]:
<matplotlib.axes._subplots.AxesSubplot at 0x7f2c001622e8>
 
![image](https://user-images.githubusercontent.com/121509033/211156139-836751d1-8531-4d0b-8e07-f5d787ef2bdd.png)

.despine()
Nuima viršutinį ir dešinį rėmą.
In [24]:
sns.set_style('whitegrid')
sns.barplot(x='sex', y='total_bill', data=tips, hue='day', estimator=sum)
sns.despine()
 
![image](https://user-images.githubusercontent.com/121509033/211156152-81b169d8-3bc3-499e-95d1-c696a2442280.png)

palette parametras
leidžia pasirinkti vieną iš paruoštų naudoti spalvų palečių. Jas rasite čia. Kai kurie metodai nepriima parametro palette, tuomet reikia bandyti tas pačias reikšmes nurodyti į cmap parametrą
In [25]:
sns.set_style('white')
sns.barplot(x='sex', y='total_bill', data=tips, hue='day', estimator=sum, palette='cividis')
sns.despine()
 
![image](https://user-images.githubusercontent.com/121509033/211156163-a5a76fbc-b211-4ee3-842e-d69fb9db5291.png)

Rekomendacija: pasitikrinti galimus įvairių metodų parametrus galite kursoriui mirksint skliaustelių viduje, spaudžiant Shift+Tab. Nevenkite eksperimentuoti :)

