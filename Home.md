### [TIIMILIIKMED](https://github.com/taidopurason/veebileht/wiki/Tiimiliikmed) | [VÄLJAKUTSED](https://github.com/taidopurason/veebileht/wiki/V%C3%A4ljakutsed-t%C3%B6%C3%B6-teostamisel) | [VEEBILEHT](https://taidopurason.github.io/veebileht/)

***

## LÜHITUTVUSTUS
Meie veebileht tutvustab Belouzov-Zhabotinsky rekatsiooni ning loob kasutajale võimaluse vaadata selle ülimalt keerulise reaktsiooni lihtsat ja elegantset simulatsiooni ja mõjutada tulemust parameetrite kaudu. 

***

## KIIRE ÜLEVAADE ALGORITMIST

Kuigi reaktsiooni tegelik mehhanism on väga keeruline, koosnedes 80 sammust, annab 3-sammuline idealiseeritud mudel sellele visuaalselt küllaldaselt sarnase tulemuse.

#### Selles mudelis koosneb reaktsioon järgmisest 3 etapist:

**1.** _A_ + _B_  →  2 _A_

**2.** _B_ + _C_  →  2 _B_

**3.** _C_ + _A_  →  2 _C_

_kus A, B, C on mingid reaktsioonis esinevad ained, mille kontsentratsioonid on antud kujul [A], [B], [C]._

#### Ajahetkel t+1 kontsentratsioonide leidmine:
[A]<sub>t+1</sub> = [A]<sub>t</sub> + [B]<sub>t</sub>⋅k<sub>1</sub> - [C]<sub>t</sub>⋅k<sub>3</sub>

[B]<sub>t+1</sub> = [B]<sub>t</sub> + [C]<sub>t</sub>⋅k<sub>2</sub> - [A]<sub>t</sub>⋅k<sub>1</sub>

[C]<sub>t+1</sub> = [C]<sub>t</sub> + [A]<sub>t</sub>⋅k<sub>3</sub> - [B]<sub>t</sub>⋅k<sub>2</sub>

_kus k<sub>n</sub> tähistab vastava reaktsiooni kiiruskonstanti, mida saab kasutaja lehel ka muuta. Visuaalselt reaalsusega kõige sarnasema tulemuse annavad väärtused k<sub>1</sub> = 1.2, k<sub>2</sub> = 1, k<sub>3</sub> = 1._

Algoritmis on igal pikslil oma [A], [B] ja [C] väärtused, mis esialgu genereeritakse juhuslikult, kuid hiljem tekib eelpool näidatud reeglite kaudu juhuslikkusest tegelikule reaktsioonile sarnane pilt. Et saada järgmise kaadri (ajahetk t+1) pilt võetakse pikslile vastavaks kontsentratsiooniks ajahetkel t selle piksli ja tema 3x3 ümbruse kontsentratsioonide keskmine (tähistame a, b, c) ja viiakse arvutused läbi selle väärtusega.

Uus valem näeks välja järgmine:

[A]<sub>t+1</sub> = a<sub>t</sub> + b<sub>t</sub>⋅k<sub>1</sub> - c<sub>t</sub>⋅k<sub>3</sub>

[B]<sub>t+1</sub> = b<sub>t</sub> + c<sub>t</sub>⋅k<sub>2</sub> - a<sub>t</sub>⋅k<sub>1</sub>

[C]<sub>t+1</sub> = c<sub>t</sub> + a<sub>t</sub>⋅k<sub>3</sub> - b<sub>t</sub>⋅k<sub>2</sub>

#### ALLIKAS
[Turner, A.; (2009) A simple model of the Belousov-Zhabotinsky reaction from first principles](http://discovery.ucl.ac.uk/17241/)