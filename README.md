# TRAMA

**Minimalist Digital Wardrobe & Smart Outfit Generator (PWA)**

[Italiano](#italiano) · [English](#english)

---

## Italiano

**TRAMA** è una Progressive Web App (PWA) dal design editoriale e minimalista, progettata per digitalizzare il proprio guardaroba, catalogare ogni capo nei minimi dettagli e generare abbinamenti armoniosi dal più sportivo al più formale.

Funziona su **PC (Windows/Mac)**, **Android** e **iPhone/iPad (iOS)** come una vera app nativa installabile, con sincronizzazione automatica sul Cloud tramite account Google e supporto offline.

### Funzionalità principali

* **Catalogazione completa del guardaroba:** organizza tutti i tuoi capi in 7 sezioni (*Pantaloni & Shorts, Maglie & Camicie, Felpe & Maglieria, Giubbotti & Capispalla, Scarpe, Cinture, Borse & Zaini*) con **40 sottocategorie**, campo **Marca/Brand**, **17 materiali**, **6 livelli di stile**, **8 stagioni** e ricerca rapida per nome o brand.
* **Rimuovi Sfondo AI integrato (100% privato):** trasforma qualsiasi foto scattata in casa in uno scatto pulito stile catalogo. Il modello di Intelligenza Artificiale gira direttamente sul dispositivo, elimina lo sfondo, ritaglia e centra il capo su sfondo trasparente (adattandosi perfettamente sia al tema Chiaro che alla Dark Mode).
* **Ricerca foto ufficiali & Incolla rapido:** inserisci marca e modello per cercare al volo le immagini ufficiali online, copiarle e incollarle direttamente dentro TRAMA con un tap (o `Ctrl + V` su PC), senza doverle salvare in galleria.
* **Lookbook minimalista & Carosello su card:** interfaccia essenziale senza riquadri superflui, con scorrimento delle foto multiple direttamente sulle card dell'armadio e **scheda dettaglio tecnica** ordinata al clic.
* **Campionatore colore reale dalla foto:** un contagocce integrato rileva la sfumatura esatta direttamente dal tessuto della foto (salvia, ottanio, tortora, bordeaux, denim, ecc.) ignorando eventuali sfondi trasparenti e usandola per gli abbinamenti.
* **Conversione automatica delle taglie:** inserisci la taglia una sola volta e ottieni subito le equivalenze internazionali (**EU/IT, US, MX, UK, INT**) per maglie, capispalla, pantaloni, scarpe, cinture e borse.
* **Generatore di outfit intelligente:** combina automaticamente capi, capispalla, cinture, scarpe e borse valutando armonia cromatica, stile, stagione e coerenza sartoriale tra cintura e scarpe.
  * **Rotazione guardaroba:** genera look puntando sui *Capi più usati (Preferiti)*, sui *Capi meno usati* (per riscoprire vestiti dimenticati) o su un *Mix generale*.
  * **Blocca & Reroll:** fissa i capi che vuoi indossare e rigenera solo quelli sbloccati, oppure sostituisci un singolo elemento con un tocco.
* **Condivisione rapida su WhatsApp:** condividi ogni capo con un tap inviando le foto reali insieme alla scheda tecnica formattata (marca, colore, materiale, taglie internazionali, stile e stagione).
* **Esperienza Mobile-First nativa:** animazione di apertura (*Splash Screen*), guida interattiva al primo accesso (sempre richiamabile da *Account*), **Dark Mode**, **Profilo personale** per salvare le proprie taglie, **Bottom Sheet** nativi, barra inferiore fissa, vista a **2 o 3 colonne** su telefono e backup manuale in JSON.

### Come installare TRAMA
* **Android (Chrome):** apri il link dell'app -> menu `⋮` -> **Installa app**.
* **iPhone / iPad (Safari):** apri il link in Safari -> tasto **Condividi** -> **Aggiungi alla schermata Home**.
* **PC (Chrome / Edge):** apri il link -> icona **Installa** nella barra degli indirizzi.

### Privacy
Il repository contiene esclusivamente il codice dell'interfaccia. L'elaborazione AI per la rimozione dello sfondo avviene localmente nel browser, mentre foto, capi, profilo e look salvati sono protetti e isolati sul proprio spazio personale tramite autenticazione Google (Firebase).

---

## English

**TRAMA** is an editorial minimalist Progressive Web App (PWA) designed to digitize your wardrobe, catalog every piece down to the finest detail, and generate balanced outfits ranging from sporty to formal.

It runs across **Desktop (Windows/Mac)**, **Android**, and **iOS (iPhone/iPad)** as a native-feeling installable app with real-time Google Cloud sync and offline support.

### Key Features

* **Complete Wardrobe Cataloging:** organize items across 7 sections (*Bottoms, Tops & Shirts, Knitwear & Hoodies, Outerwear, Shoes, Belts, Bags & Backpacks*) with **40 subcategories**, **Brand** tagging, **17 fabrics/materials**, **6 formality levels**, **8 seasonal options**, and instant name/brand search.
* **Built-in Client-Side AI Background Removal:** turn casual home-taken photos into clean studio-style cutouts directly on your device—100% free and private—with automatic subject centering and transparent backgrounds that blend seamlessly into both Light and Dark Mode.
* **Official Product Search & Instant Clipboard Paste:** enter a brand and item name to quickly search official product photos online, copy an image, and paste it straight into TRAMA with one tap (or `Ctrl + V` on desktop) without cluttering your camera roll.
* **Minimalist Lookbook & Inline Photo Carousel:** borderless editorial layout allowing you to swipe through multiple photos directly on wardrobe cards, and tap any item to open a clean structured technical detail sheet.
* **Real Color Eyedropper:** sample exact fabric shades directly from any photo (automatically ignoring transparent cutout edges); the built-in HSL color engine identifies tones and uses them for outfit harmony.
* **Automatic International Size Converter:** enter a garment's size once to automatically view equivalent sizes across **EU/IT, US, MX, UK, and INT** standards for tops, outerwear, trousers, shoes, belts, and bags.
* **Smart Rule-Based Outfit Generator:** builds cohesive 6-slot outfits (outerwear, top, bottom, belt, shoes, bag) using color theory, formality matching, seasonal fit, and classic sartorial rules such as belt-to-shoe coordination.
  * **Wardrobe Rotation Modes:** focus on *Most Used (Favorites)*, *Least Used* (to rediscover neglected items), or a *General Mix*.
  * **Lock & Reroll:** lock pieces you want to wear and reroll only the unlocked slots—or swap any single piece individually.
* **One-Tap WhatsApp Sharing:** share any item's real photos together with a neatly formatted technical spec card directly to WhatsApp via native mobile sharing (with WhatsApp Web & download fallback on desktop).
* **Native Mobile-First UX:** animated splash screen, interactive onboarding tutorial (replayable anytime from *Account*), **Dark Mode**, personal **Profile** for saving your sizes and default style, native mobile **Bottom Sheets**, fixed tab bar, **2- or 3-column** mobile grid toggle, and full JSON backup export/import.

### How to Install
* **Android (Chrome):** open the app URL -> menu `⋮` -> **Install app**.
* **iPhone / iPad (Safari):** open the app URL in Safari -> **Share** -> **Add to Home Screen**.
* **Desktop (Chrome / Edge):** open the app URL -> click the **Install** icon in the address bar.

### Privacy
This repository contains only the front-end application code. AI background removal runs entirely locally in your browser, and all uploaded photos, garments, profile data, and saved outfits are stored privately and isolated per user via Google Authentication (Firebase).
