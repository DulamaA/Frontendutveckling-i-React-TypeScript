# React Beställningswidget för KronoX
Detta repository fungerar som teknisk dokumentation och portfolio för mitt arbete under LIA 2, där jag utvecklade en beställningswidget i React och TypeScript för KronoX. Projektet utvecklades inom en privat företagsmiljö, därför publiceras inte källkoden här.

# Projektöversikt

Under min LIA arbetade jag med att utveckla en React-widget för att skapa och hantera beställningar i KronoX.
Applikationen byggdes med fokus på:

- komponentbaserad arkitektur
- återanvändbar kod
- TypeScript-typning
- state management med React hooks
- användarvänlighet och tillgänglighet
- förberedelse för backend/API-integration

# Funktionalitet

Systemet stödjer:
- Skapa nya beställningar
- Hantera flera pass per beställning
- Redigera och ta bort pass
- Spara som utkast
- Skicka beställningar
- Redigera befintliga beställningar
- Konferensbeställningar med eget flöde
- Dynamiska dropdowns och modals
- Resurshantering via trädstruktur
- Rich text-editor för moment
- Keyboard accessibility

# Konferensbeställningar

Jag implementerade även stöd för konferensbeställningar med ett separat och förenklat passflöde.
Konferenspass använder:
- datum/tid
- lokal
- moment
- fakturauppgifter

Följande fält döljs för konferens:
- kurs
- program
- signatur
- hjälpmedel
- aktivitetstyp
- bokningstyp

Systemet stödjer fortfarande flera konferenspass för exempelvis:
- konferenser över flera dagar
- flera grupprum
- olika lokaler per dag

# Design & UX

Utöver implementation ansvarade jag även för design och användarflöden för beställningsdelen i systemet.

Arbetet inkluderade:
- wireframes och UI-design i Figma
- planering av användarflöden
- strukturering av modals och formulär
- förbättring av dropdowns och tabeller
- UX-anpassningar för olika beställningstyper
- accessibility och tangentbordsnavigation

Designarbetet genomfördes iterativt under cirka tre månader i nära dialog med handledare och krav från verksamheten.

# UI / UX

Under utvecklingen arbetade jag mycket med:
- responsiva tabeller
- custom dropdowns
- modal-flöden
- toast-notiser
- fokus-styles för tangentbordsnavigation
- förbättrad användarupplevelse för passhantering
- tydligare visualisering av beställningstyper

# Teknisk stack
- React
- TypeScript
- CSS
- ReactQuill
- Hooks
- Component-based architecture

# Arkitektur

Projektet delades upp i: komponenter, hooks, typer/interfaces, modaler, utilities, data/mockdata, sidor/views.

# API-förberedelse

Frontend byggdes för att senare kunna kopplas mot backend via fetch/API.
Exempel:
- GET /api/widget/load
- POST /api/widget/save
Under LIA användes mock-data och lokal state medan backend fortfarande utvecklades.

# Enterprise / Hybrid Architecture

Projektet utvecklades i en hybridmiljö där React integrerades i ett server-renderat CMS (Java Servlet / WildFly).

Arbetet inkluderade:
- React-islands i server-renderad HTML
- AJAX-baserad kommunikation mot backend
- CSRF/session-hantering
- CSP nonce-kompatibel script-loading
- data-attribut för bootstrap-konfiguration
- förberedelse för enterprise-deployment i WildFly

# Tillgänglighet (Accessibility)

Jag implementerade även grundläggande accessibility-stöd:
- tangentbordsnavigation
- Escape för att stänga modals
- focus-styles
- bättre tabbning mellan formulärfält

# Screenshots

## Figma design

![Figma design](screenshots/FigmaPrototyp.jpg)

## Mina beställningar

![Mina beställningar](screenshots/bestallningar.jpg)

## Skapa ny beställning

![Ny beställning](screenshots/NyBestallning.jpg)

## Passmodal

![Passmodal](screenshots/PassModal.jpg)

## Konferensmodal

![Konferens](screenshots/KonferensModal.jpg)

## Redigera pass

![Redigera](screenshots/RedigeraPass.jpg)

## Information sida
![Information sida](screenshots/InformationRedigera.jpg)

## Resurs Träd
![Resurs träd](screenshots/ResursTrad.jpg)

# Vad jag lärde mig

Under projektet utvecklade jag främst kunskap inom:

- större React-strukturering
- komponentarkitektur
- TypeScript i större projekt
- UX/UI-design i Figma
- accessibility och tangentbordsnavigation
- enterprise-integration i hybridmiljö
- API-förberedelse och frontend/backend-kommunikation
- arbete med återanvändbara komponenter
- samarbete och kravdiskussioner i teammiljö
