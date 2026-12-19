# Instalace, jazyky a hlavní rozhraní

## Instalace a portable verze

Na stránce [Releases](https://github.com/pihrt-com/playoff/releases/latest) jsou dva soubory. `PlayoffSetup_<verze>.exe` nainstaluje aplikaci a updater, zatímco `PlayoffPortable_<verze>.exe` lze spustit přímo. Instalátor při aktualizaci nepřepisuje existující zástupce na ploše, takže Windows zachová jeho umístění; úplná odinstalace zástupce odstraní.

## Nastavení uživatele

Aplikace ukládá uživatelské volby do `%USERPROFILE%\.playoff_settings.json`. Patří sem jazyk, časovače, USB porty, obsah panelů, rychlosti, zvuky a další výchozí hodnoty. Soutěžní projekt lze samostatně uložit do `.setup` nebo přenosného ZIPu. Při hledání chyby soubor nemažte bez zálohy; nejprve použijte Debug a export nastavení.

## Jazyky

Rozhraní podporuje češtinu, slovenštinu, angličtinu a němčinu. Změna v `Nastavení → Jazyk` se uloží a aplikace se restartuje, aby se znovu vytvořila všechna menu a okna. Od verze 1.0.45 se nová zabalená instance spouští s vlastními dočasnými daty Tcl/Tk, takže přepnutí jazyka nezpůsobí chybu chybějícího `init.tcl`.

## Horní lišta

Horní lišta obsahuje stav editace, indikátory `GATE` a `ID1` až `ID4`, přepínače PLAYOFF/LAPS, PROMO, datum a čas, časy drah A/B, zastavení zvuku a START. Červená znamená nedostupné zařízení nebo chybu, žlutá probíhající obnovu a zelená potvrzenou připravenost. GATE patří měřicí bráně; ID1–ID4 patří samostatným panelům.

## Nabídka Nastavení

Ozubené kolo otevírá přípravu soutěže, jazyk, počet a generování týmů, pojmenování týmů, předkolo, třetí místo, LAPS, ROBO, pozadí a vzhled, zámek úprav, ukládání, odpočet, časomíru, PROMO, USB, zvuky, PDF exporty, celou obrazovku, nápovědu, Debug a kontrolu aktualizace. Zámek chrání ruční změny pavouka a výsledků, ale neblokuje USB, LAPS, ukládání ani export.

## Příprava soutěže

Průvodce postupně vytvoří pavouka, otevře pojmenování týmů, pomůže ověřit zařízení, vyžádá potvrzený zkušební START a nabídne uložení konfigurace. Je to doporučený postup před novou soutěží, protože spojuje nastavení, hardware a uložení do jednoho kontrolovaného toku.
