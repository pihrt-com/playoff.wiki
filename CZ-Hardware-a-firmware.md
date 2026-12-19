# Hardware a firmware

## Přehled

Hardware je volitelný. Aplikace funguje bez zařízení, s libovolným samostatným panelem nebo s úplnou sestavou brány a čtyř panelů. Zapojení, modely a firmware jsou ve složkách [Arduino](https://github.com/pihrt-com/playoff/tree/main/Arduino), [3D](https://github.com/pihrt-com/playoff/tree/main/3D) a v dalších částech hlavního repozitáře.

## Měřicí brána

Brána používá Arduino Mega a posílá události `ok`, `finish_a`, `finish_b`, `start_a`, `start_b`, `stop_a`, `stop_b` a `race_finished`. Firmware 1.9 vytváří 1kHz signál zesilovače na OC5A, pin 46, když je aktivní některý kombinovaný bzučák; pin 26 zůstává spínáním aktivního bzučáku. Reproduktor nepřipojujte přímo na GPIO a zachovejte PWM semaforu na pinech 9 a 10.

## Sedmisegmentové panely

ID1 a ID2 obvykle komunikují rychlostí 115200 baud a přijímají například `TXT:00.000`. Každý příkaz potvrzují `OK`. Aplikace při skutečném startu okamžitě odešle nulu a po dojezdu přesný konečný čas; dokončená dráha si výsledek ponechá, zatímco druhá může pokračovat.

## Maticové panely MAX7219

ID3 a ID4 používají firmware pro Arduino UNO/Nano a obvykle dvanáct modulů 8×8. Aktuální firmware umí čtyři, osm i dvanáct modulů, bezpečně zpracovává UTF-8 pro používanou evropskou diakritiku a nepodporované znaky nahrazuje `?`. Verze 1.2 doplňuje `Ć/ć`, `Ľ/ľ` a diakritiku v pevné části `FIX:`.

## Sériový protokol

Stabilní identifikátory a povely se nepřekládají: `PLAYOFF`, `LAPS`, `PROMO`, `GATE`, `ID1`–`ID4`, `PING`, `TXT:`, `FIX:`, `SCR`, `SPD:` a `CLS`. V aplikaci vždy přiřazujte panely podle COM portu; shodný CH340 nebo Nano popis sám neurčuje, zda jde o A nebo B.

## Bezpečné ověření

Nejdřív zapojte napájení a USB podle dokumentace konkrétní revize, potom nastavte COM port a použijte PING. Zkušební START provádějte až po potvrzené synchronizaci GATE a s bezpečným prostorem kolem semaforu a laserových vstupů. Automatické softwarové testy nenahrazují fyzické ověření zapojení, napájení, polarity, zesilovače a mechaniky.
