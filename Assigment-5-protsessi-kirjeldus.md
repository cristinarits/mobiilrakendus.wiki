# Osalejad: kõik

# Assigment 5

Augmenteeritud reaalsus. Looge uus leht augmenteeritud reaalsusega, mis võib kasutada mõnda template näidet aga sellisel juhul peate lisama mingit omapära.

## Üldine kirjeldus

Augmenteeritud reaalsuse (AR) rakenduse loomine Unreal Engine’is algas vajalike pluginate installimisega. AR Utilities ja Google ARCore pluginad osutusid lihtsasti leitavaks ja installitavaks. Pärast nende lubamist taaskäivitati Unreal Engine, mis rakendas muudatused korrektselt – see etapp oli suhteliselt lihtne ja sirgjooneline.

Järgmisena oli loodud uus AR-kaart nimega ARMap, alustades tühjast tasemest (Empty Level). Sellele lisasime testimiseks ühe kuubi, mille paigutasime maailma keskpunkti (0,0,0). Kuubi varustasime Unlit materjaliga, mis AR-rakenduses töötab hästi, kuna ei sõltu valgusallikatest. See samm oli samuti lihtne ja loogiline, kuna materjali seaded ja objektide paigutamine on Unreal Engine’is kasutajasõbralikud.

![image](https://github.com/user-attachments/assets/e56b779a-e392-4e41-aee7-d520d16ff9d9)

Veidi rohkem tähelepanu nõudis ARSessionConfig andmeobjekti loomine. Kuigi andmeobjekti loomise protsess oli arusaadav (paremklõps > Miscellaneous > Data Asset > ARSessionConfig), siis õigete sätete valimine (nt "Session Type: World", "Enable Automatic Camera Overlay") nõudis eelnevat uurimist ja dokumentatsiooni lugemist. See osa osutus mõõdukalt keeruliseks, kuna vale seadistus võis takistada AR-i korrektset toimimist.

ARPawn-i loomine ja seadistamine oli samuti üsna tehniline. SceneComponenti/ArrowComponenti ja Camera-komponendi lisamine ei olnud keeruline, kuid veendumine, et kaamera on õigesti aktiveeritud ("Auto Activate") oli oluline, et tagada AR-i töökindlus. See osa nõudis rohkem tähelepanu detailidele, kuid polnud liialt keeruline.

![image](https://github.com/user-attachments/assets/6958ca66-52a4-426d-b367-feb65eb86925)

ARGameMode ja kaardi seadistamine toimus sujuvalt – uus GameMode Blueprint loodi ning määrati ARPawn vaikeks Pawniks. Samuti määrati see ARMap tasemel vaikimisi GameMode'iks. See oli taas suhteliselt lihtne, kuna Unreal Engine pakub sellele hea toe läbi selge liidese.

## Raskus ja probleemid

Kõige keerulisem ja probleemsem osa oli see, et seadme kaamerapilt ei renderdunud AR-sessiooni taustale, kuigi sessioon ise toimis (kuup ilmus ja oli ankurdatud). Probleemi põhjuseks võis olla vale ARSessionConfig säte või AR-kaamera renderdamise viga. Selle vea diagnoosimine oli keeruline, kuna ei esinenud otseseid veateateid ning dokumentatsioon antud probleemi kohta oli piiratud. Katsetasime erinevaid seadistusi ja kontrollisime, kas kaamera overlay oli lubatud ning kas rakendus töötas õigel seadmel (nt Android-seade, mis toetab ARCore’i). Siiski ei õnnestunud meil lõplikult saavutada soovitud tulemust, kus kaamerapilt oleks korrektselt AR-sessiooni taustaks renderdatud.

## Teostamisel lihtne

* Pluginate lisamine ja seadistamine
* Kaardi ja objektide loomine
* Materjalide ja GameMode seadistamine

## Raskused

* ARSessionConfig korrektne seadistamine
* Kaamera tausta renderdamise probleemide lahendamine
* ARPawn’i detailne ülesehitus

