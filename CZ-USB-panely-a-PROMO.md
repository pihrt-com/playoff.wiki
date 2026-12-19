# USB, panely a PROMO

## Nezávislá zařízení

Playoff spravuje až pět volitelných zařízení: měřicí bránu `GATE`, sedmisegmentové panely `ID1` a `ID2` a maticové panely `ID3` a `ID4`. Každé zařízení má vlastní COM port; volba Nepoužívat se ukládá jako prázdný port. Stejný aktivní COM port nelze přiřadit více zařízením.

## Obsah panelů

Každý panel ukládá samostatnou volbu pro PLAYOFF a LAPS. Obsah může být odpočet, čas dráhy A/B nebo tým A/B se soutěžícím. Maticové panely navíc podporují kombinaci odpočtu vlevo a stopek A nebo B vpravo a režim `FIX:`, kde je označení týmu pevné a jméno se roluje vpravo.

## Rychlost a komunikace

Každý panel má vlastní rychlost `SPD:`; výchozí hodnota je 250 ms pro sedmisegmentový a 65 ms pro maticový panel. Odesílání nejnovější hodnoty slučuje zastaralé průběžné časy, takže se fronta nezvětšuje. Odpovědi `OK` se před dalším příkazem odčerpají a chyba jednoho panelu nesmí zavřít ostatní.

## Stav a obnova

Červený indikátor znamená chybu nebo chybějící port, žlutý probíhající pokus o obnovu a zelený potvrzené `CLS`, rychlost, aktuální obsah a PONG. Po návratu panelu se obnoví jen dané ID. Po návratu brány se znovu otevře port, spustí čtení, odešle `sync` a aktivní `mode_playoff` nebo `mode_laps`; zelená se zobrazí až po odpovědi `ready_*`.

## TEST, RESET a PING

USB dialog nabízí TEST a RESET pro každé ID a samostatný reset GATE. TEST běží mimo hlavní vlákno a ověřuje PING/PONG. Reset panelu neovlivní bránu ani jiné panely; reset GATE neuzavře panely. Výsledky a technické chyby se zapisují do Debugu.

## PROMO

Propagační text je dostupný jen v klidovém stavu. Podporuje plynulou rotaci řízenou aplikací, rolování firmware příkazem `SCR` a statický `TXT`. Text má nejvýše 79 základních znaků bez diakritiky a rychlost odpovídá 1 až 20 znakům za sekundu. START nebo potvrzená změna PLAYOFF/LAPS PROMO ukončí a obnoví běžný obsah i vlastní rychlost každého panelu.
