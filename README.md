# NU POGODI! — prezident bojuje s motoristy

Parodie na sovětskou kapesní LCD hru **Nu, pogodi!** (Elektronika IM-02, 1984).
Místo vlka chytajícího vajíčka tu prezident Petr Pavel zastavuje ústavou autíčka,
která se řítí ze čtyř ramp.

## Spuštění

Stačí otevřít [index.html](index.html) v prohlížeči. Žádná instalace,
žádné závislosti — všechno (HTML, CSS, JavaScript, grafika i zvuk) je v jednom souboru.
Stránka [jak-vznikla.html](jak-vznikla.html) popisuje, jak hra vznikala.

## Ovládání

- **← →** přepínají stranu, **↑ ↓** výšku ústavy
- na mobilu ťukni do příslušného rohu displeje
- tlačítko **HRA** spustí novou hru, **ZVUK** zapíná/vypíná zvuk

## Pravidla

- Autíčka sjíždějí ze čtyř ramp, chytáš je ústavou na konci rampy.
- Každé chycené auto = 1 bod, hra postupně zrychluje.
- Minuté auto dopadne na kola a s vítězným zatúrováním ujede — ztrácíš život.
- Máš tři auta v záloze, za každých 50 bodů dostaneš jedno zpátky.
- Třetí ujeté auto znamená konec hry.

## Technika

- Čisté HTML + CSS + vanilla JavaScript, bez frameworků a knihoven
- Displej je SVG s „duchovými“ segmenty (jako u skutečných LCD her — všechny
  sprity jsou vykreslené trvale a jen se jim přepíná průhlednost)
- Zvuky generuje Web Audio API (čtvercové pípání + syntetizované túrování motoru)
- Hlava prezidenta je PNG vložené přímo v souboru jako base64
