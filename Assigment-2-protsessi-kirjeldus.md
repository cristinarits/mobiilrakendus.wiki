# Osalejad: kõik

## Assigment 2 

Looge dokumentatsioon ülevaade programmeerimise keelest mida teie kasutate antud rakenduse loomisel.  Kuidas see erineb teie tavapärasest keeltest mida teie olete kasutanud, mis keeltega see on sarnane. Kui see on üldkasutatav keel nagu JS või C#, siis fokuseerige keerukamatele omadustele, mida tavaliselt ei kippunud kasutama teiste rakenduste loomisel teistel platvormidel/raamistikel, aga samas keeles. Võite rääkida natuke ka kasutatavate teekide eripärast vajadusel.

## Üldine kirjeldus

Blueprint on Unreal Engine'i visuaalne skriptimissüsteem, mis põhineb C++-il ja ei ole iseseisev programmeerimiskeel. See skriptimissüsteem võimaldab mängude ja rakenduste loogikat ehitada ilma traditsioonilist koodi kirjutamata. Kui inimene on harjunud tavaliste programmeerimiskeeltega nagu C++, C# või JavaScript, siis Blueprint tundub esmapilgul väga teistsugune. Tekstiredaktori asemel töötad graafilises keskkonnas, kus vead jooni plokkide vahele ja vaatad, kuidas andmed liiguvad.  Põhimõtteliselt on see nagu pusle kokkupanek – loogika pannakse kokku sõlmedest, mis on omavahel ühendatud. Blueprintiga on see protsess palju visuaalsem, kui koodi kirjutamisel: kasutajal on juba valmis pusletükid (sõlmed), mida saab lihtsalt kokku ühendada. See teeb mänguarenduse palju kiiremaks ja intuitiivsemaks. Alguses võib tunda Blueprinti kasutamine raskeks, aga kui anda sellele piisavalt aega ja harjutada, siis saab selgeks kuidas seal kõik töötab. Ei saa öelda, et see Blueprinti kasutamine sobib kõikide projektide jaoks, kuna kui tegevus on mingi suure projektiga siis võib Blueprint muutuda raskesti hallatavaks.


([Unreal Engine Blueprint’i interface](https://dev.epicgames.com/documentation/en-us/unreal-engine/opening-doors?application_version=4.27))





Sõlmede värvid ja nende tähendus:
Sinine (Blue) – Objektid ja klassiviited


Kollane (Yellow) – Numbrilised muutujad (Float, Integer, Byte, Enum)


Roheline (Green) – Tõeväärtused (Boolean)


Lilla (Purple) – Tekstimuutujad (String, Name, Text)


Punane (Red) – Vektorid, transformatsioonid ja lineaarsed väärtused


Oranž (Orange) – Sündmuste funktsioonid ja loogika täitmine

C++ UnrealEngine’is ja tavaline C++
C++ Unreal Engine’is ei ole päris sama kui tavaline C++. Unreal Engine kasutab UCLASS, USTRUCT, UPROPERTY, UFUNCTION makrosid, et võimaldada refleksiooni, mida standardne C++ ei paku. Ehk see võimaldab klasside, struktuuride ja omaduste kohta käivat infot dünaamiliselt jooksuajal hankida. Reflektsioon võimaldab seriaseerimist, redaktoris nähtavust, võrgu replikeerimist, eventide süsteemi ja skriptisüsteemi tugi.



([Pildil on kujutatud C++ kood Unreal Engine'i jaoks ja sellele vastav loogika Blueprintis](https://www.youtube.com/watch?v=SW09W182Ws0))


Teine oluline erinevus on Garbage Collection ehk automaatne mälu haldamise süsteem. Unreal Engine kasutab GC-d, et jälgida ja vabastada kasutamata objektid automaatselt, samas kui standardne C++ nõuab manuaalset mälu haldamist new ja delete abil.
Unreal Engine kasutab komponentpõhist arhitektuuri, kus objektid koosnevad dünaamilistest komponentidest, mitte pärilushierarhiast nagu tavalises C++-is. See teeb süsteemi paindlikumaks ja lihtsamini laiendatavaks.
Neil on ka erinev koodi kompileerimise ja hot-reload süsteem. Tavalise C++-i puhul kompileeritakse ja käivitatakse programm, kuid Unreal Engine võimaldab Hot Reload’i, mis tähendab, et muudatused rakenduvad ilma kogu projekti taaskäivitamata.

Blueprint. Mis keeltega see on sarnane, millistega erinev.
Blueprint sarnaneb teiste visuaalsete programmeerimiskeeltega, nagu Scratch või Blenderi node-põhised süsteemid, kasutades sõlme-põhilist loogikat. Blueprint kasutab ka sündmusepõhist programmeerimist ja objektorienteeritud põhimõtteid, mis on sarnased keeltega nagu C++ või C#. See muudab selle kergesti ligipääsetavaks algajatele, kuid samas võimaldab integreeruda sujuvalt Unreal Engine'i tööriistadega, nagu animatsioon ja füüsika.
Erinevalt tekstipõhistest keeltest on Blueprint täielikult visuaalne, mis lihtsustab arendamist, kuid võib piirata keerukate süsteemide loomist. Jõudluse osas on Blueprint tavaliselt aeglasem kui C++, mistõttu keerukate arvutuste jaoks kasutatakse sageli C++ koodi. Kuigi Blueprint on suurepärane kiireks prototüüpimiseks ja lihtsamate ülesannete jaoks, vajavad keerukamad projektid tavaliselt kombinatsiooni Blueprintist ja C++-st, et saavutada nii paindlikkus kui ka optimaalne jõudlus.

[(Creating Array Blueprint)](https://www.motionforgepictures.com/unreal-engine-how-to-create-an-array-blueprint/)
Blueprint keerukamad omadused Unreal Engine'is.
Keerukad Blueprinti omadused, mida harva kasutatakse teistel platvormidel:
Täpne töötlus refleksioonisüsteemiga (Reflection System)
Unreal Engine kasutab makrosid (UCLASS, USTRUCT, UFUNCTION) reflektsiooniks, mis võimaldab Blueprintil suhelda C++-koodiga. See muudab süsteemi paindlikumaks, kuid nõuab teadmisi spetsiifiliste annotatsioonide kohta.
Optimeerimine C++ ja Blueprinti nativiseerimise kaudu (Blueprint Nativization)
Blueprint on mugav, kuid aeglasem kui C++. Selleks, et parandada jõudlust, kantakse keerulised arvutused C++-le ja Blueprinti kasutatakse visuaalseks redigeerimiseks.
Dünaamiline klasside ja komponentide loomine
Erinevalt tavalisest C++-st, võimaldab Blueprint luua ja muuta objekte dünaamiliselt, ilma et oleks kindlat seost koodistruktuuriga.
Sündmuste süsteem ja delegaadid
Blueprint kasutab aktiivselt delegaatide ja sündmuste süsteemi, mis eristab seda traditsioonilistest tekstipõhistest programmeerimiskeeltest, kus tavaliselt kasutatakse tagasisidefunktsioone (callback functions).
Blueprint sobib ideaalselt kiireks prototüüpimiseks, kuid keerukates projektides kombineeritakse seda sageli C++-ga, et tagada parem jõudlus ja skaleeritavus.

([Võrdlus millal kasutada Blueprint’i ja millal C++’i](https://codefinity.com/blog/Blueprints-vs.-C-plus-plus-in-Unreal-Engine))