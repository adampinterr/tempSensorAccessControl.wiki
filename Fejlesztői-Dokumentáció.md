
### Bevezetés
Az elkészített projekt ötlete egy kártyás beléptetőrendszer alapjait egészíti ki egy hőmérséklet ellenőrzéssel, amely az elmúlt időszak pandémiás helyzetében megkönnyítheti a védekezést.
Már a tervezés első szakaszaiban felmerültek a legfontosabb összetevők. Mindenképpen egyedi azonosítóval és egy közel _real-time_ visszajelzéssel akartuk a projektet elkészíteni.

### A tervezés és kivitelezés fontosabb lépései
Fontosnak tartottuk, hogy méretét tekintve az elkészített eszköz minél kisebb legyen, így széles körben felhasználható lesz.\
Ezenfelül kiemelkedő szerepet kapott az azonosítás kérdése, amelyet egy **MFRC522** RFID olvasó és a hozzá alkalmazható beléptetőkártyák segítségével oldottunk meg.\
\
Fontos szempont még a visszajelzés. A már korábban említett real-time visszajelzés két módon történhet: \
A visszajelzésnek első módja a beépített LCD kijelzőn valósul meg. Itt a felhasználói utasítások jelennek meg, valamint a beolvasott kártya HEX azonosítója, ezt követően pedig a mért hőmérséklet Celsius fokban.\
A másik visszajelzés email formájában valósul meg, ez azonban csak abban az esetben történik, ha az aktuálisan mért hőmérséklet adat meghaladja a beállított maximálisan megengedett értéket. Email értesítést kaphat a felhasználó, akinél a mért érték túl magas, valamint minden riasztásól kap email a rendszer üzemeltetését végző személy.\
\
Az alaplapnak nem szükséges állandóan várnia a kártya érintését, ezért az eszközt egy PIR mozgásérzékelő szenzorral ellátva fejlesztettük. Az alaplap a szenzortól kap egy vezérjelet, aminek hatására a átlép a ciklusba ami a beolvasott kártya adatainak feldolgozását végzi. Amennyiben a szenzor érzékelési területén belül (megközelítőleg 3 méteres rádiusz) nincs mozgás, abban az esetben nem várja a kártya olvasását a rendszer. A szenzor a gyári adatok alapján megközelítőleg 10 másodpercig tartja a magas jelszintet mozgás érzékelését követően, ezután visszatér az alapállapotba. Ez azt eredményezi, hogy a legutolsó érzékelt mozgás után egy 10 szekundum hosszú időintervallum áll rendelkezésünkre, hogy megtörténjen a kártyaolvasás.\
\
A mért hőmérséklet adatokat egy adatbázisban tároljuk, ide az adatfeltöltést, valamint az új személyek felvételét és az emailhez szükséges adatok kinyerését mind egy-egy PHP script végzi.\
Új felhasználók regisztrálásához szükséges a kártyaazonosítójuk ismerete. Ezt az adatot, a felhasználó nevét valamint email címét regisztrálhatjuk az adatbázisba a regisztrációs űrlap helyes kitöltésével. Az űrlapon minden mező kitöltése kötelező, így biztosítva, hogy nincsenek 'fantom' felhasználók (kártyaszám vagy név nélkül) és így az email értesítést sem lehet megkerülni, amennyiben azt megfelelően adták meg a regisztráció során.\
\
A visszajelzés egyik módjaként email értesítést választottunk. Ez egy dedikált email cím segítségével az smtp.gmail.com SMTP kiszolgálón keresztül valósul meg. Az email elküldését egy PHP script végzi, innen 2 email kerül elküldésre:
- A kártya tulajdonosának
- Valamint a rendszer üzemeltetéséért felelős személynek\
Ezek tartalma nem különbözik, a kártya tulajdonosát és az adminisztrátort is értesíti a túl magas hőmérséklet adatról.

### FlowChart
![tempSensorAccessControl_FlowChart](https://user-images.githubusercontent.com/35396975/148676838-db3b05fe-a613-40f2-8b4c-e3235355bf37.png)

### A vezérlés áramköri rajza
![Schematic_MEMS_2022-01-09](https://user-images.githubusercontent.com/35396975/148680243-52ac3b71-eba7-40b9-9605-04c4c172ef33.png)

### Felhasznált eszközök
- Alaplap: Arduino MKR1000
- Kártyaolvasó modul: RC522-MFRC / MFRC522 RFID
- Mozgásszenzor: PIRMINI-SR505
- Hőszenzor: TMP36 (TO92) 

### Felhasznált könyvtárak
- SPI.h (Kommunikáció az alaplap és MFRC522 között) 
- MFRC522.h (Kártyaolvasó modul)
- WiFi101.h (Arduino alaplap vezeték nélküli hálózathoz csatlakoztatása)
- LiquidCrystal.h (LCD kijelző) 
- PHPMailer (Email értesítés küldéséhez)

### Fejlesztett kód

A kód az átláthatóság és optimális működés érdekében külön funkciókra lett felbontva. Ez nagyban megkönnyítette a fejlesztést, valamint rugalmasabbá tette a projektet, így megkönnyítve az esetleges későbbi továbbfejlesztéseket.\
\
**Kártya beolvasása:**\
Az alábbi kód a beléptetőkártya beolvasásának folyamatát tartalmazza. A beolvasott kártya azonosítóját eltárolja az _ID_ nevű változóban. Ezután ezt kiírja az LCD kijelzőre, valamint ellenőrzi, hogy a kártya azonosítója létezik-e már az adatbázisban. Amennyiben a kártya ismert, úgy azt elfogadja, majd meghívja a hőmérsékletmérő funkciót. Ennek a visszatérő értékét megvizsgálva abban az esetben, ha a mért hőmérséklet magasabb mint az előre meghatározott maximális érték, akkor meghívja az email küldő funkciót is az adatbázisba való feltöltés előtt. Egyéb esetben email értesítést nem, csak az adatrögzítő programrészt hívja meg.\
Ha a kártya nem szerpel az adatbázisban, abban az esetben a folyamat megszakad és újra várni kezdi a kártya beolvasását.\
Megfelelő adat esetében az alapból világító piros, ajtó zárva tartását jelző LED-et ki-, a belépést engedélyező kék LED-et pedig bekapcsolja, ezzel is visszajelzést adva a felhasználónak.\
\
`void nfcRead() {`\
`  if ( ! mfrc522.PICC_IsNewCardPresent() ) { return; } `\
`  if ( ! mfrc522.PICC_ReadCardSerial() ) { return; }`\
`  char ID[32] = "";`\
`  array_to_string(mfrc522.uid.uidByte, 4, ID);`\
`  Serial.print("Card ID: ");`\
`  Serial.println(ID);`\
`  lcdprintID(ID);`\
`  IDcheck(ID);`\
`  if(data=='T') { tempCheck(); if (avgTemp > THRES){ email(ID); } sendtoDB(ID); }`\
`  else if(data=='F') { lcdWrongCard(); }`\
`  else { Serial.println("Wrong cardcheck, please fix"); }`\
`  mfrc522.PICC_HaltA();`\
`  digitalWrite(LED, HIGH);`\
\
**Kommunikáció a kártyaolvasóval**\
A projekt egyik legfontosabb része a kártya beolvasása, valamint az ezt elvégző modul és az alaplap közti kommunikáció. Ennek megoldásaként _SPI kommunikációs protokollt_ használunk.
**Az SPI kommunikáció** előnyei az I2C protokollal szemben:
- Támogatja az full-duplex kommunikációt
- Az I2C-vel szemben sokkal nagyobb átviteli sebességre képes a _Master_ és _Slave_ eszközök között
- Külön MISO és MOSI vonalak, így az adatok egyszerre küldhetők és fogadhatók.
- Egyszerű szoftveres megvalósítás


**Email küldése:**\
Az email értesítés elküldését külön funkcióba rendeztük, ez is két részere van bontva. Az első rész az **_Email.ino_**-ban található, itt történik az **_email.php_** script mehívása.\
\
`void email(char ID[]) {`\
`  delay(500);`\
`  if (client.connect(DBserv, 80)) { Serial.println("--> connected\n"); client.print("GET /email.php?");`\
`...`\
\
Az email elküldéséhez szükséges folyamatokat az **_email.php_** nevű file-ban találhatjuk meg. Ilyen folyamatok például:
- SMTP kapcsolat létrehozása az _smtp.gmail.com_-al (A kapcsolat az 587-es porton keresztül SSL-el történik)\
`$mail1->Host = 'smtp.gmail.com';`\
`$mail1->SMTPAuth = true;`\
`$mail1->SMTPSecure = PHPMailer::ENCRYPTION_STARTTLS;`\
`$mail1->Port = 587;`

- Az elküldésre kerülő email formázása (_HTML_)\
`$mail1->IsHTML(true);`\
`$mail1->Subject = "TEMPERATURE ALERT";`\
`$mail1->Body = '<h1>TEMPERATURE IS ABOVE THRESHOLD</h1><br><h2>Please visit a doctor asap!</h2>';`

- A címzettek és a küldő beállítása. Az első email a kártya tulajdonosának megy, ebben információt kap a túl magas hőmérsékletről. A második pedig az admin-nak kerül elküldésre, ennek tartalmában szerepel a kártya tulajdonosának neve is.\
`$mail1->setFrom('tempSensorAccessControl@gmail.com','Arduino TempCheck');`\
`$mail1->addAddress($email,$name);`\
A megfeleő email címet a **_get_data.php_** script segítségével nyerjük ki az adatbázisból

### Adatbázis és felhasználók regisztrálása

Az eszköz által mért adatokat egy _mySQl_ adatbázis tárolja. Ennek az adatbázisnak két táblája van. \
![ListOfTables](https://user-images.githubusercontent.com/35396975/148681452-deff6017-0143-481f-a2eb-198dd63248a2.png)

A első (**_temperature_**) tábla a mért adatokkal kerül feltöltésre az alábbi mezők szerint:
| # | Primary | Name| Type |  Default value |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1 | No | cardID | varchar(8) | - |
| 2 | No | temperature | varchar(5) | - |
| 3 | Yes | time | datetime | current_timestamp() |


Az második (**_users_**) tábla pedig tartalmazza a regisztrált felhasználókat az alábbi adatokkal:
| # | Primary | Name| Type | Default value |
| ----------- | ----------- | ----------- | ----------- |----------- |
| 1 | Yes | cardID | varchar(8) | - |
| 2 | No | Name | text | - |
| 3 | No | Email | char(50) | - |


**A táblák kapcsolata**\
![tableConnect](https://user-images.githubusercontent.com/35396975/148681434-5d14cf32-07fa-4d0a-b545-affdb7a532b8.png)

Az felhasználók adatbázisba történő regisztrációja egy HTML form kitöltése segítségével valósul meg, itt minden mező kitöltése kötelező a hiányos rekordok elkerülése érdekében.\
![RegisterUser](https://user-images.githubusercontent.com/35396975/148681605-16bdcc9c-3d2b-44d6-89ef-77e122dacdf2.png)

- A _Register_ gomb segítségével az adatok rögzítésre kerülnek az adatbázisban. Ezután mivel a regisztrált kártyához van hozzárendelt név és értesítési email cím a felhasználó gond nélkül használhatja a kártyáját a belépéshez.
- A _Show data_ gomb megnyomásával a már megtörtént kártyaolvasások után történt hőmérés eredményei kerülnek megjelenítésre.\
Itt megjeleik a kártya száma (**cardID**), a felhasználó neve (**Name**), a mért hőmérséklet (**Temperature**, Celsius fokban értendő) valamint a mérés időpontja (**Time**).

![showData](https://user-images.githubusercontent.com/35396975/148681806-3c07364d-8d19-40d7-a6e2-1d5cc3c884e1.png)

**Adatok rögzítése**\
Az adatrögzítés PHP scriptek segítségével valósul meg a projektben. Felhasználók regisztrálása során egy _POST_ request-tel történik, ez a kényes adatok rejtése miatt volt fontos (például név és email cím).

### Az elkészült projekt
![tempSensorAccessControl](https://user-images.githubusercontent.com/35396975/148644724-3821e830-1f4a-46a0-8ad2-77f4549de1d4.jpg)