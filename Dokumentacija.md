# Laivų mūšis
## Įvadas
<table>
  <tr>
    <td style="vertical-align: top;">
      <strong>Laivų mūšis</strong> - visiems žinomas laivų karo žaidimas, kuriame reikia sunaikinti visus priešo laivus. Pasinaudojant kvadratinį tinklelį žaidėjas turi atspėti į kurį kvadratą priešas pastatė laivą ir jį susprogdinti. Žaidimas yra strateginio pobūdžio, skirtas singleplayer režimui, leidžiant žaidėjui patirti įtemptas kovas prieš kompiuterio valdomus priešus jūrų gelmėse. Žaidimas siūlo du režimus: $\color{green}{\textsf{paprastą - klasikinį}}$ ir $\color{red}{\textsf{specialųjį - su trimis papildomis galiomis}}$. Pasirink norimą režimą ir pirmyn į kovą!  
    </td>
    <td style="vertical-align: top;">
      <img src="https://github.com/Eimst/BattleShips/assets/160599276/4318c208-91e9-4a57-8ed6-5a4de517d620" alt="logo" width="1500">
    </td>
  </tr>
</table>

## Projekto komanda
🟢 Domas Unikas - Vadovas, pagrindinis vaizdo dizaineris

🔴 Eimantas Sutkaitis - Pagrindinis programuotojas

🔴 Nikita Kisialeuski - Programuotojas, garso dizaineris 

🔴 Taurimas Valeika - Programuotojas, vaizdo dizaineris

## Techninis aprašymas
Žaidimas yra sukurtas naudojantis žaidimų kūrimo varikliu „Unity“. Projekto valdymui bei užduočių pasiskirstymui buvo naudota projektų valdymo priemonė „Jira“. Komandos komunikacija buvo vykdoma platformoje „Discord“.

Pagrindinis projekto techninis reikalavimas - sukurti pilnai veikiantį 2D žaidimą, kuriame žaidėjas galėtų išdėstyti laivus lauke ir varžytis su kompiuterio valdomu bot'u, bandydamas sušaudyti visus priešininko laivus anksčiau nei priešininkas spės sunaikinti visus žaidėjo laivus.

Pagrindinės įgyvendintos užduotys:
* Užprogramuotas laivų statymas lauke 
* Užprogramuota kompiuterių ėjimų sistema
* Sukurtas žaidimo objektų dizainas
* Sukurti žaidimo objektų garsai
* Sukurtas specialus režimas su trimis galiomis (vertikalus / horizontalus šūvis, 3x3 ploto šūvis, sonaras)
* Žaidimas paviešintas internetinėje tinklo svetainėje
* t.t.

Pilną ir išsamų techninių užduočių sąrašą (backlog) galite rasti [čia](https://github.com/Eimst/BattleShips/wiki/Backlog). 

## Architektūra
![ClassDiagram1](https://github.com/Eimst/BattleShips/assets/160599276/a527d15c-db63-4e69-ba29-b097973e710c)


## Testavimas

### Menu scenos testavimas 
![image](https://github.com/Eimst/BattleShips/assets/160599276/f4e2730e-8134-42d4-905a-54cdad4eda2e)

### Menu scenos nustatymų testavimas 
![image](https://github.com/Eimst/BattleShips/assets/160599276/aefd14b2-72b9-460a-a8a8-f77ff24890a1)

### Pasirinkimo scenos testavimas 
![image](https://github.com/Eimst/BattleShips/assets/160599276/0f8bc529-f41c-4707-82b1-82e70891ad26)
![image](https://github.com/Eimst/BattleShips/assets/160599276/4e9f286c-04c9-4961-a4a4-fb07ffb7d652)

### Laivų statymo testavimas
![image](https://github.com/Eimst/BattleShips/assets/160599276/bb708362-8c7c-4e34-81fe-1281cccf0e51)

### Kovos scenos leistinų puolimo langelių testavimas 
![image](https://github.com/Eimst/BattleShips/assets/160599276/f139e50e-88e4-4bfc-b83a-0c600999c7df)

### Kovos scenos pataikymo testavimas 
![image](https://github.com/Eimst/BattleShips/assets/160599276/759bb563-89c0-46bf-91b6-f383af768f7b)

### Kovos scenos bot'o testavimas
![image](https://github.com/Eimst/BattleShips/assets/160599276/96284f3b-72b5-4147-bb96-4fbb2d5ca8cf)
![image](https://github.com/Eimst/BattleShips/assets/160599276/0d74fc01-e486-461f-a200-e63895c30f7a)
![image](https://github.com/Eimst/BattleShips/assets/160599276/91909a38-0c0a-42f8-bdf8-992b1879d8a1)
![image](https://github.com/Eimst/BattleShips/assets/160599276/697d435f-29eb-404a-b6a5-eb62df63886c)

### Kovos scenos specialaus režimo galių testavimas
![image](https://github.com/Eimst/BattleShips/assets/160599276/648c84d2-bddb-4f39-9372-bad87852dac9)

### Laimėjimo scenos testavimas
![image](https://github.com/Eimst/BattleShips/assets/160599276/8a44d389-6581-4359-931c-39308bfbde88)

### Pralaimėjimo scenos testavimas
![image](https://github.com/Eimst/BattleShips/assets/160599276/4549af6f-3401-4758-b3ff-12b26e2d169a)


## Naudotojo dokumentacija

Pasiekiame žaidimą šioje interneto tinklo svetainėje: [https://n1k1ta28.itch.io/battleships](https://n1k1ta28.itch.io/battleships).

Atidarius žaidimą matoma menu scena su trimis mygtukais.
![menu](https://github.com/Eimst/BattleShips/assets/160599276/465a45a4-ef16-4c0e-943f-63f4904f85cc)

Norint žaisti žaidimą, reikia spausti mygtuką „Play“ [1], o paspaudus jį iššoka du mygtukai, kuriais galima pasirinkti žaidimo režimą: specialų ar klasikinį. 
![image](https://github.com/Eimst/BattleShips/assets/160599276/1776b68d-966b-4f89-af4c-3a12aaf2227c)

Nustatymams pakeisti yra naudojamas mygtukas „Options“ [2], kurį paspaudus iššoka langas, kuriame galima pakeisti foninės melodijos ir žaidimo elementų garsą bei pasirinkti norimus galių mygtukus. 
![image](https://github.com/Eimst/BattleShips/assets/160599276/b34fd794-17fc-4a5e-85fc-0c8dc7d75637)

Be to yra mygtukas, atrodantis kaip knyga [3], kuriame galite susipažinti su žaidimo aprašymu. 
![image](https://github.com/Eimst/BattleShips/assets/160599276/36a09fbc-357b-45ed-88d8-c9329db8cb11)

Pasirinkus norimą režimą, pereiname į laivų pasirinkimo sceną. Čia galite matyti tokį vaizdą.
![selection](https://github.com/Eimst/BattleShips/assets/160599276/8a7faab1-7b2c-4e3e-b2df-29a8eb693459)

Pasirinkus specialiajųjį režimą  pažymėjus rodyklę [1] žemiau atsivertusiame lange galima pakeisti galių dažnius. Šios rodyklės nepažymėjus galių dažniai bus nustatyti pagal nutylėjimą. 

Norint grįžti prie pradinės scenos reikia paspausti mygtuką su rodykle [2].

Dešinėje už lauko, aukščiausiai esantis mygtukas „SetPosition“ [3] leidžia automatiškai sustatyti laivus ant lauko atsitiktinai. Tokiu būdu laivų statymus galima kartoti norimą kartų kiekį.

Po šiuo mygtuku yra išdėstyta laivų lentelė [4]. Iš jos laivus galima nutemti ant lentos. Paėmus laivą jį galima padėti ant lauko. Laivą padėjus už lauko ribų, laivas grįš į pradinę poziciją. Paimtą laivą galima pasukti paspaudus dešinįjį pelės klavišą. Užvedus laivą virš lentos, leidžiama statymo vieta užsidega žalsva, o neleidžiama vieta rausva spalva. Pastačius laivą į neleidžiamą poziciją, jis grįš į pradinę poziciją, o vieta mirgsės raudonai. Laivą taip pat galima paimti nuo lentos paspaudus ant jo ir pakeisti jo poziciją į naują. Apatiniame dešiniajame laivų lentos kampe esantis mygtukas išvalo lentą.

Žemiau laivų lentelės esantis mygtukas [5] nuveda į kovos sceną.

Perėjus į kovos sceną bus matomas šis langas.
![image](https://github.com/Eimst/BattleShips/assets/160599276/f3a7f55f-a12d-441c-b274-6a51bcd06108)

Žaidėjui šaudyti galima tik jo ėjimo metu. Tai galima matyti esant žaliam užrašui "Your turn". Norint šauti reikia pasirinkti vieną iš laisvų langelių kompiuterio lauke (dešinėje) ir paspausti ant jo. Žaidėjo ėjimas baigiasi, kada jis šūviu nepataiko į laivą, kitais atvejais žaidėjo ėjimas tęsiasi. 

Specialiajame režime yra 3 galios, kurias galima panaudoti paspaudus vieną iš mygtukų su galių ikonomis centre apačioje arba naudojant iš anksto nustatytus mygtukus kiekvienai galiai atskirai. 
* Pirma iš kairės galia - „Sonaras“, kuri leidžia parodyti laivus, esančius 3x3 ploto kvadrate. 
* Centre esanti galia, kurią atvaizduoja „Bombos“ ikona, leidžia nušauti 3x3 langelių ploto priešininko laukelius.  
* Paskutinė galia, pavaizduota „Torpedos“ ikona, leidžia nušauti visą eilę priešininko langelių horizontaliai arba vertikaliai. Keisti kryptį tarp horizontalios ir vertikalios galima dešiniu pelės klavišu.

Dešinėjime apatiniame kampe matomi likusių laivų kiekiai. Žali skaičiai yra žaidėjo laivų kiekiai, raudoni - kompiuterio.

Dešiniajime viršutiniame kampe yra mygtukas, kurį paspaudus iššoka panelė su dvejais mygtukais. 
![image](https://github.com/Eimst/BattleShips/assets/160599276/60e362c9-bd64-41ab-8ff9-f785c83cf53c)

Aukščiausiai esanti varnelė leidžia išjungti žaidėjo ėjimo laiko rodymą. „MainMenu“ mygtukas grąžina žaidėją į pradinę sceną. Paspaudžius „Options“ mygtuką, iššoka nustatymų langas iš pradinės scenos, kuriame taip pat galima pakeisti garsą ir galių mygtukus.

Žaidimui pasibaigus priklausomai nuo rezultato patenkama į laimėjimo ar pralaimėjimo scenas, kur matomi tik du mygtukai.
![victory](https://github.com/Eimst/BattleShips/assets/160599276/d8cc4d08-fa90-4fa5-90a9-179cb653c09d)
![defeat](https://github.com/Eimst/BattleShips/assets/160599276/fc677bdd-b42c-44f6-9206-a66e245574f2)
Jei norite žaisti iš naujo reikia spausti „Restart“/„Play again“ mygtuką [1], kuris grąžina žaidėją į pasirinkimo sceną. Paspaudus antrąjį „Menu“ [2] mygtuką, žaidėjas grąžinamas į pirmąją sceną.
 