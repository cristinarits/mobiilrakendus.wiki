# Osalejad: German ja Cristina

# Assigment 6

Andmete hoidmine ja ligipääs mobiiliseadmes. Tuleb luua personaalsete sättete leht kus salvestatakse info lokaalselt. Samuti eraldi salvestamis võimalus pildile kaamerast või lõppkasutaja tekstile failina, kas otse telefonile mällu. Peale rakenduse sulgemist peab uuesti olema võimalus sellele ligipääseda.

## Üldine kirjeldus

Selle töö eesmärgiks oli luua süsteem, kus kasutaja andmed, näiteks mängija positsioon,salvestatakse lokaalselt seadme mällu ning on kättesaadavad ka pärast rakenduse sulgemist. Lisaks oli nõutud võimalus salvestada pilt kaamerast või tekstifail mobiilseadme mällu ning teha need hiljem taaskasutatavaks.

Meie lahendus keskendus esmalt mängija positsiooni salvestamisele ning selle hilisemale taastamisele. Kasutasime selleks SaveGame süsteemi, luues uue klassi Bp_Save, kuhu salvestatakse mängija asukoht.

![image](https://github.com/user-attachments/assets/74c92834-200a-4e0e-afe6-39542f104939)

Tööd alustasime salvestusklassist ning liikusime edasi funktsioonide lisamise juurde mängija tegelaskujule (FirstPersonCharacter). Funktsioonid võimaldavad mängu sees salvestada ja laadida mängija positsiooni.

**Funktsioon positsiioni salvestamiseks:**

![image](https://github.com/user-attachments/assets/b7b86809-ec24-417f-8a5d-df954fc6d349)

**Funktsioon positsiooni laadimiseks:**

![image](https://github.com/user-attachments/assets/6a341063-82ce-478e-ac59-f0e60df5e5d9)

**Kõik muutujad ja funktsioonid:**

![image](https://github.com/user-attachments/assets/4e07c480-390d-4f66-9d6d-3167c92addbd)

Salvestus teostati ajutiselt klahvivajutustega – klahv “E” salvestab asukoha ja klahv “Q” taastab selle. Andmed salvestatakse konkreetse sloti nimega (SaveGameSlot), ning need on kättesaadavad ka pärast mängu taaskäivitamist.

![image](https://github.com/user-attachments/assets/0384205d-a864-423e-ba6f-f662f48ef41e)

## Visuaalne liides

Kui põhifunktsionaalsus töötas edukalt, asusime looma kasutajaliidest. Lõime kaks nuppu – Salvesta ja Laadi – ning määrasime nendele vastavad funktsioonikutsed. Nuppudele vajutamisel kuvatakse ka visuaalne kinnitus (“Salvestatud” või “Laaditud”).

Cristina väga aitas liidese sidumisega mängu loogikaga. Funktsionaalsus töötab ootuspäraselt – salvestamine ja laadimine toimub edukalt läbi GUI.

Nupude funktsiooni kutse:

![image](https://github.com/user-attachments/assets/b37b1985-0d63-44db-8d49-9aa859d3fcdc)

Salvestatud:

![image](https://github.com/user-attachments/assets/f502db3c-0ce3-4dc7-b6b4-ecf8a67d3b9c)

Laaditud:

![image](https://github.com/user-attachments/assets/bd499a6f-5f5e-47f8-a275-ab997ce4f386)

## Raskused

Üks keerulisemaid etappe oli liidese nuppude ühendamine mänguloogikaga, eriti salvestus- ja laadimisfunktsioonide õigesti töötama saamine nuppude kaudu, mitte otse klaviatuuriklahvidega. Alguses töötas funktsionaalsus ainult E ja Q vajutamisel, kuid pärast mitmeid katseid ja abi kaaslase toel õnnestus see lõpuks GUI nuppudele üle viia.

## Teostamisel lihtne

Üks lihtsamaid osi oli SaveGame klassi loomine ja andmete salvestamise loogika realiseerimine klahvide kaudu. Samuti oli suhteliselt sirgjooneline liidese loomine ja ekraanile kuvamine Widget Blueprint abil.

## Kokkuvõte

Töö tulemusel valmis süsteem, mis võimaldab mängija asukohta salvestada ja laadida lokaalsesse mällu. Andmed säilivad ka peale rakenduse sulgemist ja taaskäivitamist. Liides võimaldab kasutajal visuaalselt salvestust ja laadimist teostada.

