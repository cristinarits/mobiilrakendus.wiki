# Osalejad: Kõik

# Lõpuprojekti hetkeseis (12.05.2025)

Arendamisel on õudusmäng stealth'i elementidega. Mängija juhib tegelast, kes on lõksus majas ja keda jälitab vaenulik tehisintellektil põhinev vastane – nn "koletis". Peamine eesmärk on ellu jääda, vältides vaenlasega kokkupõrkeid, leida võtme tükid ning põgeneda. Mängija peab uurima ümbrust, peituma varjualustesse, vältima lõkse ja koguma võtmeosad, mis on vajalikud põgenemiseks. Hetkeseisuga on projektis realiseeritud põhilised mängumehaanikaid: jälitav AI, peidukohad, helipõhised trigger'id, interaktiivsed esemed ja peamenüü.

## Vaenlase tehisintellekt (AI)

Vaenlase AI kasutab jälituskäitumise loogikat. Tavaseisundis on koletis mitteaktiivne, kuid heli trigger'i aktiveerumisel (näiteks kui mängija astub klaasikildudele) läheb ta kohe jahtimisrežiimi. Vastane hakkab mängijat otsima ja patrullib ala. Kui mängija jõuab peitu (kappi või voodi alla), kaotab AI sihtmärgi ja lõpetab jälitamise.

## Peidukohad

Mängus saab tegelane varjuda kappidesse ja voodite alla. Varjatud olekus muutub tegelane AI jaoks nähtamatuks. See on ellujäämise ja ajavõidu võtmetehnika.

## Heli trigger (purustatud klaas)

Kaardile on paigutatud helilõkse – purustatud klaasi killud. Nendele astudes kostab heli, mida AI tõlgendab ohusignaalina. Selle tulemusel aktiveerub vaenlane ja liigub heli allika suunas, sisenedes jahtimisrežiimi. See muudab mängija liikumise pingelisemaks ja nõuab suuremat tähelepanelikkust.

## Võtme osad

Mängu läbimiseks peab mängija leidma kolm võtme osa, mis on kaardile laiali paigutatud. Alles pärast kõigi tükkide kogumist saab mängija ukse avada ja majast põgeneda. Hetkel on võtmeosad visuaalselt olemas, kuid nende korjamise süsteem ei ole veel rakendatud – arendus on pooleli.

## Mängu lõpp

Mängu lõpu loogika on väljatöötamisel. Plaanis on, et mäng lõpeb kas eduka põgenemise (kõigi võtmetükkide kogumise). Funktsiooni valmimine on protsessis.

## Peamenüü

Projektis on olemas toimiv peamenüü. Selle kaudu saab alustada uut mängu või väljuda mängust. Menüüsüsteem töötab stabiilselt.

## Füüsiline seadme

Mäng töötab füüsilises seadmes korralikult

# UPDATE! Lõpuprojekti lõppversioon (19.05.2025)

## Vaenlase AI muudatused

Nüüd ei liigu vaenlase AI enam niisama ringi, vaid patrullib kindlal alal, kuni kuuleb päästiku (trigger’i) aktiveerumist — mängija astub klaasikildudele. Seejärel suundub AI heli ehk mängija poole. Kui mängija jõuab peitu (kappi või voodi alla), kaotab AI sihtmärgi ja lõpetab jälitamise.

## Peidukohtade muudatused

Objektid, nagu kapid ja voodite alused, on nüüd esile tõstetud puhta valge kontuuriga, et neid oleks hõlpsam märgata. Kui mängija läheneb kappide juurde siis ilmub ekraanile vilkuv hoiatus „HIDE!!!“, mis juhib tähelepanu peitmiskohale. Uue kasutajaliidese nupu „Hide“ abil saab tegelane koheselt varjuda – see muudab varjumise intuitiivseks ja kiireks. Lisaks oleme parandanud kaamera fikseerimise logikat, voodi all peitmisel kaamera ei lange tekstuuride alla.

## Asukoha salvestamine ja laadimine

Lisatud on asukoha salvestamise ja laadimise võimalus. Nüüdsest saab mängija salvestada oma asukoha nupuga “Save” ning laadida selle nupuga “Load”. Viimati salvestatud asukohta saab laadida ka pärast mängust väljumist.

## Algus- ja lõppstseenid

Мängu on lisatud algusstseen ja lõppstseen. Algusstseen loob atmosfääri enne mängu algust, samas kui lõppstseen annab sündmustele selgitava lõpetuse. Need osad muudavad mängu terviklikumaks.

## Võtmed ja progress

Võtmesüsteem on natuke uuendatud: varasemad kolm võtmetükki on asendatud kolme täisvõtmega. Igal võtmelt on nüüd valge kontuur, mis muudab need keskkonnas hõlpsasti märgatavaks. Kasutajaliides kuvab reaalajas, mitu võtit mängija on kogunud. Kui ekraanil ilmub näit „3 / 3“, käivitub automaatselt lõppstseen, mis tähendab, et mäng lõppes.

## Kokkuvõte

Kõik põhimehaanika – algus → mängu protsess→ lõpp – töötab stabiilselt mobiilseadmetes.



