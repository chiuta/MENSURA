# Jurnal de modificări — MENSURA

Format: SemVer MAJOR.MINOR.PATCH. Date: AAAA-LL-ZZ.

## 1.7.0 — 2026-12-26

- Data afișată lângă versiune (în pagină / în copia de siguranță) rămăsese la o lansare veche: aliniată cu `last-updated`.
- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.
- fff-kit 1.8.3 (sursa din hub, reinjectată): modulul quality — dialogul „Calitate și securitate” se deschide și la #/calitate, fără să încurce routerul aplicației; modulul bundle — copiile de siguranță salvate sub un slug cu majuscule (18–23 decembrie 2026) sunt recunoscute și aduse la slugul curent, fără suprascriere; modulul history — istoricul (instantaneele) salvat sub un slug cu majuscule (18–23 decembrie 2026) e copiat în baza curentă, fără suprascriere.

## Neversionat — 2026-12-13 (remedieri P0)

- Disclaimer vizibil permanent sub titlu (8 limbi): testele nu sunt validate psihometric, nu sunt un IQ «oficial», nu se folosesc pentru decizii de școală/angajare/diagnostic; trimitere la psiholog autorizat.
- Hash/dimensiune recalculate (nepotrivire preexistentă). MENSURA.html (versiune veche, separată) neatins.

## 1.6.12 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 1.6.11 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 1.6.10 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 1.6.9 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 1.6.8 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 1.6.1 — 2026-11-03

Destinații «Trimite către…» pentru pașaportul de învățare: adăugate FENARIUM și MENSURA (registrul de aplicații-țintă reinjectat din hub).

## 1.6.0 — 2026-11-03

Aducere la nivelul celorlalte aplicații „fără frontiere”:

- Nou (kit FFF 1.2.0: `core, store, dialog, label, bundle, qr, p2p, sync, history, bridge`): dialogul «Transparență» (clic pe versiune: rețea, stocare, permisiuni, SHA-256), copie de siguranță `.fff.json` (și criptată), sincronizare între dispozitive și istoric local; CSP strict (`connect-src 'none'`, scripturi doar cu hash); instalabilă (manifest + service worker, offline).
- Schimbat: `confirm()` nativ de la «Șterge datele» este înlocuit cu dialogul accesibil al kitului (Escape = anulare, focus pe «Anulează»).
- **Date existente: neschimbate.** Cheia de stocare `mensura.v1` avea deja prefixul aplicației, deci nu s-a mutat nimic și nu s-a șters nimic; testul `tests/mensura.test.mjs` pornește cu date din 1.5 și verifică octet cu octet că rămân intacte la pornire, la anularea ștergerii și la importuri ostile.
- Accesibilitate: puncte de reper (antet, `main`, subsol) în loc de `main role=tabpanel`; tablist/tabpanel legate prin `aria-controls`/`aria-labelledby`; banda de cifre derulabilă pe telefon e focalizabilă și etichetată (cheie nouă `aria_stats`, 8 limbi); tabul Atlas are titlu `h2` (ordinea titlurilor). axe-core: 0 violări în 8 scenarii (luminos/întunecat, 360/1366 px, pagină și dialog).
- Teste noi: `tests/mensura.test.mjs` (pornire fără erori/rețea/CSP, date vechi, dialoguri ale kitului, copie de siguranță, axe pe patru taburi și dialoguri, paritate pe 8 limbi și fără depășiri la 360 px, import ostil).
- `MENSURA.html` (copie identică a lui `index.html`) devine o pagină de redirecționare către `index.html`, ca să nu rămână o a doua versiune în urmă.

## 1.5 — 2026-11-03

Pașaport de învățare comun (`passport/fff`): «Notează în pașaport», repetiție eșalonată, certificat tipăribil.
