# Terv
### Bejelentkezés
* email cím
* Jelszó
* felhasználó név
* teljes neve
* telefon száma
* kor
* Helyadatok elkéreése
### ÁSzf írása/letöltése
* Az oldalnak megfelelő felhasználási feltételeket adni, maiben kifejtjük, hogy nem válalunk felelősséget a könyvek sérüléséért, vagy elhagyásáért
# HTML
* Oldalak
    * egy oldalon 9-16 megjelíthető könyv kártya van
    * lehet alul lapozni az oldalak között
    * amelyik oldalon vagy az más színű, mint atöbbi
    * ha kevesebb kártya van nő a mérete a kártyáknak, fordítva csökken
### Kártyákon a könyvek
* Kátyák
    * Mindegyiken egy kép a könyvről
    * alatta a címe és a szerző
    * mindegyikre rá lehet kattintni
### Lenyíló menü
* Keresés
    * Sima keresés
        * Szerző és cím
    * részletes keresés
        * Be lehet írni minden adatot vagy akár csak egyet!
    * felhasználóra keresés
* kosár
    * már a kosárba tett könyvek 
* Könyvek
    * kikölcsönzött könyvek
        * mikor kölcsönözted ki
        * chat a tulajdonossal
    * kiadott könyvek
        * mikor adtad ki
        * mikorra kell vissza küldenie
        * kérdés írása akinek kiadtad
*  Kedvencek
    * szivecskézett könyvek amik érdekelnek
* Egyenleg
    * Kártya adatok módosítása
    * egyenlegfeltöltés
    * Egyenleg levétele
* Profil
### Fő oldalon
* könyvkereső
    * Egy olyan hirdetést lehet kitenni, ha keresel egy könyvet, de nincs fent sehol..
        * Ha nincs fent az oldalon KERESTETIK!
### Legkeresettebb könyvek
* Azok a könyvek, amik a webhelyen a legtöbbet kerestek rá
### Idei év legjobb könyvei
* A libri és a líra hivatalos weboldaláról könnyen behúzhatjuk az adatokat
# CSS
### Nyugalmas színelrendezés a weben
### (telefonon is lehessen nézni)
* minden ezközzel legyen kompatibilis
* telefon, tablet, asztali számítógép, laptop
# PHP
## összekötés a sql-el
# SQL 
## Táblák létrehozása
## jelszó tárolása
* Hash-ban lévő jelszó tárolás
## Normalizálás
* Nézzük át nincs-e adatduplikáció
* A felhasználói félnek megfelel-e 100%-ban
# JavaScript
## Bejelentkezés
### Email cím
* Ellenőrzés
    * Validátoron kersztül
* Opcionális ellrenőrzési lehetőség
* Opcionális kétszeres ellenőrzés
* Értesítések/ Új információk kiküldése
### Telefon szám
* Opcionális ellrenőrzési lehetőség
* Opcionális kétszeres ellenőrzés
### Kor
* Ellenőrizd, hogy nagyobb-e 18-nál
    * Igen 
        * nincsen semmi változás
    * Nem
        * figyelem felhívás a 18+-os könyvekre
        * Opció
            * Az adott könyvek elhomályosítása, ami 18+-os
            * Elhomályosítja őket 
### Jelszó
* A kritériumok legyenek felsorolva
    * elsőnek legyen az összes piros, majd ha teljesül legyen zöld
    * ha nem teljesül az összes akkor ne engedje tovább
### Felhasználó név
* minden white Space-t töröljön a végéről
* Egyedi a felhasználó név
* bármilyen hosszú lehet
### Teljes neve
## Felület
 * Gombok
 * Bootstrap
 * Validálások
### kölcsönzés
* A lokációdtól max x kilóméterre keres adatoka
* Mennyire keresett a könyv
* Hány darab van fent az oldalon
    * eladás
    * kiadás
### Keresés
* Sima keresés
    * Cim
        * Ha beírja = 'Cruel Prince' == 'Cruel Prince'
        * minden amit beírnak legyen automatikusan kis betű már az  adatbázisban, de rendesen jelenjen meg, mint amit beírt
        * Ha beírja = "Cruel" == 'Cruel Prince', 'Cruella' stb.
        * ha beírja = 'Gyűrű Kúra' = 'Gyűrűk Ura' (Nem tudom, hogy hogyan, de megoldjuk valahogy)
    * Szerző
* Részletes keresés
    * Cím(Ugyanaz, mint a simánál)
    * Szerző
    * Felhasználó név(Akkor az ő adatlapját hozza le)
    * nyelv
    * kiadás éve
    * Távolság
        * A felhasználó körül egy X km méretű körben jelenjenek csak meg a könyvek
        * "Távolság: 20km" 
    * Amennyiben nem kerül be a mezőbe semmi vegye úgy a program, mintha nem is lenne ott
# Pénzügyek
## Eladásért levont pénz
* Drágább, a webfejlesztők több pénzt kapnak, hiszen csak egyszeri
## Kiadás
* Olcsóbb, mert többször is megtörténhet, minél többször, de még megéreje
## Egyenlegek
* Egy közös számlán lesz minden pénz, Az egyenlegeknek megfelelően
    