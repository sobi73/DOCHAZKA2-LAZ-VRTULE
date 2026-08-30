VRTULE LÁZ – DOCHÁZKA
AKTUÁLNÍ PWA PRO GITHUB PAGES / iPHONE 15 PRO

ÚPRAVY V TÉTO VERZI
- použito přesně klubové logo dodané v posledním požadavku
- logo je menší a je přímo v horní modré liště
- spodní navigační tlačítka jsou větší a dobře ovladatelná na iPhone 15 Pro
- 15 výchozích hráčů
- hráči lze přidávat, upravovat a mazat
- u hráče je jméno, telefon, e-mail a číslo dresu
- tréninky i zápasy
- docházka: U KAŽDÉHO HRÁČE JE JEDNO ROZBALOVACÍ MENU
    / Účast
    – Neúčast
    0 Omluven
- rychlé hromadné nastavení docházky
- statistiky
- tisk jednotlivé akce
- tisk statistické tabulky: jména vlevo, datumy akcí nahoře
- / = účast, 0 = omluven, – = neúčast
- tisk / uložení do PDF přes systémový tisk
- záloha a obnova dat
- PWA a offline cache

NA GITHUB NAHRAJ VŠECHNY SOUBORY DO KOŘENE REPOZITÁŘE:
index.html
style.css
app.js
manifest.json
sw.js
logo.jpg

Poté GitHub → Settings → Pages → Deploy from branch → main → / (root).

Na iPhonu otevři GitHub Pages adresu v Safari a zvol:
Sdílet → Přidat na plochu.

POZOR:
Pokud prohlížeč stále ukazuje starou verzi, je potřeba obnovit GitHub Pages cache
a aplikaci na iPhonu zavřít/otevřít. Tato verze má nový Service Worker cache klíč.
