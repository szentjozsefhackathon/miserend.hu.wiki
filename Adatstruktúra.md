## orszagok
Mezők: id, nev, telkod, ok, kiemelt

Leginkább a `templomok` tábla használja, arra, hogy a `templomok.orszag` helyére beillessze e megfelelő `orszagok.nev` részt. Valamint a misézőhely szerkesztésénél legördülőből ki lehet választani az országot. Ám ez nem lesz helyes mert OSM adatból érjük majd el ezt is, ugyebár.
Nagyon sok helyen teszünk különbséget magyarországi és külföldi templomok között. Például másképp jelenhet meg a név. Vagy statisztikáknál is a fókusz a hazai templomokon van. Magyarország a 12-es. 

Szívem szerint leépíteném és kiiktatnám ezt.


## remarks
Ezek a befutott szöveges javítási javaslatok, észrevételek amik az egyes templomkhoz befutnak.

| name | type | description|
| :---         |     :---:      |          :--- |
| nev | rövid szöveg, akár üres | az észrevételt beküldő teljes neve. A honlapon keresztül küldött észrevételkor kerül ide. Vagy ha regisztrált felhasználóként küldi be. ha mobilról küld észrevételt akkor üres.  |
| login | rövid szöveg, akár üres | ha az észrevételt regisztrált felhasználó küldi be akkor neki az azonosítója (felhasználóknak a felhasználónév az elsődleges azonosító nem valamifél user_id. sajnos?) De jelenleg nem foreign_key, mert a felhasználó törlésekor is megmarad itten |
| email | rövid szöveg, akár üres | az észrevételt beküldő teljes neve. A honlapon keresztül küldött észrevételkor kerül ide. Vagy ha regisztrált felhasználóként küldi be. ha mobilról küld észrevételt akkor üres. Az észrevételekre való reakció szempontjából fontos, hogy tudjuk értesíteni, hogy tökre köszi  |
| mebízható |  enum('?', 'i', 'n', 'e') | Arra lett kitalálva, hogy a szerkesztő kapjon visszajelzést arról, hogy egy észrevételt beküldő személy mennyire tűnik megbízhatóank. Pl. hogy ha sokszor ír hülyeséget, akkor jobban utána kell neki nézni. A szerkesztő tud kattintani, hogy ő megbízható (i), vagy hogy ő nem megbízható (n). Email cím alapján akkor mások is megkapják ezt a flag-et. De ez a flag nem kapcsolódik az userekhez, csak itt. Igazából sosem használtuk igazán. Lehet törölni és egyszerább lesz minden |
| church_id | integer, nem üres, foreign_key(templomok.id) | hogy melyik misézőhelyhez tartozik ez az észrevétel |
| allapot |  enum('u', 'f', 'j') | Az észrevételekkel foglalkozunk. Ha "ú(j)", akkor még senki nem kezdett vele semmit. Ha "f(olyamatban)" akkor már tettünk vele valamit, de még nincs befejezve. ha "j(avítva)" akkor lezárva a dolog, több dolog nincs vele. Ezek fontos különbségek, mert így keresünk rá újakra meg ilyenek. Lehet olyat, hogy javítva-ból visszaállítjuk újra.  |
| admin | rövid_szöveg, foreign_kkey(user.login), akár üres | a felhasználó azonosítója aki a legutóbbi módosítást végrehajtotta ezen az észrevételen |
| admindatum | datetime vagy hasonló, akár üres | a legutóbbi módosítás időpontja az észrevételen. talán (?!) már nem használjuk, hanem az updated_at mezőt |
| leiras | hosszú szöveg, sosem üres | no ez maga az észrevétel, egy jó kis szöveg. lehet benne néhány html tag is. a mobil appok amikor észrevételt küldenek, akkor ennek a szövegnek a végére illesztenek be információkat |
| adminmegj | text, lehet üres | amikor egy adminisztárot változtat az észrevétel állapotán például, akkor be tudja írni, hgoy "áh semmi fontosat nem kért". sokszor nem mutatjuk a befejezet észrevételeket az adminoknak csak röviden azt amit az adminmegj-be írtak. illetve amikor válasz emailt ír egy admin ilyen olyan sablon alapján, akkor ennek a mezőnek a végébe kerül bele a gép által egy kis kiegészítés, hogy email ment, ezen sablon szeinr, és ez az email azonosítója. egész sok ilyen email lehet egyetlen észrevételhet |
| log | hosszú szöveg | upsz, nem tudom. vigyázat! lehet hogy az adminmegj-jez írt dolgok ide tartoznak, de lehet kuka|
| created_at | hosszú szöveg | laravel szereti az ilyet, de amúgy hasznos |
| updated_at | hosszú szöveg | laravel szereti az ilyet, talán mi is használjuk ezt |




## service_hours
Az egyes misézőhelyekhez tartozó miserendnek az általános leírása és verzió követése. Ebből lehet levezetni majd, hogy egy konkrét napon mikor vannak szentmisék és mikor nincsenek.



| name | type | description|
| :---         |     :---:      |          :--- |
| church_id   | integer, non_null   | a misézőhely azonosítója (mint az url-ben)    |
| service_hours     | valami hosszú szöveg, lehet üres       | Egy megfelelő XML formátumban megadva, hogy milyen időszakban milyen misék vannak. A szintakszis leírását lást: [#144](https://github.com/borazslo/miserend.hu/issues/144)    |
| ical   | string/varchar, lehet üres  | Egy hosszú url ami egy ical formátumú calendar fáljra mutat. Ha ez ki van töltve (és működik), akkor a konkrét nap konkrét miséit ebből generáljuk és a `service_hours`-t csak szépen megjenítjük|
| notes vagy hasonló  | nem túl hosszú szöveg   | kiegészítő szöveges megjegyzés. pl.: "péntekenként az alagsoron át lehet bejutni amisére. Korábban ez volt a `templom.misemegj` |
| user_id | integer, non_null | A felhasználó azonosítója, aki ezt a miserendet létrehozta (módosítván az előző verziót). Javítási javaslatnál is a jóváhagyó azonosítója és nem a beküldőé (aki vagy van, vagy nincs) |
| last_confirmation / confirmed / valami hasonló | datetype vagy timestamp vagy hasonló, nem lehet üres | Legtöbb helyen csak az év-hónap-nap formában írjuk ki. Ez az nap amikor létrejött ez a miserend, vagy amikor később egy illetékes kijelentette, hogy ez még mindig a helyes időpont |
| change_notes vagy hasonló | nem túl hosszú szöveg, lehet üres | Belső megjegyzés, ami a szerkesztői felületen látszik csak. Itt lehet a változásról mondani valamit. Pl.: "minden esti mise megszűnt" vagy "egy mebízható betelefonáló kérésére módosítottuk". Ennek az API-ban talán ki sem kell menjen, mert az csak archiv szempontjából izgalmas. |

Egyetlen church_id -hez több sor is tartozik, az idők során egész sok. Mert minden változás a service_hours / ical / notes mezőkben az magával rántja, hogy új sor jöjjön létre a táblába. Egy misézőhely aktuálisan érényes mierend leírását úgy kapjuk meg hogy a táblát időrendbe helyezzük és az adott church_id-t lekérdezve az ELSŐ eredményt vesszük figyelembe.

Kapcsolódások: a kintről beérkezett miserend javaslatokat, amikben már konkért xml-t küldenek át átnézésre, azokat külön táblába érkeztetjük és kezeljük.

## user
A felhasználók adatait tartalmazó tábla. jé.

|               |              |  null    |   |
|---------------|--------------|------|---|
| login         | varchar(20)  | Nem  |  felhasználó név, ez az elsődleges id, ez alapján azonosítunk mindenkit. természetesen egyedi. Soha, de soha nem módosítjuk, mert sok helyen kéne módosítani sok mindent. Ráadásul nem csak mezőkben, hanem csetben és talán máshol szöveges mezőbe is bekerül ez a név, és ezért elröthetnek linkek. De cseten kívül nem tudom hogy valójában van-e valahol gond. |
| jelszo        | varchar(255) | Nem  |  Naná hogy kódolva: sózott md5 hash. A user joggal rendelkező admin meg tud adni új jelszót, de régit ő sem látja. Jelszó emlékeztető email esetén kap egy random új jelszót amit elküldünk emailben. (jaj) Aztán reméljük hamar megváltoztatja. |
| jogok         | varchar(200) | Nem  |  a különféle jogai a felhasználónak amiket egy-egy rövid karaktersorozat, ezeket egymástól kötőjelekkel választjuk el. miserend: minden templom minden adatát módosíthatja, user: felhasználók adatait is módosíthatja, meg törölhet. Más most már talán nincs. Egyes templomokat még a templomfelelősök módosíthatnak. Valamint az egyházmegyék felelőse hozzáfér az egyházmegyéje minden templomához. Templomot létre jeleneg senki nem tud hozni. A felhasználók lemondhatnak user / miserend jogukról, de akkor nem tudják visszavenni ugyebár.  |
| regdatum      | datetime     | Nem  | Regisztráció dátuma. Hát vannak naaagyon régiek  |
| lastlogin     | datetime     | Nem  | Legutóbbi belépése. vigyázat, mert igazából fontos hogy lehessen null. regisztráció után például ha nem lépett be egyből, akkor ez null. Meg akkor is, ha 2015 óta nem lépett be... Elvileg az egyik cron job éjszakánként emlékeztetőket küld a régen vagy soha be nem lépetteknek és adott idő után (90 nap?) törlni is azokat   |
| lastactive    | datetime     | Igen | Amikor legutóbb az emberünk bármit csinált. Kattintott, tovább lépett, módosított, bármit. Ezt igazából csak a chat használja. ott segít, hogy jé, éppen mostanság itt van ő is. |
| email         | varchar(100) | Nem  | Valid email cím. Regisztrációkor erre megy egy email és abban van az első random jelszó amivel be tud lépni. Vagyis egy ideje csak validált email címmel tudnak belépni. Sajna textként elküldjük emailben a jelszót és reméljük hogy majd módosítja. Sok-sok régi felhasználónál nincs ellenőrizve az email cím. De szépen lassan kihalnak ők.  |
| notifications | 1 vagy 0  | Igen | Felhasználó a profilján állíthatja, hogy kapjon-e értesítő emaileket vagy nem. A templomok gondnokai (megy egyházmegye felelősei, meg miserend jogosultsággal rendelkezők) kapnak emaileket, ha jön észrevétel vagy jön kép. Később lehetne, hogy a kedvencelt templomok változásairól is menjen automatikus üzenet, meg ilyenek. Fél évente megy még üzenet, hogy légyszi nézz rá a templomodra. Az inaktivitás kapcsán mindig megy email notification 0 esetén is.   |
| becenev       | varchar(50)  | Nem  |  Regisztárciókor meg kell adni. De minek? Vonjuk össze a 'nev' mezővel és halál erre. |
| nev           | varchar(100) | Nem  | Regisztrációkor meg kell adni, általában teljen nevet használnak az emberek. Ezzel szólítjuk meg az emailekben például. |
| volunteer     | int(1)       | Nem  | Van egy évek óta hasnzálatlan és már elavult script ami kiválogat régen frissült templomokat és azokat átküldi hetente egyszer azoknak az önkénteseknek, akik vállalják hogy utána néznek pár templomnak. Ügyes a script mert figyel az átfedésekre és egyebekre is. Egy adventben működött és kb. 30 emberrel 500+ templom adatát frissítettük. Ennek a flag-je ez. A felhasználó tudja kapcsolgatni. Ha a "volunteer kampány" nincs bekapcsolva, akkor ez ne is jelenjen meg a profil oldalon szerintem.  |

