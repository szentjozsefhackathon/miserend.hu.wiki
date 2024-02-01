## service_hours
Az egyes misézőhelyekhez tartozó miserendnek az általános leírása és verzió követése. Ebből lehet levezetni majd, hogy egy konkrét napon mikor vannak szentmisék és mikor nincsenek.



| name | type | description|
| :---         |     :---:      |          :--- |
| church_id   | integer, non_null   | a misézőhely azonosítója (mint az url-ben)    |
| service_hours     | valami hosszú szöveg, lehet üres       | Egy megfelelő XML formátumban megadva, hogy milyen időszakban milyen misék vannak. A szintakszis leírását lást: #144    |
| ical   | string/varchar, lehet üres  | Egy hosszú url ami egy ical formátumú calendar fáljra mutat. Ha ez ki van töltve (és működik), akkor a konkrét nap konkrét miséit ebből generáljuk és a `service_hours`-t csak szépen megjenítjük|
| notes vagy hasonló  | nem túl hosszú szöveg   | kiegészítő szöveges megjegyzés. pl.: "péntekenként az alagsoron át lehet bejutni amisére. Korábban ez volt a `templom.misemegj` |
| user_id | integer, non_null | A felhasználó azonosítója, aki ezt a miserendet létrehozta (módosítván az előző verziót). Javítási javaslatnál is a jóváhagyó azonosítója és nem a beküldőé (aki vagy van, vagy nincs) |
| last_confirmation / confirmed / valami hasonló | datetype vagy timestamp vagy hasonló, nem lehet üres | Legtöbb helyen csak az év-hónap-nap formában írjuk ki. Ez az nap amikor létrejött ez a miserend, vagy amikor később egy illetékes kijelentette, hogy ez még mindig a helyes időpont |
| change_notes vagy hasonló | nem túl hosszú szöveg, lehet üres | Belső megjegyzés, ami a szerkesztői felületen látszik csak. Itt lehet a változásról mondani valamit. Pl.: "minden esti mise megszűnt" vagy "egy mebízható betelefonáló kérésére módosítottuk". Ennek az API-ban talán ki sem kell menjen, mert az csak archiv szempontjából izgalmas. |

Egyetlen church_id -hez több sor is tartozik, az idők során egész sok. Mert minden változás a service_hours / ical / notes mezőkben az magával rántja, hogy új sor jöjjön létre a táblába. Egy misézőhely aktuálisan érényes mierend leírását úgy kapjuk meg hogy a táblát időrendbe helyezzük és az adott church_id-t lekérdezve az ELSŐ eredményt vesszük figyelembe.

Kapcsolódások: a kintről beérkezett miserend javaslatokat, amikben már konkért xml-t küldenek át átnézésre, azokat külön táblába érkeztetjük és kezeljük.

