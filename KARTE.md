# Inhaltskarte

Automatisch erzeugt mit `werkstatt/werkzeuge/karte.py`. Stand: a4250f9, 2026-12-01: Fotokalender A4: Inhaltskarte aktualisiert

Vorgehen: Abschnitt hier finden → `grep -n "<Titel>" index.html` → nur diesen Bereich lesen.

## `index.html` – Hoch die Hände, Jahresende!
886 Zeilen, 86 KB.

**Bedien-Bereiche (HTML)**

- 503: `<section>` ${pid}
- 516: `<section>` wichteln
- 536: `<aside>` side

**Abschnitte im Code** (Suchbegriff = Titel)

| Zeile | Abschnitt | Funktionen |
|---|---|---|
| 216–252 | Hoch die Hände, Jahresende! — Kalender Buddy + Wichtelfreund | ownerOf, useFont, $, esc, uid, clamp, toast |
| 252–294 | Speicher: Supabase oder Demo im Browser | demoBackend, supaBackend |
| 294–318 | Bilder | img, isHeic, decodeFile, prepUpload |
| 318–323 | Kalendarium | daysIn, firstDow |
| 323–441 | Seite zeichnen (Einheit: mm) | photoCanvas, hex, coverDraw, rr, wrapLines, fontOf, textBox, drawPage, drawEl |
| 441–482 | Stile (Presets) | SCHRIFT, topOf, inBind, clearBind, applyPreset, defaultPage |
| 482–493 | Zustand | pageOf, pickMe |
| 493–527 | Startseite | renderMain, scheduleAll, thumbs |
| 527–744 | Editor | openEditor, closeEditor, fitCanvas, handlesOf, handleAt, cursorFor, scaleEl, bandBox, bandHandles, bandDist, edRender, toPage … +17 |
| 744–768 | Export | ensureFonts, waitImages, renderPrint, exportPDF, exportPNG |
| 768–841 | Wichtelfreund: Schloss-Prinzip | pwKey, makeKeys, sealFor, openBox, norm, assign, refreshWichtel, runDraw, modal, wichtelAction |
| 841–886 | Start | gate, migrateBind, bindCheck, start |
