# Týmy, ROBO a soubory

## Pojmenování týmů

Dialog Pojmenování týmů ukládá pro každé textové ID školu, soutěžícího a kompatibilní starší údaje. ID se porovnává přesně: `3` neodpovídá `03` ani `+3`. Název tabulky a její čtyři záhlaví lze upravit. Nejlepší čas se vždy odvozuje z platných jízd LAPS a nevkládá se natrvalo do pojmenování.

## Excel

Import Excelu přijímá prázdné volitelné buňky. Export používá čtyři sloupce ID, škola, soutěžící a nejlepší čas; poslední buňka obsahuje pouze celé milisekundy, nikoli formátovaný text. Před hromadným importem je vhodné uložit aktuální `.setup`.

## Online import ROBO

Nastavení ROBO obsahuje HTTPS adresu API, klíč a pravidla pro předkolo a osmifinále. Náhled i potvrzení importu jsou dostupné pouze se zapnutým předkolem. Aplikace používá pořadí `rank` vrácené ROBO API, nikoli vlastní přepočet podle času, a před potvrzením zobrazí týmy, pravidla a místní čas vytvoření dat.

Výchozí klíč umísťuje pořadí 9 až 24 do předkola a přímé nasazení 1, 8, 5, 4, 3, 6, 7 a 2 do osmifinále. Osm vítězů předkola má uložené cílové pozice. Chybějící pořadí, duplicita, neplatná odpověď nebo nezabezpečená URL import zastaví s chybou.

## Formáty ukládání

`Uložit do souboru (pouze nastavení)` zapisuje JSON do `.setup` nebo `.json`. Soubor obsahuje pavouka, vzhled, týmy, LAPS, USB a ostatní volby, ale nebalí externí média. `Uložit do složky (ZIP)` přidá `settings.json`, vlastní zvuky a použité obrázkové pozadí. Při načtení ZIPu se očekávaná média obnoví do místního úložiště a vlastní zvuky se ověří podle obsahu.

## Zpětná kompatibilita

Starší `.setup` soubory se doplňují bezpečnými výchozími hodnotami. Původní pole `desc` se načte jako škola, starší projekty bez LAPS historie začnou s prázdnou historií a maximem 40. Nové volitelné funkce nemají měnit dřívější chování projektu bez výslovného nastavení.
