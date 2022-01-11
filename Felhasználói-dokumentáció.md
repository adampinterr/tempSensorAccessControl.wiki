# Felhasználói dokumentáció

### Bevezetés
A projekt egy hőmérős beléptető rendszer egyfajta megoldását mutatja be. A pandémiás időkre való tekintettel nagyobb kereslet lett az emberek egészségügyi szűrésére, ennek egyik módja, amelyet széles körben hasznosítani lehet, az a beléptető rendszerek kiegészítése hőméréssel. 

### Függőségek
**A projekt során felhasznált elektronikai eszközök:**
- Arduino MKR1000 WiFi
- MFRC522
- LCD 16x2
- PIRMINI-SR505
- TMP36 (TO92)
- Piros LED
- Kék LED
- 220 Ohm-os ellenállás
- 10 kOhm-os ellenállás
- Potenciométer 10kOhm
- Jumperek
- Breadboard
\
![tempSensorAccessControl](https://user-images.githubusercontent.com/35396975/148908338-bb61474d-99aa-4a6f-b2ec-92a622e9b4c6.jpg)

**A projekt során felhasznált fejlesztő környezet:**
- Arduino IDE

**A projekt során felhasznált könyvtárak:**
- SPI.h
- MFRC522.h
- WiFi101.h
- LiquidCrystal.h
- PHPMailer

**A projekt során felhasznált nyelvek:**
- C/C++
- PHP
- HTML
- CSS

**A projekt során felhasznált egyéb programok:**
- XAMPP
- phpMyAdmin

### Használat
Mielőtt az Arduino eszközünkre töltenénk a programot érdemes előtte átnézni hogyan működik a projekt, illetve minek hol a helye. Ebben segítségünkre van a FlowChart illetve az elméleti áramköri rajz.\
![tempSensorAccessControl_FlowChart](https://user-images.githubusercontent.com/35396975/148907494-269d6f9e-d61b-4800-b3cd-9d6e3028ec60.png)

![Schematic_MEMS_2022-01-09](https://user-images.githubusercontent.com/35396975/148907554-9ac7426d-0410-43ba-bf35-8cdfc6241db8.png)

Mint látható az ábra alapján kell bekötni az eszközöket a megfelelő lábakhoz. Miután az áramköri résszel megvagyunk, még a programkód feltöltése előtt érdemes áttérni az adatbázisunkra, illetve az egyéb fájljainkra, amelyeket a PHP + HTML mappában találunk.\
Ezeket az XAMPP program _htdocs_ nevű mappájába kell belehelyezni, hogy rendesen működni tudjon a projekt. Az _XAMPP_-ban elindítjuk az _Apache_ illetve a MySQL modulokat.  Ezután az XAMPP-ban az elindított modulok mellett aktív lesz az Admin gomb.  A _MySQL_ mellettire rákattintva megnyílik a böngészőben a _phpMyAdmin_, amellyel létrehozhatjuk a kívánt adatbázisunkat.

![xampp](https://user-images.githubusercontent.com/35396975/148907639-a28cd5de-4eb9-4d4f-be6a-823bbcdce845.png)

Fontos, hogy létrehozzunk egy felhasználót, amely hozzáfér teljesen az adatbázisunkhoz, erre azért van szükség, hogy amikor az Arduino csatlakozni akar az adatbázisunkhoz egy dedikált felhasználóval megtehesse ezt. Az adatbázisunkat a mellékelt _MakeDatabase.sql_ fájl segítségével létrehozhatjuk, így csak a felhasználót kell magunknak megcsinálni.

Miután létrehoztuk az adatbázist, a PHP és HTML fájlok a megfelelő helyükre kerültek, apróbb módosításokat szükséges még végrehajtanunk a fájljainkon. Az összes PHP fájlban a felhasználó nevet és jelszót módosítanunk kell, hogy az általunk létrehozott felhasználónak megfelelő adatok szerepeljenek. 

![mysql](https://user-images.githubusercontent.com/35396975/148907908-fa049d09-c382-4410-83f8-d3bb63231692.png)

Az email.php-ban az e-mail címet és a jelszót is meg kell változtatnunk, hogy sikeres legyen az email küldés. Ezek után áttérhetünk az Arduinora készített kódra, és annak apróságaira, amelyeket a sikeres működéshez el kell végeznünk. A DBserv változóba (Global.ino) be kell írnunk annak a gépnek az IP címét, amin futtatjuk az XAMPP-ot. Valamint a secret.h-ban a wifi elérésünk adatait meg kell adnunk, hogy működjön megfelelően a projektünk. Fontos megjegyezni, hogy helyi hálózaton működtetjük az eszközeinket így mindegyik eszköznek ugyan arra a hálózatra szükséges csatlakoznia. \
Ezek után feltölthetjük a fájlokat az Arduinora az Arduino IDE segítségével, majd a soros monitor megnyitása után fog elkezdeni működni a rendszer. A soros monitoron a működés közbeni visszajelzésekről kapunk információt, ez a fejlesztés és tesztelés során hasznos adatokat tud szolgálni számunkra.

### Megjegyzések
A projektet nem csak lokálisan használhatjuk, ha rendelkezünk weboldallal akkor oda is fel lehet tölteni a szükséges fájlokat, azonban ne feledkezzünk meg a biztonságról. A nyilvános használat során felmerülhet code injection illetve adathalászat. Ezek megelőzése a kód készítésekor NEM volt releváns, mivel csak belső hálózaton való működés volt a cél a projekt bemutatásával. Mindenki saját felelősségére használja fel a kódot. A fejlesztők nem vállalnak felelősséget adathalászat és más egyéb felhasználói gondatlanságból történő adatvesztés során! 