Aceasta este o simulare in care calculatorul joaca singur. Simuleaza o arena in care mai multi "agenti" trebuie sa
supravietuiasca pana cand va ramane unul singur.

Coloana X arata liniile de la 1 la 15.
Coloana Y arata coloanele de la 1 la 15.
Aceasta este o harta de 15x15=225 de locuri.

Locurile neocupate sunt numerotate cu 0.

Locurile ocupate de un "agent" / "jucator" sunt numerotate : pozitiv. De la 1 la 20.
Locurile ocupare de un "item" / "obiect" sunt numerotate : negativ. De la -1 la -15.

Agentii sunt de 3 tipuri.
Itemele sunt de 3 tipuri.

Fiecare tip de agent are viata, damage si viteza diferita.
Fiecare tip de item ofera un avantaj de viata/damage/viteza sau poate sa iti ofere damage si sa iti scada din viata.

In fiecare runda, fiecare agent se va deplasa in functie de viteza pe care o are, intr-o directie aleatorie pe o alta
locatie. Daca va este un item pe acea pozitie, va fi luat, daca este un alt agent, va fi o confruntare intre acestia.


Harta initiala  arata astfel:
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   2   0   0   0   0   0   19  0   13  0   0

 2  |   0   0   0   0   0   0   0   0   -11 0   0   0   4   0   0

 3  |   0   0   0   0   0   0   0   0   -5  0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   -14 0   -8  7   5   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   10  0   0   0

 6  |   0   0   -2  -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   1   -7  16  11  0   0   0   0

 8  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

 9  |   0   0   0   -13 0   0   0   0   0   0   0   17  18  0   0

10  |   0   0   0   0   0   0   12  0   14  0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   -3  0   0   0   0   0   0   15  0   0

13  |   0   0   0   0   0   0   0   0   0   0   3   0   0   0   0

14  |   0   0   0   0   0   0   0   8   0   0   0   0   0   0   0

15  |   0   6   0   0   0   0   0   0   0   0   9   -4  0   0   0

Agentul: 1 paseste pe linia: 5 si coloana: 10
Agentul: 2 paseste pe linia: 3 si coloana: 5
Agentul: 3 paseste pe linia: 12 si coloana: 11
Agentul: 4 paseste pe linia: 4 si coloana: 11
O lupta a avut loc intre agentul: 4 si agentul: 7
Agentul: 4 a castigat lupta si a ramas cu : 10 viata
Agentul: 5 paseste pe linia: 6 si coloana: 10
Agentul: 6 paseste pe linia: 14 si coloana: 3
Agentul: 8 paseste pe linia: 14 si coloana: 9
Agentul: 9 paseste pe linia: 14 si coloana: 12
Agentul: 10 paseste pe linia: 5 si coloana: 11
Agentul: 11 paseste pe linia: 8 si coloana: 11
Agentul: 12 paseste pe linia: 10 si coloana: 8
Agentul: 13 paseste pe linia: 1 si coloana: 12
Agentul: 14 paseste pe linia: 11 si coloana: 9
Agentul: 15 paseste pe linia: 12 si coloana: 14
Agentul: 16 paseste pe linia: 7 si coloana: 9
 Item-ul -7 a fost gasit de agentul: 16 si are damage: 75 , viata : 50 si viteza 3
Agentul: 17 paseste pe linia: 8 si coloana: 13
Agentul: 18 paseste pe linia: 9 si coloana: 12
Agentul: 19 paseste pe linia: 2 si coloana: 10
Agentul: 20 paseste pe linia: 8 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   13  0   0   0

 2  |   0   0   0   0   0   0   0   0   -11 19  0   0   0   0   0

 3  |   0   0   0   0   2   0   0   0   -5  0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   -14 0   -8  4   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   1   10  0   0   0   0

 6  |   0   0   -2  -9  0   0   0   -15 0   5   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   16  0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   20  0   0   11  0   17  0   0

 9  |   0   0   0   -13 0   0   0   0   0   0   0   18  0   0   0

10  |   0   0   0   0   0   0   0   12  0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   14  0   0   0   0   0   0

12  |   0   0   0   0   0   -3  0   0   0   0   3   0   0   15  0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   6   0   0   0   0   0   8   0   0   9   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   -4  0   0   0

Agenti in viata : 19
Iteme pe harta : 14

Agentul: 1 paseste pe linia: 3 si coloana: 10
Agentul: 2 paseste pe linia: 4 si coloana: 5
Agentul: 3 paseste pe linia: 14 si coloana: 11
Agentul: 4 paseste pe linia: 5 si coloana: 11
O lupta a avut loc intre agentul: 4 si agentul: 10
Agentul: 10 a castigat lupta si a ramas cu : 90 viata
Agentul: 6 paseste pe linia: 14 si coloana: 2
Agentul: 8 paseste pe linia: 12 si coloana: 9
Agentul: 9 paseste pe linia: 15 si coloana: 12
 Item-ul -4 a fost gasit de agentul: 9 si are damage: 55 , viata : 120 si viteza 2
Agentul: 10 paseste pe linia: 5 si coloana: 10
Agentul: 11 paseste pe linia: 8 si coloana: 10
Agentul: 12 paseste pe linia: 10 si coloana: 9
Agentul: 13 paseste pe linia: 2 si coloana: 12
Agentul: 14 paseste pe linia: 12 si coloana: 9
O lupta a avut loc intre agentul: 14 si agentul: 8
Agentul: 14 a castigat lupta si a ramas cu : 60 viata
Agentul: 15 paseste pe linia: 12 si coloana: 13
Agentul: 16 paseste pe linia: 7 si coloana: 8
Agentul: 17 paseste pe linia: 9 si coloana: 14
Agentul: 18 paseste pe linia: 8 si coloana: 12
Agentul: 19 paseste pe linia: 2 si coloana: 11
Agentul: 20 paseste pe linia: 9 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   -11 0   19  13  0   0   0

 3  |   0   0   0   0   0   0   0   0   -5  1   0   0   0   0   0

 4  |   0   0   0   0   2   -10 0   -14 0   -8  0   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   10  0   0   0   0   0

 6  |   0   0   -2  -9  0   0   0   -15 0   5   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   16  0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   11  0   18  0   0   0

 9  |   0   0   0   -13 0   0   0   20  0   0   0   0   0   17  0

10  |   0   0   0   0   0   0   0   0   12  0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   -3  0   0   14  0   0   0   15  0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   6   0   0   0   0   0   0   0   0   3   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   9   0   0   0

Agenti in viata : 17
Iteme pe harta : 13

Agentul: 1 paseste pe linia: 2 si coloana: 9
 Item-ul -11 a fost gasit de agentul: 1 si are damage: 65 , viata : 80 si viteza 3
Agentul: 2 paseste pe linia: 6 si coloana: 7
Agentul: 3 paseste pe linia: 12 si coloana: 13
O lupta a avut loc intre agentul: 3 si agentul: 15
Agentul: 15 a castigat lupta si a ramas cu : 30 viata
Agentul: 2 paseste pe linia: 4 si coloana: 5
Agentul: 5 paseste pe linia: 4 si coloana: 8
 Item-ul -14 a fost gasit de agentul: 5 si are damage: 65 , viata : 80 si viteza 3
Agentul: 6 paseste pe linia: 14 si coloana: 1
Agentul: 9 paseste pe linia: 15 si coloana: 14
Agentul: 10 paseste pe linia: 4 si coloana: 10
 Item-ul -8 a fost gasit de agentul: 10 si are damage: 80 , viata : 60 si viteza 3
Agentul: 11 paseste pe linia: 8 si coloana: 9
Agentul: 12 paseste pe linia: 10 si coloana: 8
Agentul: 13 paseste pe linia: 3 si coloana: 12
Agentul: 14 paseste pe linia: 12 si coloana: 8
Agentul: 15 paseste pe linia: 12 si coloana: 14
Agentul: 16 paseste pe linia: 7 si coloana: 5
Agentul: 17 paseste pe linia: 10 si coloana: 14
Agentul: 18 paseste pe linia: 8 si coloana: 13
Agentul: 19 paseste pe linia: 2 si coloana: 10
Agentul: 20 paseste pe linia: 8 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   1   19  0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   -5  0   0   13  0   0   0

 4  |   0   0   0   0   2   -10 0   5   0   10  0   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   -2  -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   16  0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   20  0   11  0   0   0   18  0   0

 9  |   0   0   0   -13 0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   12  0   0   0   0   0   17  0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   -3  0   14  0   0   0   0   0   15  0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   6   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   9   0

Agenti in viata : 16
Iteme pe harta : 10

Agentul: 1 paseste pe linia: 1 si coloana: 10
Agentul: 2 paseste pe linia: 6 si coloana: 3
 Item-ul -2 a fost gasit de agentul: 2 si are damage: 55 , viata : 120 si viteza 2
Agentul: 5 paseste pe linia: 3 si coloana: 9
 Item-ul -5 a fost gasit de agentul: 5 si are damage: 90 , viata : 100 si viteza 3
Agentul: 6 paseste pe linia: 14 si coloana: 3
Agentul: 9 paseste pe linia: 14 si coloana: 15
Agentul: 10 paseste pe linia: 4 si coloana: 8
Agentul: 11 paseste pe linia: 8 si coloana: 10
Agentul: 12 paseste pe linia: 11 si coloana: 8
Agentul: 13 paseste pe linia: 2 si coloana: 12
Agentul: 14 paseste pe linia: 13 si coloana: 8
Agentul: 15 paseste pe linia: 12 si coloana: 15
Agentul: 16 paseste pe linia: 7 si coloana: 4
Agentul: 17 paseste pe linia: 11 si coloana: 15
Agentul: 18 paseste pe linia: 7 si coloana: 13
Agentul: 19 paseste pe linia: 3 si coloana: 10
Agentul: 20 paseste pe linia: 8 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   1   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   13  0   0   0

 3  |   0   0   0   0   0   0   0   0   5   19  0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   10  0   0   0   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   2   -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   16  0   0   0   0   0   0   0   0   18  0   0

 8  |   0   0   0   0   0   0   0   20  0   11  0   0   0   0   0

 9  |   0   0   0   -13 0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   12  0   0   0   0   0   0   17

12  |   0   0   0   0   0   -3  0   0   0   0   0   0   0   0   15

13  |   0   0   0   0   0   0   0   14  0   0   0   0   0   0   0

14  |   0   0   6   0   0   0   0   0   0   0   0   0   0   0   9

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 16
Iteme pe harta : 8

Agentul: 1 paseste pe linia: 1 si coloana: 12
Agentul: 2 paseste pe linia: 8 si coloana: 5
Agentul: 5 paseste pe linia: 4 si coloana: 8
O lupta a avut loc intre agentul: 5 si agentul: 10
Agentul: 5 a castigat lupta si a ramas cu : 100 viata
Agentul: 6 paseste pe linia: 13 si coloana: 2
Agentul: 9 paseste pe linia: 13 si coloana: 14
Agentul: 11 paseste pe linia: 8 si coloana: 11
Agentul: 12 paseste pe linia: 11 si coloana: 9
Agentul: 13 paseste pe linia: 3 si coloana: 12
Agentul: 14 paseste pe linia: 13 si coloana: 7
Agentul: 15 paseste pe linia: 11 si coloana: 15
O lupta a avut loc intre agentul: 15 si agentul: 17
Agentul: 17 a castigat lupta si a ramas cu : 45 viata
Agentul: 14 paseste pe linia: 12 si coloana: 7
Agentul: 16 paseste pe linia: 8 si coloana: 5
O lupta a avut loc intre agentul: 16 si agentul: 2
Agentul: 2 a castigat lupta si a ramas cu : 45 viata
Agentul: 18 paseste pe linia: 8 si coloana: 14
Agentul: 19 paseste pe linia: 2 si coloana: 11
Agentul: 20 paseste pe linia: 9 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   1   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   19  0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   13  0   0   0

 4  |   0   0   0   0   0   -10 0   5   0   0   0   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   2   0   0   0   0   0   11  0   0   18  0

 9  |   0   0   0   -13 0   0   20  0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   12  0   0   0   0   0   17

12  |   0   0   0   0   0   -3  14  0   0   0   0   0   0   0   0

13  |   0   6   0   0   0   0   0   0   0   0   0   0   0   9   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 13
Iteme pe harta : 8

Agentul: 1 paseste pe linia: 4 si coloana: 9
Agentul: 2 paseste pe linia: 10 si coloana: 3
Agentul: 5 paseste pe linia: 1 si coloana: 11
Agentul: 6 paseste pe linia: 14 si coloana: 3
Agentul: 9 paseste pe linia: 14 si coloana: 13
Agentul: 11 paseste pe linia: 7 si coloana: 11
Agentul: 12 paseste pe linia: 10 si coloana: 9
Agentul: 13 paseste pe linia: 3 si coloana: 11
Agentul: 14 paseste pe linia: 12 si coloana: 6
 Item-ul -3 a fost gasit de agentul: 14 si are damage: 60 , viata : 80 si viteza 1
Agentul: 17 paseste pe linia: 12 si coloana: 15
Agentul: 18 paseste pe linia: 7 si coloana: 15
Agentul: 19 paseste pe linia: 1 si coloana: 10
Agentul: 20 paseste pe linia: 8 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   19  5   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   1   0   0   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   18

 8  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

 9  |   0   0   0   -13 0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   2   0   0   0   0   0   12  0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   14  0   0   0   0   0   0   0   0   17

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   6   0   0   0   0   0   0   0   0   0   9   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 13
Iteme pe harta : 7

Agentul: 1 paseste pe linia: 5 si coloana: 10
Agentul: 2 paseste pe linia: 10 si coloana: 5
Agentul: 5 paseste pe linia: 2 si coloana: 10
Agentul: 6 paseste pe linia: 13 si coloana: 4
Agentul: 9 paseste pe linia: 12 si coloana: 11
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 12 paseste pe linia: 9 si coloana: 9
Agentul: 13 paseste pe linia: 3 si coloana: 10
Agentul: 14 paseste pe linia: 12 si coloana: 7
Agentul: 17 paseste pe linia: 11 si coloana: 15
Agentul: 18 paseste pe linia: 6 si coloana: 15
Agentul: 19 paseste pe linia: 2 si coloana: 11
Agentul: 20 paseste pe linia: 9 si coloana: 6
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   5   19  0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   13  0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   1   0   0   0   0   0

 6  |   0   0   0   -9  0   0   0   -15 0   0   0   0   0   0   18

 7  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   -13 0   20  0   0   12  0   0   0   0   0   0

10  |   0   0   0   0   2   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   17

12  |   0   0   0   0   0   0   14  0   0   0   9   0   0   0   0

13  |   0   0   0   6   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 13
Iteme pe harta : 7

Agentul: 1 paseste pe linia: 6 si coloana: 9
Agentul: 2 paseste pe linia: 12 si coloana: 7
O lupta a avut loc intre agentul: 2 si agentul: 14
Agentul: 14 a castigat lupta si a ramas cu : 25 viata
Agentul: 5 paseste pe linia: 2 si coloana: 12
Agentul: 6 paseste pe linia: 11 si coloana: 4
Agentul: 9 paseste pe linia: 11 si coloana: 10
Agentul: 11 paseste pe linia: 6 si coloana: 10
Agentul: 12 paseste pe linia: 10 si coloana: 9
Agentul: 13 paseste pe linia: 2 si coloana: 10
Agentul: 14 paseste pe linia: 11 si coloana: 7
Agentul: 17 paseste pe linia: 10 si coloana: 15
Agentul: 18 paseste pe linia: 5 si coloana: 15
Agentul: 19 paseste pe linia: 1 si coloana: 11
Agentul: 20 paseste pe linia: 10 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   19  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   13  0   5   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   -6  0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   18

 6  |   0   0   0   -9  0   0   0   -15 1   11  0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   -13 0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   20  0   0   0   12  0   0   0   0   0   17

11  |   0   0   0   6   -1  0   14  0   0   9   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 12
Iteme pe harta : 7

Agentul: 1 paseste pe linia: 6 si coloana: 7
Agentul: 5 paseste pe linia: 2 si coloana: 11
Agentul: 6 paseste pe linia: 11 si coloana: 2
Agentul: 9 paseste pe linia: 12 si coloana: 10
Agentul: 11 paseste pe linia: 5 si coloana: 10
Agentul: 12 paseste pe linia: 10 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 10
Agentul: 14 paseste pe linia: 11 si coloana: 6
Agentul: 17 paseste pe linia: 9 si coloana: 14
Agentul: 18 paseste pe linia: 4 si coloana: 14
 Item-ul -6 a fost gasit de agentul: 18 si are damage: 75 , viata : 50 si viteza 3
Agentul: 19 paseste pe linia: 1 si coloana: 12
Agentul: 20 paseste pe linia: 11 si coloana: 6
O lupta a avut loc intre agentul: 20 si agentul: 14
Agentul: 20 a castigat lupta si a ramas cu : 80 viata
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   13  0   19  0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   5   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   18  0

 5  |   0   -12 0   0   0   0   0   0   0   11  0   0   0   0   0

 6  |   0   0   0   -9  0   0   1   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   -13 0   0   0   0   0   0   0   0   0   17  0

10  |   0   0   0   0   0   0   0   0   0   12  0   0   0   0   0

11  |   0   6   0   0   -1  20  0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   9   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 11
Iteme pe harta : 6

Agentul: 1 paseste pe linia: 4 si coloana: 7
Agentul: 5 paseste pe linia: 4 si coloana: 9
Agentul: 6 paseste pe linia: 9 si coloana: 4
 Item-ul -13 a fost gasit de agentul: 6 si are damage: 65 , viata : 80 si viteza 3
Agentul: 9 paseste pe linia: 10 si coloana: 8
Agentul: 11 paseste pe linia: 6 si coloana: 10
Agentul: 12 paseste pe linia: 10 si coloana: 9
Agentul: 13 paseste pe linia: 1 si coloana: 11
Agentul: 17 paseste pe linia: 10 si coloana: 14
Agentul: 18 paseste pe linia: 3 si coloana: 15
Agentul: 19 paseste pe linia: 2 si coloana: 13
Agentul: 20 paseste pe linia: 10 si coloana: 6
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   19  0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   18

 4  |   0   0   0   0   0   -10 1   0   5   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   -9  0   0   0   -15 0   11  0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   6   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   20  0   9   12  0   0   0   0   17  0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 11
Iteme pe harta : 5

Agentul: 1 paseste pe linia: 4 si coloana: 5
Agentul: 5 paseste pe linia: 4 si coloana: 12
Agentul: 6 paseste pe linia: 9 si coloana: 6
Agentul: 9 paseste pe linia: 9 si coloana: 9
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 12 paseste pe linia: 10 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 12
Agentul: 17 paseste pe linia: 10 si coloana: 15
Agentul: 18 paseste pe linia: 5 si coloana: 13
Agentul: 19 paseste pe linia: 3 si coloana: 12
Agentul: 20 paseste pe linia: 11 si coloana: 6
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   13  0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   19  0   0   0

 4  |   0   0   0   0   1   -10 0   0   0   0   0   5   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   18  0   0

 6  |   0   0   0   -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   6   0   0   9   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   12  0   0   0   0   17

11  |   0   0   0   0   -1  20  0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 11
Iteme pe harta : 5

Agentul: 1 paseste pe linia: 4 si coloana: 4
Agentul: 5 paseste pe linia: 6 si coloana: 12
Agentul: 6 paseste pe linia: 10 si coloana: 6
Agentul: 9 paseste pe linia: 7 si coloana: 9
Agentul: 11 paseste pe linia: 8 si coloana: 10
Agentul: 12 paseste pe linia: 11 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 11
Agentul: 17 paseste pe linia: 10 si coloana: 14
Agentul: 18 paseste pe linia: 4 si coloana: 12
Agentul: 19 paseste pe linia: 4 si coloana: 13
Agentul: 20 paseste pe linia: 12 si coloana: 6
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   1   0   -10 0   0   0   0   0   18  19  0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   -9  0   0   0   -15 0   0   0   5   0   0   0

 7  |   0   0   0   0   0   0   0   0   9   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   6   0   0   0   0   0   0   0   17  0

11  |   0   0   0   0   -1  0   0   0   0   12  0   0   0   0   0

12  |   0   0   0   0   0   20  0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 11
Iteme pe harta : 5

Agentul: 1 paseste pe linia: 4 si coloana: 2
Agentul: 5 paseste pe linia: 5 si coloana: 13
Agentul: 6 paseste pe linia: 13 si coloana: 9
Agentul: 9 paseste pe linia: 7 si coloana: 11
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 12 paseste pe linia: 10 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 12
Agentul: 17 paseste pe linia: 10 si coloana: 15
Agentul: 18 paseste pe linia: 4 si coloana: 13
O lupta a avut loc intre agentul: 18 si agentul: 19
Agentul: 18 a castigat lupta si a ramas cu : 20 viata
Agentul: 20 paseste pe linia: 11 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   13  0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   1   0   0   0   -10 0   0   0   0   0   0   18  0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   5   0   0

 6  |   0   0   0   -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   11  9   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   12  0   0   0   0   17

11  |   0   0   0   0   -1  0   20  0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   6   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 10
Iteme pe harta : 5

Agentul: 1 paseste pe linia: 6 si coloana: 2
Agentul: 5 paseste pe linia: 3 si coloana: 11
Agentul: 6 paseste pe linia: 10 si coloana: 6
Agentul: 9 paseste pe linia: 8 si coloana: 12
Agentul: 11 paseste pe linia: 7 si coloana: 11
Agentul: 12 paseste pe linia: 10 si coloana: 9
Agentul: 13 paseste pe linia: 1 si coloana: 11
Agentul: 17 paseste pe linia: 9 si coloana: 15
Agentul: 18 paseste pe linia: 4 si coloana: 15
Agentul: 20 paseste pe linia: 12 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   5   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   18

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   1   0   -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   9   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   17

10  |   0   0   0   0   0   6   0   0   12  0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 10
Iteme pe harta : 5

Agentul: 1 paseste pe linia: 5 si coloana: 3
Agentul: 5 paseste pe linia: 1 si coloana: 13
Agentul: 6 paseste pe linia: 12 si coloana: 6
Agentul: 9 paseste pe linia: 9 si coloana: 12
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 12 paseste pe linia: 9 si coloana: 9
Agentul: 13 paseste pe linia: 2 si coloana: 11
Agentul: 17 paseste pe linia: 8 si coloana: 14
Agentul: 18 paseste pe linia: 5 si coloana: 15
Agentul: 20 paseste pe linia: 12 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   5   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 1   0   0   0   0   0   0   0   0   0   0   0   18

 6  |   0   0   0   -9  0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   17  0

 9  |   0   0   0   0   0   0   0   0   12  0   0   9   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   6   0   20  0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 10
Iteme pe harta : 5

Agentul: 1 paseste pe linia: 6 si coloana: 3
Agentul: 5 paseste pe linia: 3 si coloana: 13
Agentul: 6 paseste pe linia: 14 si coloana: 8
Agentul: 9 paseste pe linia: 11 si coloana: 12
Agentul: 11 paseste pe linia: 6 si coloana: 10
Agentul: 12 paseste pe linia: 9 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 11
Agentul: 17 paseste pe linia: 8 si coloana: 13
Agentul: 18 paseste pe linia: 3 si coloana: 13
O lupta a avut loc intre agentul: 18 si agentul: 5
Agentul: 5 a castigat lupta si a ramas cu : 25 viata
Agentul: 20 paseste pe linia: 13 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   5   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   1   -9  0   0   0   -15 0   11  0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   17  0   0

 9  |   0   0   0   0   0   0   0   0   0   12  0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   9   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   20  0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   6   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 9
Iteme pe harta : 5

Agentul: 1 paseste pe linia: 5 si coloana: 3
Agentul: 5 paseste pe linia: 1 si coloana: 11
O lupta a avut loc intre agentul: 5 si agentul: 13
Agentul: 13 a castigat lupta si a ramas cu : 30 viata
Agentul: 1 paseste pe linia: 6 si coloana: 4
 Item-ul -9 a fost gasit de agentul: 1 si are damage: 110 , viata : 50 si viteza 5
Agentul: 6 paseste pe linia: 13 si coloana: 9
Agentul: 9 paseste pe linia: 10 si coloana: 12
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 12 paseste pe linia: 8 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 12
Agentul: 17 paseste pe linia: 7 si coloana: 12
Agentul: 20 paseste pe linia: 14 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   13  0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   1   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   11  0   17  0   0   0

 8  |   0   0   0   0   0   0   0   0   0   12  0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   9   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   6   0   0   0   0   0   0

14  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 8
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 6 si coloana: 5
Agentul: 6 paseste pe linia: 10 si coloana: 6
Agentul: 9 paseste pe linia: 8 si coloana: 10
O lupta a avut loc intre agentul: 9 si agentul: 12
Agentul: 9 a castigat lupta si a ramas cu : 50 viata
Agentul: 11 paseste pe linia: 8 si coloana: 10
O lupta a avut loc intre agentul: 11 si agentul: 9
Agentul: 11 a castigat lupta si a ramas cu : 65 viata
Agentul: 13 paseste pe linia: 1 si coloana: 11
Agentul: 17 paseste pe linia: 6 si coloana: 11
Agentul: 20 paseste pe linia: 13 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   1   0   0   -15 0   0   17  0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   6   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   20  0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 6
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 6 si coloana: 4
Agentul: 6 paseste pe linia: 13 si coloana: 3
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 10
Agentul: 17 paseste pe linia: 7 si coloana: 11
Agentul: 20 paseste pe linia: 12 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   13  0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   1   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   11  17  0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

13  |   0   0   6   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 6
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 2 si coloana: 4
Agentul: 6 paseste pe linia: 15 si coloana: 5
Agentul: 11 paseste pe linia: 7 si coloana: 11
O lupta a avut loc intre agentul: 11 si agentul: 17
Agentul: 11 a castigat lupta si a ramas cu : 35 viata
Agentul: 13 paseste pe linia: 1 si coloana: 9
Agentul: 20 paseste pe linia: 13 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   13  0   0   0   0   0   0

 2  |   0   0   0   1   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   6   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 7 si coloana: 4
Agentul: 6 paseste pe linia: 15 si coloana: 6
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 13 paseste pe linia: 1 si coloana: 8
Agentul: 20 paseste pe linia: 12 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   13  0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   1   0   0   0   0   0   11  0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   6   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 3 si coloana: 8
Agentul: 6 paseste pe linia: 12 si coloana: 3
Agentul: 11 paseste pe linia: 8 si coloana: 10
Agentul: 13 paseste pe linia: 2 si coloana: 8
Agentul: 20 paseste pe linia: 11 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   13  0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   20  0   0   0   0   0   0   0

12  |   0   0   6   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 1 si coloana: 10
Agentul: 6 paseste pe linia: 11 si coloana: 3
Agentul: 11 paseste pe linia: 8 si coloana: 11
Agentul: 13 paseste pe linia: 3 si coloana: 8
Agentul: 20 paseste pe linia: 10 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   1   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   13  0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   20  0   0   0   0   0   0   0

11  |   0   0   6   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 1 si coloana: 6
Agentul: 6 paseste pe linia: 9 si coloana: 1
Agentul: 11 paseste pe linia: 9 si coloana: 11
Agentul: 13 paseste pe linia: 3 si coloana: 9
Agentul: 20 paseste pe linia: 11 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   1   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   13  0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   6   0   0   0   0   0   0   0   0   0   11  0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   20  0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 1 si coloana: 8
Agentul: 6 paseste pe linia: 7 si coloana: 1
Agentul: 11 paseste pe linia: 8 si coloana: 11
Agentul: 13 paseste pe linia: 2 si coloana: 9
Agentul: 20 paseste pe linia: 10 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   13  0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   6   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   20  0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 2 si coloana: 7
Agentul: 6 paseste pe linia: 10 si coloana: 1
Agentul: 11 paseste pe linia: 7 si coloana: 11
Agentul: 13 paseste pe linia: 2 si coloana: 10
Agentul: 20 paseste pe linia: 9 si coloana: 8
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   1   0   0   13  0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   20  0   0   0   0   0   0   0

10  |   6   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 1 si coloana: 7
Agentul: 6 paseste pe linia: 13 si coloana: 1
Agentul: 11 paseste pe linia: 7 si coloana: 10
Agentul: 13 paseste pe linia: 2 si coloana: 11
Agentul: 20 paseste pe linia: 8 si coloana: 7
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   1   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 8  |   0   0   0   0   0   0   20  0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   6   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 6 si coloana: 7
Agentul: 6 paseste pe linia: 13 si coloana: 4
Agentul: 11 paseste pe linia: 7 si coloana: 11
Agentul: 13 paseste pe linia: 1 si coloana: 11
Agentul: 20 paseste pe linia: 8 si coloana: 6
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   1   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 8  |   0   0   0   0   0   20  0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   6   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 3 si coloana: 10
Agentul: 6 paseste pe linia: 11 si coloana: 6
Agentul: 11 paseste pe linia: 8 si coloana: 11
Agentul: 13 paseste pe linia: 2 si coloana: 11
Agentul: 20 paseste pe linia: 9 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   1   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 9  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  6   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 2 si coloana: 10
Agentul: 6 paseste pe linia: 13 si coloana: 6
Agentul: 11 paseste pe linia: 7 si coloana: 11
Agentul: 13 paseste pe linia: 1 si coloana: 11
Agentul: 20 paseste pe linia: 9 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   13  0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   1   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   6   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 5
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 1 si coloana: 11
O lupta a avut loc intre agentul: 1 si agentul: 13
Agentul: 1 a castigat lupta si a ramas cu : 50 viata
Agentul: 6 paseste pe linia: 11 si coloana: 8
Agentul: 11 paseste pe linia: 6 si coloana: 11
Agentul: 20 paseste pe linia: 10 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   0   11  0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   -1  0   0   6   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 4 si coloana: 8
Agentul: 6 paseste pe linia: 9 si coloana: 8
Agentul: 11 paseste pe linia: 6 si coloana: 10
Agentul: 20 paseste pe linia: 11 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   1   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   -15 0   11  0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   6   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   20  -1  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 4

Agentul: 1 paseste pe linia: 7 si coloana: 8
Agentul: 6 paseste pe linia: 6 si coloana: 8
 Item-ul -15 a fost gasit de agentul: 6 si are damage: 100 , viata : 60 si viteza 4
Agentul: 11 paseste pe linia: 6 si coloana: 9
Agentul: 20 paseste pe linia: 11 si coloana: 5
 Item-ul -1 a fost gasit de agentul: 20 si are damage: 55 , viata : 100 si viteza 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   6   11  0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 2

Agentul: 1 paseste pe linia: 7 si coloana: 12
Agentul: 6 paseste pe linia: 3 si coloana: 5
Agentul: 11 paseste pe linia: 6 si coloana: 10
Agentul: 20 paseste pe linia: 12 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   6   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   1   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 2

Agentul: 1 paseste pe linia: 12 si coloana: 12
Agentul: 6 paseste pe linia: 2 si coloana: 4
Agentul: 11 paseste pe linia: 6 si coloana: 11
Agentul: 20 paseste pe linia: 13 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   6   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   1   0   0   0

13  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 2

Agentul: 1 paseste pe linia: 13 si coloana: 11
Agentul: 6 paseste pe linia: 4 si coloana: 4
Agentul: 11 paseste pe linia: 5 si coloana: 11
Agentul: 20 paseste pe linia: 14 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   6   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   11  0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

14  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 2

Agentul: 1 paseste pe linia: 14 si coloana: 11
Agentul: 6 paseste pe linia: 6 si coloana: 6
Agentul: 11 paseste pe linia: 4 si coloana: 11
Agentul: 20 paseste pe linia: 14 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   11  0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   6   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   20  0   0   0   0   0   1   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 2

Agentul: 1 paseste pe linia: 9 si coloana: 11
Agentul: 6 paseste pe linia: 5 si coloana: 6
Agentul: 11 paseste pe linia: 3 si coloana: 11
Agentul: 20 paseste pe linia: 15 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 4  |   0   0   0   0   0   -10 0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   6   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 2

Agentul: 1 paseste pe linia: 9 si coloana: 12
Agentul: 6 paseste pe linia: 4 si coloana: 6
 Item-ul -10 a fost gasit de agentul: 6 si are damage: 145 , viata : 30 si viteza 6
Agentul: 11 paseste pe linia: 3 si coloana: 10
Agentul: 20 paseste pe linia: 14 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   11  0   0   0   0   0

 4  |   0   0   0   0   0   6   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   1   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 7 si coloana: 12
Agentul: 6 paseste pe linia: 7 si coloana: 9
Agentul: 11 paseste pe linia: 3 si coloana: 11
Agentul: 20 paseste pe linia: 15 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   6   0   0   1   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 7 si coloana: 8
Agentul: 6 paseste pe linia: 6 si coloana: 8
Agentul: 11 paseste pe linia: 4 si coloana: 11
Agentul: 20 paseste pe linia: 14 si coloana: 6
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   11  0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   6   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   20  0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 11 si coloana: 12
Agentul: 6 paseste pe linia: 6 si coloana: 13
Agentul: 11 paseste pe linia: 4 si coloana: 12
Agentul: 20 paseste pe linia: 14 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   11  0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   6   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   1   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 14 si coloana: 9
Agentul: 6 paseste pe linia: 4 si coloana: 11
Agentul: 11 paseste pe linia: 4 si coloana: 13
Agentul: 20 paseste pe linia: 14 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   6   0   11  0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   20  0   0   0   0   1   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 12 si coloana: 9
Agentul: 6 paseste pe linia: 4 si coloana: 9
Agentul: 11 paseste pe linia: 3 si coloana: 13
Agentul: 20 paseste pe linia: 13 si coloana: 5
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   11  0   0

 4  |   0   0   0   0   0   0   0   0   6   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   1   0   0   0   0   0   0

13  |   0   0   0   0   20  0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 9 si coloana: 6
Agentul: 6 paseste pe linia: 6 si coloana: 9
Agentul: 11 paseste pe linia: 2 si coloana: 13
Agentul: 20 paseste pe linia: 12 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   11  0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   6   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   1   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 4
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 6 si coloana: 9
O lupta a avut loc intre agentul: 1 si agentul: 6
Agentul: 1 a castigat lupta si a ramas cu : 50 viata
Agentul: 11 paseste pe linia: 1 si coloana: 13
Agentul: 20 paseste pe linia: 11 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   11  0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   1   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 3
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 6 si coloana: 14
Agentul: 11 paseste pe linia: 1 si coloana: 14
Agentul: 20 paseste pe linia: 12 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   11  0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   1   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 3
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 2 si coloana: 14
Agentul: 11 paseste pe linia: 2 si coloana: 14
O lupta a avut loc intre agentul: 11 si agentul: 1
Agentul: 1 a castigat lupta si a ramas cu : 15 viata
Agentul: 1 paseste pe linia: 5 si coloana: 11
Agentul: 20 paseste pe linia: 12 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   1   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 6 si coloana: 10
Agentul: 20 paseste pe linia: 12 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   1   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 6 si coloana: 8
Agentul: 20 paseste pe linia: 11 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 6 si coloana: 3
Agentul: 20 paseste pe linia: 12 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   1   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 6 si coloana: 1
Agentul: 20 paseste pe linia: 11 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   -12 0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   1   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 1

Agentul: 1 paseste pe linia: 5 si coloana: 2
 Item-ul -12 a fost gasit de agentul: 1 si are damage: 145 , viata : 15 si viteza 6
Agentul: 20 paseste pe linia: 10 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   1   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 6 si coloana: 2
Agentul: 20 paseste pe linia: 9 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   1   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 2
Agentul: 20 paseste pe linia: 9 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   1   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 8 si coloana: 4
Agentul: 20 paseste pe linia: 9 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   1   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 8 si coloana: 1
Agentul: 20 paseste pe linia: 9 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   1   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 8 si coloana: 2
Agentul: 20 paseste pe linia: 8 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   1   20  0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 6 si coloana: 4
Agentul: 20 paseste pe linia: 7 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   1   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 4
Agentul: 20 paseste pe linia: 6 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   1   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 13 si coloana: 7
Agentul: 20 paseste pe linia: 6 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   1   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 7 si coloana: 7
Agentul: 20 paseste pe linia: 5 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   1   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 11 si coloana: 3
Agentul: 20 paseste pe linia: 4 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   1   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 6 si coloana: 8
Agentul: 20 paseste pe linia: 5 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 3 si coloana: 11
Agentul: 20 paseste pe linia: 6 si coloana: 4
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   20  0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 2 si coloana: 11
Agentul: 20 paseste pe linia: 7 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 5 si coloana: 11
Agentul: 20 paseste pe linia: 6 si coloana: 3
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

 6  |   0   0   20  0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 11
Agentul: 20 paseste pe linia: 6 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 15 si coloana: 6
Agentul: 20 paseste pe linia: 7 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   1   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 6
Agentul: 20 paseste pe linia: 6 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   1   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 11
Agentul: 20 paseste pe linia: 7 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   1   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 14
Agentul: 20 paseste pe linia: 8 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   1   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 8
Agentul: 20 paseste pe linia: 7 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 10 si coloana: 3
Agentul: 20 paseste pe linia: 8 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   1   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 7 si coloana: 3
Agentul: 20 paseste pe linia: 9 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   1   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 13 si coloana: 3
Agentul: 20 paseste pe linia: 8 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   1   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 13 si coloana: 6
Agentul: 20 paseste pe linia: 8 si coloana: 2
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   1   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 12 si coloana: 5
Agentul: 20 paseste pe linia: 8 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   1   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 15 si coloana: 8
Agentul: 20 paseste pe linia: 9 si coloana: 1
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   20  0   0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   1   0   0   0   0   0   0   0

Agenti in viata : 2
Iteme pe harta : 0

Agentul: 1 paseste pe linia: 9 si coloana: 2
Agentul: 20 paseste pe linia: 9 si coloana: 2
O lupta a avut loc intre agentul: 20 si agentul: 1
Agentul: 20 a castigat lupta si a ramas cu : 100 viata
 X  |Y: 1   2   3   4   5   6   7   8   9   10  11  12  13  14  15
_______________________________________________________
 1  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 2  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 3  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 4  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 5  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 6  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 7  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 8  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

 9  |   0   20  0   0   0   0   0   0   0   0   0   0   0   0   0

10  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

11  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

12  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

13  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

14  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

15  |   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

Agenti in viata : 1
Iteme pe harta : 0

Agentul castigator este : 20  si a castigat manuind item-ul : -1 viata : 100 si damage : 55
Numar total de runde : 80
SIMULARE TERMINATA!

Process finished with exit code 0

