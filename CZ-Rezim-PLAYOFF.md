# Režim PLAYOFF

## Vytvoření pavouka

Nastavte počet týmů, volitelně zapněte předkolo a zápas o třetí místo a použijte generování týmů. Aplikace podporuje pavouka až pro 28 týmů. Výchozí názvy kol lze upravit a jejich text se ukládá s projektem. Tloušťku čar, velikost písma, barvu a obrázek pozadí lze nastavit bez změny výsledků.

## Ovládání zápasů

Levým tlačítkem se upravuje tým nebo hodnota na vybraném místě. Pravým tlačítkem se vítěz posouvá do dalšího kola. U předkola aplikace používá uložené vazby do osmifinále; při přepsání jiného týmu vyžádá potvrzení. Plné spojnice zobrazují postup stejně jako ostatní části pavouka.

## Účastníci a nejlepší čas

Tabulka účastníků používá týmy z aktivního předkola a prvního kola bez duplicitních ID. Zobrazuje nastavitelné záhlaví, školu, soutěžícího a nejlepší platný čas odvozený z LAPS. Nejlepší čas má formát `MM:SS:mmm (milisekundy)` a neukládá se zpět do pojmenování týmů.

## START, odpočet a brána

START může spustit jednorázový odpočet a podle nastavení odeslat povel bráně. Je-li brána nakonfigurovaná, aplikace nedovolí START, dokud není dokončená synchronizace aktivního režimu a nepřijde `ready_playoff`. Tím se zabrání tomu, aby pozdější synchronizační příkaz zrušil právě zahájený start.

## Výsledky a export

Po dokončení zápasu postupte vítěze pravým tlačítkem a podle potřeby upravte výsledek. `Export do PDF PLAYOFF` vytvoří vektorový PDF pavouk včetně pozadí, názvů kol, týmů, propojení předkola a tabulky účastníků. Před ručními zásahy lze zapnout zámek úprav.
