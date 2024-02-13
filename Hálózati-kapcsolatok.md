A weboldal fogad http és https kéréseket. A http-n érkező kéréseket át kell irányítani https-re.

## Docker

Docker container létrehozásakor az alap image-k letöltéséhez a docker hub-bal kommunikál, a csomagok frissítéséhez és a php kiterjesztések telepítéséhez alap apt szerverrel (host?) kommunikál a rendszer.
Node telepítését a nodejs.org-ról vett binárisokkal végezzük.

## Levelezés

?

## API hívások

- Breviárium

Az aktuális napi breviáriumot egyszer szedi le a `https://breviar.kbs.sk` hostról. 1 másodperces timeouttal kapcsolódik és 24 óráig gyorstárazza (aktuális nap a gyorstárazás kulcsa).

- Közösségek

Egyes templomok közösségeit a `https://kozossegek.hu` hostról szedi. 1 másodperces timeouttal kapcsolódik és 7 napig gyorstárazza a kapott adatokat.