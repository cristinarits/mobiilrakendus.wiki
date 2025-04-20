# Assigment 3

## Üldine kirjeldus

Meie meeskond otsustas luua lihtsa shooter-tüüpi mängu. Selleks ei pidanud me alustama täiesti tühjalt kohalt, kuna Unreal Engine 5 pakub vastavat valmis malli. Kasutasime seda alusena ja kohandasime selle vastavalt oma ideedele. Mäng algab stseenis, kus mängija on mängutsoonis ning tema ees asub relv. Kui mängija läheneb relvale, võtab tegelane selle automaatselt kätte ning saab hakata tulistama sinist kuubikut. Kui kuubikule pihta saadakse, reageerib see füüsiliselt ja lendab eemale. See lahendus annab meie projektile esmase interaktiivsuse ja mänguloogika aluse.

Edasi algas töö mobiilikontrollide arendamiga. Selleks mängule on lisatud puutetundlik juhtimine, mis võimaldab mängu mugavalt kasutada mobiilseadmel. Ekraani vasak pool võimaldab joysticki abil mängijaga liikuda, samal ajal kui parem pool ekraanist võimaldab juhtida kaameravaadet. On ka lisatud nupud tulistamiseks ja muudeks tegevusteks. Kõik kasutajaliidese elemendid ja juhtimisloogika loodi Unreal Engine’i visuaalse Blueprint tööriista abil. Blueprint Event Graph’is sidusime juhtseadmete sündmused mänguloogikaga - näiteks joystick liikumise, nupuvajutuse ja kaameraliikumisega.

Kasutajaliidese disain lähtus loogilisusest ja mobiilsete seadmete kasutusmugavusest. Kõik nupud on piisavalt suured ja paigutatud nii, et mängijal oleks lihtne navigeerida ja tegevusi sooritada.

**Kontrollerite seadistamine:**


<img src="https://github.com/user-attachments/assets/b9711226-7a8a-424f-87d6-05053114c0d3" width="750" height="500">
<img src="https://github.com/user-attachments/assets/89676ca1-5954-4664-87fa-6ec8f000d8a4" width="750" height="500">

**Tulemus:**

<img src="https://github.com/user-attachments/assets/017c0d1b-cd4d-4ae1-bba2-5c5329eef594" width="750" height="500">

## Raskused

Protsessi käigus tekkis probleem emulaatori seadistamisega. Katsetades mobiilseadme simulatsiooni, ilmus korduvalt veateade: “The emulator process has been terminated.”

![image](https://github.com/user-attachments/assets/a49a4574-bb10-4586-ac8c-f92f91947ddc)

Pärast uurimist selgus, et selle põhjuseks oli määramata JDK tee. Kui seadistasime JDK path’i õigesti, kadus probleem ning emulaator hakkas korrektselt tööle.

## Teostamisel lihtne

Кõige sujuvamaks etapiks osutus mobiilikontrollide lisamine. Unreal Engine'i visuaalsed Blueprint tööriistad osutusid väga loogiliseks ja kasutajasõbralikuks. Joysticki ühendamine Event Graph'iga oli kiire ja arusaadav protsess – kõik vajalikud funktsioonid said hõlpsasti visuaalselt seadistatud. Kontrollid said kiiresti tööle.

## Kokkuvõtte

Kogu lahenduse testimisel mobiilseadme emulaatoris toimisid kõik lisatud funktsioonid ootuspäraselt. Mängu kontrollid olid tundlikud ja täpsed, sündmuste haldus Blueprintides töötas korrektselt ning kasutajaliides oli visuaalselt arusaadav ja hästi toimiv. Vaatamata algsetele tehnilistele raskustele tuli välja ülesande edukalt lahendada ning luua toimiva prototüübi mängust koos mitmetasandilise lahenduse, sündmuste halduse ja kasutajaliidesega.

# UPDATE

Nüüd projektile on lisatud skoorisüsteem, et pakkuda mängijale tagasisidet mängu protsessis, mis võib olla kasutatud edasiseks mänguloogika ja mängumehaanika laiendamiseks. Algudeks pidime looma uus **TargetGame GameMode**, kus on defineeritud **variable CurrentScore** ning looma **Custom Event** nimega "AddScore", mille abil lisatakse skoorile +1 punkt iga pihtasaamise eest. **Print String** funktsioon oli lisatud testimise eesmärgil – see võimaldas visuaalselt kontrollida, kas skoorisüsteem töötab korrektselt.

<img src="https://github.com/user-attachments/assets/c95c8074-4ceb-4de5-8a84-3ec7ec137388" width="750" height="500">

Arenduse käigus ilmnes probleem, et sama targetit (märklauaobjekti) oli võimalik korduvalt tabada ja iga tabamus lisas uuesti punkte. Selle vältimiseks on loodud boolean-tüüpi **variable IsHit**, mis on lisatud kontrolliks **Cast To BP_FirstPersonProjectile** ja **Cast To GM_TargetGame** vahele. Selle lahenduse abil kontrollitakse, kas projectile on targetit juba tabanud – kui **IsHit == true**, ei lisata skoorile enam punkte.


<img src="https://github.com/user-attachments/assets/db4e30b3-216c-40c1-97e9-cd2bf57e239a" width="750" height="500">


Edasi lõime eraldi blueprint **BP_Target**, mis vastutab targeti käitumise eest. Selles kontrollitakse, kas kuul (projectile) tabas targetit ning vajadusel käivitatakse skoori lisamine, kui IsHit == false.

<img src="https://github.com/user-attachments/assets/5a870f95-6cb1-46ba-afb4-1989e37ffea7" width="750" height="500">


Et mängija näeks oma skoori reaalajas, lõime uus kasutajaliidese **widget WBP_UI**, kus nurka kuvatakse tekst "Score:". Selleks muutsime olemasolevat **GM_TargetGame blueprinti**, et mängu käivitamisel:

* Create Widget (Class = WBP_UI) – loob kasutajaliidese, mis põhineb loodud UI-widgel;

* SET User Interface – salvestab loodud widgeti muutujasse nimega User Interface, et oleks võimalik sellele hiljem viidata;

* Add to Viewport – lisab loodud kasutajaliidese mängija ekraanile nähtavaks.

<img src="https://github.com/user-attachments/assets/e1b004cf-6577-4812-9167-b9584c103389" width="750" height="500">


Tänu nendele uuendustele sai mäng skoorisüsteemi ning visuaalse tagasiside skoori kohta, mis muudab mängu mängitavamaks ja sihipärasemaks. Lahendus töötab korrektselt ning annab tugeva aluse edasiseks mänguloogika ja mängumehaanika laiendamiseks.






