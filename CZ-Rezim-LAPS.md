# Režim LAPS

## Dvojice týmů

LAPS pracuje s lichou a sudou dvojicí, například 1/2, 3/4 nebo 5/6. Modrá tlačítka `Tým`, `+` a `−` přepínají dvojice po dvou bez cyklického návratu. Nastavitelné maximum je sudé číslo nejméně 2, výchozí hodnota je 40 a nelze je snížit pod tým, který už má výsledky.

## Záznam jízdy

Každý záznam obsahuje ID týmu, pořadí jeho jízdy, datum vložení, formátovaný čas, přesné milisekundy a stav platnosti. Historie a další číslo jízdy zůstávají oddělené pro každý tým i při přepínání dvojic. Horní část zobrazuje školu a soutěžícího pouze při přesné textové shodě ID pojmenovaného týmu.

## Platnost a nejlepší čas

Řádek lze označit jako neplatný a později obnovit. Neplatné záznamy jsou přeškrtnuté. Zelený nejlepší čas ignoruje ručně zneplatněné jízdy a časy kratší než 10 sekund; vybere nejnižší zbývající hodnotu. Pokud žádná jízda podmínky nesplní, nejlepší čas zůstane prázdný.

## Záhlaví a mazání

Každá tabulka A a B má pět samostatně upravitelných modrých záhlaví. Kliknutí otevře editaci, pokud není zapnutý zámek. Červená tlačítka mažou A, B nebo obě právě zobrazené tabulky po potvrzení. Úplné vymazání všech týmů je v podmenu LAPS a v hlavní akci Vymazat všechno.

## Opakovaný odpočet

Povolený odpočet se v LAPS zobrazuje dole. Pravým tlačítkem se nastavuje společné maximum `MM:SS`, levým se cyklus spustí nebo vrátí na maximum. Po nule automaticky začne další cyklus. Posledních 10 sekund střídá pozadí mezi černou a červenou; hodnota `00:00` se nespustí.

## Uložení a PDF

`.setup` ukládá aktivní dvojici, úplnou historii `laps_teams`, vlastní záhlaví a maximum týmů. `Export do PDF LAPS` vytvoří jednu stránku A4 na šířku pro každý nakonfigurovaný tým, včetně prázdných týmů, školy, soutěžícího, nejlepšího času, barev stavů a přeškrtnutých neplatných jízd.
