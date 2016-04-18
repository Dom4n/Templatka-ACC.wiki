# PRZYDATNE KOMENDY / SKRYPTY

## Łatwe


## Średnio - zaawansowane

### Jak uszkodzić czesc pojazdu? 
(kolo, silnik etc.. dziala rowniez na ludzi)

Postaw to co chcesz uszkodzic w edytorze, ustaw swoja grywalna jednoste obok tego czegos.  
Ustaw nazwe zmiennej temu obiektowi (np. `hmmv1`)  
Uruchom misje, popatrz na ten pojazd.  
Kliknij ESC, w konsoli deweloperskiej wklej:  
`copyToClipboard str getAllHitPointsDamage cursorTarget;`  
Alt+Tab do pulpitu, wejdź w notatnik, wklej zawartosc schowka.  
Zobaczysz duzo opisu co moze zostac zniszczone w danym obiekcie (pojezdzie, czlowieku).  
Ustal sobie co chcesz zniszczyc, np. `HitEngine`  
Aby od początku misji silnik był zniszczony wejdź do initu tej jednostki (tam gdzie ustalałeś jej nazwę zmiennej) i wklej:  
`this setHitPointDamage ["hitEngine", 1.0];`  
Ta komenda całkowicie zniszczy silnik pojazdu w którego inicie została wykonana.  
Zamiast słówka `this` możesz użyć "hmmv1" w dowolnym obiekcie, np. w wyzwalaczu. Otwiera to dużo możliwości.

## Trudne