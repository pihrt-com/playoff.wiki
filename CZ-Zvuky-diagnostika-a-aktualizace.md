# Zvuky, diagnostika a aktualizace

## Knihovna zvuků

Dialog Zvuky nabízí vestavěná krátká a dlouhá pípnutí a import WAV nebo MP3 do `~/.playoff_assets/sounds`. Pro každou událost lze samostatně zvolit soubor, zapnutí a hlasitost 0–100 %. Test funguje i u vypnuté události a lze importovat více souborů najednou.

## Události a přehrávání

Zvuky lze přiřadit k úspěšnému nebo odmítnutému STARTu, konci odpočtů, předstihu LAPS, PROMO, postupu týmů, ovládání dvojice a výpadku či potvrzené obnově GATE a ID1–ID4. Přehrávání běží mimo Tk vlákno a při vytížení nehromadí staré požadavky. Stop zvuku ukončí aktuální i rozpracované přehrání, ale další zvuky zůstávají dostupné.

## Debug

`Nastavení → Debug` zobrazuje dostupné COM porty, port a rychlost brány, stav jejího čtení, všechna ID panelů, chyby, fronty a historii událostí. `Ověřit USB (PING)` bezpečně ověří otevřená zařízení bez spuštění závodu. Při hlášení chyby zkopírujte relevantní události, verzi aplikace, použitý režim a označení zařízení; neposílejte API klíče ani jiná přístupová data.

## Automatická aktualizace

Kontrola při spuštění běží na pozadí a bez dialogu, pokud není novější verze nebo internet není dostupný. Ruční kontrola výsledek zobrazí. Před aktualizací aplikace ukáže číslo nové a současné verze a poznámky z manifestu.

Updater přijímá pouze přesnou HTTPS adresu oficiálního release, kladnou velikost a 64znakový SHA-256. Instalátor stahuje do `.part`, kontroluje velikost i hash a teprve potom jej spustí. Okno ukazuje fázi, průběh, bajty, procenta a události; po chybě nabízí opakování nebo návrat do původní aplikace. Od verze 1.0.45 se i návrat spouští s vlastními daty Tcl/Tk.

## Když aktualizace selže

Ověřte připojení, otevřete nejnovější [Release](https://github.com/pihrt-com/playoff/releases/latest) a stáhněte Setup ručně. HTTP 404 obvykle znamená nesoulad tagu a názvu souboru; chyba integrity znamená jinou velikost nebo SHA-256 a takový instalátor se nespouští. Částečný `.part` soubor updater po chybě nebo zrušení odstraní.
