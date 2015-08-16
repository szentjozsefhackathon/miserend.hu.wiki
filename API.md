A mobilalkalmazások az API-n keresztül kommunikálnak a miserend.hu adatbázissal. Az API-n keresztül lehetséges:
* a templomok és misék adatbázisának lekérdezése:  http://miserend.hu/miserend.sqlite3/v4 
* észrevételek beküldése:

**Kérünk minden használó vegye fel velünk a kapcsolatot!**

##API v.5 (tervezés alatt)
- periódus helyett kilenc mezőt csinálunk a 0,1,2,3,4,5,ps,pt,-1-nek és mindegyikben 0/1 jelzi

##API v.4 (fejlesztés alatt)
- Bekerült újabb pár "milyen" opció: utrenye és vecsernye (görögkatolikus zsolozsma) http://miserend.hu/sugo.php?id=47
- Viszont takarítottam is az adatbázist, hogy a "milyen" és "nyelv" mezők normálisabbak legyenek és kevesebb felesleges legyen benne. (Még van.) 
(Részletes misekeresésnél fontos trükkök vannak. Pl, hogy magyarországi templom esetén a mise alapértelmezett nyelve a magyar. Görög katolikus templom esetén a liturgia típusa alapértelmezetten "görögkatolikus szent liturgia", míg római katolikus templom esetén az alapértelmezett a "szentmise". Ha ettől eltérünk, akkor jelölgetjük a milyenek között, hogy "rom" vagy "gor", stb.)

- Még lehet gyorsan kívánni a v4 kapcsán.
- Én azt még azt tenném be, ha nem késő, hogy a misek.periodus is lehessen vesszővel elválasztott több érték. Szóval pl: "1,2,4" = 3. hét kivételével minden héten. Stb. (v5-be talán bevezetem a tagadás lehetőségét: "!3" = a harmadik hét kivételével)
 http://miserend.hu/api/v4/updated/2015-01-16 egyet ad vissza, ha van változás
##API v.3
 http://miserend.hu/api/v3/updated/2015-01-16 egyet ad vissza ha van változás
http://miserend.hu/fajlok/sqlite/miserend_v3.sqlite3

Az android a http://terkep.miserend.hu/jelentes.php -en keresztül kommunikál. Ennek küld JSON formátumban visszajelzést. Ilyen változók vannak: 
v = verzió, tid = templom id, text = üzenet, timestamp, email (opcionális, de én szeretem, hogy tudjunk neki válaszolni), pid = 0: rossz pozíció, 1: hibás mise adatok, 2: egyéb /ill. előbbiek részletezve
A válasz szintén JSON: error: 0|1, és 1 esetén "text"-ben megy az üzenet.
Elérhetőségnek ezt átraknám a miserend.hu/api/v{n}/report oldalra, hogy egységes legyen.

Azt hiszem a v3 még nem volt használatban. Eddig annyi az extrája,
hogy van egy "gorog" mező, hogy ő görög templom-e, és a miséknél
átmegy egy "megjegyzés" mező. Azért ellenőrizd.

Az viszont már a mostaniba kéne, hogy tudjon mit kezden, ha a v3 többé
nem lesz értelmezhető (mondjuk 0-t ad vissza).  Mert most majd
letöltik a v3-as appot és nyomkodják a v3-as db frissítést az appból.
Aztán ha ő nem frissíti az appot évekig, akkog előbb-utóbb eljön az
idő, amikor már a v3 api-t nem tudom fenntartani, mert annyira őreg és
régi. Kelleni fog, hogy a mostani app szóljon neki, hogy a v3 elavult,
frissítsen appot.
Ha a v3 elavult lesz, akkor annyi, hogy 2- t ad vissza az api, és akkor nem frissül, az nem jó? (0-t ad, ha friss, 1-et ha nem friss)

##API v.2

##API v.1