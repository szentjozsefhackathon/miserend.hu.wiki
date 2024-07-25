A weboldal fogad http és https kéréseket. A http-n érkező kéréseket át kell irányítani https-re.

## Docker

Docker container létrehozásakor az alap image-k letöltéséhez a docker hub-bal kommunikál, a csomagok frissítéséhez és a php kiterjesztések telepítéséhez alap apt szerverrel (host?) kommunikál a rendszer.
Node telepítését a nodejs.org-ról vett binárisokkal végezzük.

## Levelezés

A config-ba lehet és kell beállítani, hogy milyen SMTP szerverről levelezzen. 

## API hívások

Az `externalapi` részlegben vannak azok a rendszerek amik kinyúlnak a szerverről és máshonnan adatokat gyűjtenek be. Ezeket át kell engedni a tűzfalon.

### BreviarskApi : https://breviar.kbs.sk

Ezzel nézzük meg, hogy egy adott nap különlegesen nagy ünnep-e, hogy figyelmeztetni tudjuk a látogatót, hogy a kiírásunktól eltérő lehet a miserend.

### Közösségek : https://kozossegek.hu

Egy-egy templomhoz tartozó közösségeket kérdezzük le, hogy a templom oldalán feltüntethessük azokat.

### LiturgivaTV : https://liturgia.tv

Templomi közvetítések gyűjtőhelye. Ha van onnan adat, akkor megjelenítjük a templom oldalán.

### MapQuest : https://open.mapquestapi.com

Két pont (általában két templom) közötti távolságot tudjuk számolni vele. Kell hozzá a config-ba `appkey`

### Nominatim : https://nominatim.openstreetmap.org

_üzemen kívül_

Vele lehetne pl. keresőszóból koordinátát, sőt területe csinálni.

### Openingh : https://openingh.openstreetmap.de/api/

A miserendeket alakítgatjuk OSM `service_times` (`opening_hours`) formához hasonlóhoz és ezt tudjuk itt validálni. Lásd még [#144](https://github.com/borazslo/miserend.hu/issues/144)
- Admin oldalon használjuk fejlesztésként
- API-ban kiadjuk a teljes miserendet ilyen formátumban a nemzetközi felhasználás érdekében: [/api/v3/service_times](https://miserend.hu/api/v3/service_times)

### OpenStreetMap : https://api.openstreetmap.org/

Az OSM adatok lekéréséhez nincs rá szükség. Akkor használjuk, amikor valami módosítást szeretnénk visszatölteni az OSM-re. 
- A [miserend-hu](https://www.openstreetmap.org/user/miserend-hu) felhasználót használjuk ehhez.
- A config-ban be kell állítai az `apiUrl`-t mert dev. környezetben mást kell használni. Valamint kell név és jelszó páros.

### Overpass : http://overpass-api.de/api/interpreter

Vele lehet a legjobb OSM kutatásokat végezni. Például, hogy a miserend.hu - OSM összekötés az `url:miserend` kulcs segítségével hogyan sikerült.