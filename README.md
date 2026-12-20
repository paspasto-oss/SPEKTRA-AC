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

## Synchronizácia archívu

Archív sa dá ukladať do súkromného cloudu (Firebase, plán Spark je zadarmo a nevyžaduje platobnú kartu) a čítať na každom zariadení po prihlásení cez Google. Meranie sa ukladá aj bez internetu a odošle sa po pripojení. Údaje vidí len prihlásený používateľ, ktorý ich vytvoril.

1. Na <https://console.firebase.google.com> zvoľte **Add project**, zadajte názov a Google Analytics vypnite.
2. **Build → Authentication → Get started → Sign-in method → Google → Enable**, vyberte e-mail podpory a uložte.
3. V **Authentication → Settings → Authorized domains** pridajte doménu aplikácie (napríklad `spektra-ac.vercel.app`).
4. **Build → Firestore Database → Create database**, poloha napríklad `eur3` (Európa), režim **Production**.
5. V záložke **Rules** vložte obsah súboru `firestore.rules` a stlačte **Publish**.
6. V **Project settings (ozubené koleso) → Your apps** zvoľte ikonu webu `</>`, zaregistrujte aplikáciu a skopírujte objekt `firebaseConfig`.
7. V repozitári otvorte súbor `firebase-config.js`, nahraďte `window.FIREBASE_CONFIG = null;` skopírovanou konfiguráciou v tvare `window.FIREBASE_CONFIG = { ... };` a uložte (commit). Vercel stránku nasadí sám.
8. V aplikácii otvorte **Archív** a stlačte **Prihlásiť sa cez Google**. Merania z tohto zariadenia sa nahrajú a na ďalších zariadeniach sa objavia po prihlásení.

Poznámky:

- Konfigurácia (`apiKey` a ďalšie) nie je tajná. Ochranu zabezpečujú pravidlá Firestore a prihlásenie.
- Po odhlásení sa archív z cloudu z daného zariadenia odstráni, v cloude zostáva. Merania, ktoré sa ešte neodoslali, na zariadení zostanú.
- Zmazanie merania sa prenesie do cloudu a na ostatné zariadenia.
- Ak prihlásenie vráti chybu `unauthorized-domain`, doplňte doménu podľa kroku 3. Pri chybe `permission-denied` skontrolujte pravidlá z kroku 5.

## PDF protokol

Na karte **Meranie** tlačidlo **Zdieľať PDF protokol** vytvorí jednostranový protokol (vzhľad: Všeobecné informácie, Informácie o prístroji, Parametre merania, Meranie, Vyhodnotenie, podpis) a otvorí zdieľanie v mobile (WhatsApp, e-mail, Disk...). Ak zariadenie zdieľanie súborov nepodporuje, PDF sa stiahne. V **Archíve** je pri každom meraní tlačidlo **PDF**.

V časti **Údaje do PDF protokolu** sa vypĺňa zákazník, adresa, číslo protokolu, údaje firmy (predvyplnené Spektra install, s logom v hlavičke, technik Pavol Pastorek, pečiatka a podpis v dolnej časti), technik a merací prístroj so sériovým číslom. Údaje firmy, technika a prístroja sa pamätajú v zariadení. PDF je obrázok strany (text sa v ňom nedá označiť). Zákazník a adresa sa ukladajú spolu s meraním.

## Obmedzenia

- Tabuľky tlak–teplota sú orientačné, pre čisté chladivá bez teplotného sklzu v rozsahu −40 až +60 °C.
- Simulátor je zjednodušený model a ukazuje smer a veľkosť zmien, nie presné hodnoty konkrétnej jednotky.
- Aplikácia pomáha pri diagnostike a nenahrádza servisný návod výrobcu.
- Zásahy do chladiaceho okruhu smie robiť len osoba s platným oprávnením pre chladivá.
