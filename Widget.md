Jquery betöltése kell hozzá:
```
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
```
Aztán jöhet a script a _templom azonosítójával_ megadva:
```
<script src="http://miserend.hu/js/miserend.load.v1.js?templom=1" async></script>
```
Ugyan ez, de a misékhez tartozó "Kapcsolódó információk" nélkül:
```
<script src="http://miserend.hu/js/miserend.load.v1.js?templom=14&misemegj=off" async></script>
```
És meg lehet adni némi formázást is megfelelő urlencode-olt formában. A következő példa ezt próbálja meg: `width:50%;float:right`
```
<script src="http://miserend.hu/js/miserend.load.v1.js?templom=14&misemegj=off&style=width%3A50%25%3Bfloat%3Aright" async></script>
```
