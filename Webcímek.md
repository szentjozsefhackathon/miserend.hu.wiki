## Kezdőlap

Útvonal: /

Kezdőoldal.
Kijelentkezett felhasználók számára: Véletlenszerű templom, mobil app doboz, mise/templom kereső, kedvenc templomok tízes listája.

**GET paraméterek**
- templom (int): templom azonosító régi megadása, ilyenkor a templom adatlapot tölti be.

**Példa**
- https://miserend.hu/
- https://miserend.hu/?templom=408

## Templom adatlap

Útvonal: /templom/{tid}

Templomok adatlapja.

**GET paraméterek**
- ?

**Példa**
- https://miserend.hu/templom/408

## OSM térkép

Útvonal: /terkep

OSM térkép, leaflet library rajzolja ki.
Messages: ?

**GET paraméterek**
- map: betöltéskori középpont megadása, mozgatás esetén a mindenkori közép jelölése. _zoomlevel/latitude/longitude_ vagy _latitude/longitude_ formában
- tid: templom azonosító amit szeretnénk kijelölni
- boundary: terület kijelölése. formátum magyarázat?

**Példa**
- https://miserend.hu/terkep?map=13/47.6184576/19.3593344
- https://miserend.hu/terkep?map=13/47.63104080378704/19.243326187133793&tid=408
- https://miserend.hu/terkep?map=10/46.07834040289311/18.246909050000028&boundary=relation:22234

## TODO
- /termplom/list
- /egyhazmegye/list
- /eventscatalogue
- /health
- /apitest
- /josm
- /stat
- /impresszum
- /templom/{tid}/ujeszrevetel
- /templom/{tid}/ujkep
- /remark/add/{tid}
- /templom/{church_id}/changeholders
- /templom/{church_id}/eszrevetelek
- /remark/list/{church_id}
- /hazirend
- /gdpr
- /ajax/chat/users
- /ajax/chat/send
- /ajax/favorite
- /church/favorite
- /church/create