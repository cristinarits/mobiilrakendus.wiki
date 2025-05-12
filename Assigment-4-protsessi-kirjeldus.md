# Osalejad: Dmitrii ja Eliana

# Assigment 4

Mikrofoni, kaamera, andurite kasutamine. Väljundseadmete kasutamine. Püüdke ligi saada ühele või enamale anduritest ja kuvage see eraldi lehel. Võimalusel püüdke töödelda neid andmeid. 

## Üldine Kirjeldus

Selle töö eesmärgiks oli kasutada mikrofoni sisendi püüdmist, selle esitamise heli kaudu mängus ja andmete töötlemist. Töö käigus pidime looma süsteemi, mis suudaks mikrofoni sisendi kinni püüda, seda numbriliselt kuvada, esitada heli tagasi mängus ning töötada selle sisendi andmetega. Lisaks oli vaja need andmed eraldi lehel visuaalselt kuvada, kasutades näiteks progress bar’i.

Töö algas mikrofoni sisendi integreerimisega mängumootorisse. Kasutusele võeti Audio Capture komponent, mille abil salvestatakse reaalajas heli mikrofoni kaudu. Saadud sisendi alusel loodi süsteem, mis võimaldab hinnata helitugevust. Mikrofoni sisendi põhjal arvutatakse väärtus, mida kasutatakse edasi progress bar’i juhtimiseks.


Mäng püüab mikrofooni sisendit ja printib ekraanile values (lõppversioonis values ei prindi):
![image](https://github.com/user-attachments/assets/027320d7-9039-40c5-96f8-9da341da3bcb)


Helitugevuse visuaalne esitlus on teostatud Widget Blueprinti abil. Graafiline kasutajaliides sisaldab progress bar’i, mille väärtus muutub vastavalt mikrofoni sisendi tugevusele. Progress bar kuvatakse mängu käivitumisel automaatselt BeginPlay sündmuse kaudu ning seda uuendatakse jooksvalt. 

Progress Bar väljastab ekraanile. Event BeginPlay teeb midagi algusel, siin ta näitab Widget (mikrofooni progress bar):
![image](https://github.com/user-attachments/assets/9f9f8543-d633-43e4-8fe4-43c76272b630)


Siin omistatakse mängijale mikrofon:
![image](https://github.com/user-attachments/assets/94b7ae46-39a3-4798-b3c1-73e65b9d8b1c)


Lisaks on olemas seos mikrofoni sisendi ja mängija objektide vahel. Mikrofoni andmeid kasutati mänguloogikas, võimaldades näiteks tulevikus mängija käitumist mõjutada – näiteks heli peal liikumise või hüppamise aktiveerimine. Selline ülesehitus loob aluse edasisteks interaktsioonideks heli põhjal.


## Raskused

Töö käigus üheks keerulisemaks etapiks oli progress bar’i seadistamine ja selle sujuv liikumine vastavalt sisendile. Probleemiks osutus ka mikrofoni andmete ligipääs ja testimine erinevates keskkondades. Nendest väljakutsetest hoolimata valmis toimiv süsteem, mis suudab mikrofoni sisendi püüda, heli dubleerida ja sisendi põhjal visuaalset tagasisidet anda.

## Teostamisel lihtne

Üks lihtsamini teostatavaid osi ülesandes oli Widgeti loomine ja ekraanile kuvamine.

## Kokkuvõte

Valminud lahendus täitis ülesande eesmärgid – mikrofoni sisend on edukalt integreeritud, heli on kuuldav mängus ning visuaalne tagasiside töötab reaalajas. Nüüd neid lahendusi võib kasutada edasi projekti loomisel.