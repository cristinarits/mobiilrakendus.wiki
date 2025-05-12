# Osalejad: kõik

## Assigment 7

Võrgulahenduste koostamine. Ühendage teie mobiili rakendus välise serveriga nii, et saaks saada ja kuvada saadut teksti ja pilte ning saata informatsiooni nagu tekst. Allikas (reeglina veebi/api link/aadress) ja protokoll (REST HTTP, SOAP jne) on teie valida, kui puudub võite kasutada: reqres.in ja see kasutab RESTi HTTP protokolli. Saatmist võib fakida ainult serveri poolt. 

## Üldine kirjeldus

Selles ülesandes tuli luua mobiilirakendus, mis ühendub REST API kaudu välise serveriga (nt [reqres.in]), võtab vastu ja kuvab teksti/pilte, saadab andmeid (nt teksti). 

Varem lõime Unreal Engine'il lihtsa mängurakenduse, milles kasutaja saab teavet väliselt serverilt - eelkõige juhuslikke fakte kasside kohta. Selleks kasutasime avalikku API-t: catfact.ninja, mis tagastab juhuslikke fakte JSON-vormingus. Serveriga suhtlemine toimub REST-protokolli kaudu HTTP kaudu.
Mängumaailmas on Trigger Box, nähtamatu ala, kuhu mängija saab siseneda. Kui mängija sellesse alasse siseneb, käivitatakse sündmus, mis avab ekraanil vidina, millel on serverilt saadud fakt kassi kohta. 
API tagastab vastuse kujul:
{
  "fact": "Cats sleep 70% of their lives.",
  "length": 34
}
Mängus kasutatakse sellest vastusest ainult fact välja, mis sisaldab teksti kassi kohta.

**Tehniline ülesehitus**
Unreal Engine 5 – mängu loomiseks.
Blueprint süsteem – kogu mänguloogika on tehtud Blueprintides, ilma koodita.
REST-HTTP protokoll – API päringute tegemiseks.
Widget Blueprint – faktide kuvamiseks ekraanil.
Trigger Box – mängijaga interaktsiooni loomiseks.

Mängumaailma on paigutatud päästikkarp.
Kui mängija sinna siseneb, käivitub sündmus.
HTTP GET-päring saadetakse aadressile https://catfact.ninja/fact.
Faktivõtme väärtus ekstraheeritakse vastuvõetud JSON-vastusest.

![image](https://github.com/user-attachments/assets/7b72298d-619e-415c-8aba-30ad0307fc06)

Avaneb widget, mis kuvab vastuvõetud fakti tekstina.

![image](https://github.com/user-attachments/assets/eea5c1a8-c4a3-461c-98e1-4bdaaef90c11)

Lisatud sulgemisnupp, mis võimaldab kasutajal vidina peita. Järgmise fakti jaoks on ka nupp.

## Raskused

Algusel rakse oli Blueprinti JSON-i töötlemise etap. Oli ebaselge, kuidas täpselt vastusest konkreetset väärtust saada – näiteks fakti. Lahendus leiti funktsiooni Get Field from JSON Object abil, kus vajalik võti ("fakt") sisestatakse käsitsi.
Ja siis POST request ei ole tehtud. Unreal Engine crashib.

## Lihtne teostamisel

Vidina loomine ja selle linkimine Trigger Boxiga oli lihtne tänu Unreal Engine'i hõlpsasti kasutatavale Blueprint visuaalsüsteemile. Samuti saab Blueprintsil REST-päringu seadistada sisseehitatud tööriistade abil üsna lihtsalt.






