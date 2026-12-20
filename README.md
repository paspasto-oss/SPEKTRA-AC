# SPEKTRA AC · Meranie okruhu

Mobilná servisná aplikácia pre chladenie a tepelné čerpadlá. Zo zadaných tlakov a teplôt vypočíta prehriatie (SH) a podchladenie (SC), vyhodnotí stav chladiaceho okruhu a obsahuje P–T prevodník, schému okruhu so simulátorom porúch a archív meraní.

## Funkcie

- Chladivá R32, R410A, R290, R134a a R22, režim chladenie alebo kúrenie, škrtiaci prvok EEV, TXV alebo kapilára
- Tlak v bar (g), bar (abs) alebo psig
- Vyhodnotenie príčiny odchýlky a zoznam toho, čo skontrolovať
- Schéma okruhu so živými hodnotami a simulátor porúch s grafmi podľa vonkajšej teploty
- Archív meraní v prehliadači a kopírovanie protokolu

## Použitie

Aplikácia je jeden súbor `index.html` bez závislostí a bez zostavovania. Otvorte ho v prehliadači alebo ho nasaďte ako statickú stránku (GitHub Pages, Vercel, Netlify).

## Inštalácia na mobil

Stránka je aplikácia PWA: v Chrome na Androide zvoľte ⋮ → **Inštalovať aplikáciu** (alebo **Pridať na plochu**), v Safari na iPhone **Zdieľať → Pridať na plochu**. Aplikácia sa potom otvára na celú obrazovku a po prvom načítaní funguje aj bez internetu. Súbory v repozitári: `index.html`, `manifest.webmanifest`, `sw.js` a ikony `icon*.png` a `icon.svg`.

## Obmedzenia

- Tabuľky tlak–teplota sú orientačné, pre čisté chladivá bez teplotného sklzu v rozsahu −40 až +60 °C.
- Simulátor je zjednodušený model a ukazuje smer a veľkosť zmien, nie presné hodnoty konkrétnej jednotky.
- Aplikácia pomáha pri diagnostike a nenahrádza servisný návod výrobcu.
- Zásahy do chladiaceho okruhu smie robiť len osoba s platným oprávnením pre chladivá.
