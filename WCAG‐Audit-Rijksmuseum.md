Ik heb de website van het [Rijksmuseum](https://www.rijksmuseum.nl/nl/collectie/node/Huisdieren--088dfe59c384475cabac1dbf033d8112) gekozen en de pagina ‘Huisdieren’ getest. Op deze pagina kunnen bezoekers verschillende kunstwerken ontdekken waarop huisdieren zijn afgebeeld.

Omdat de website veel gebruikmaakt van afbeeldingen en visuele elementen, vond ik het interessant om te onderzoeken hoe toegankelijk deze pagina is voor mensen met een visuele beperking.

## Lighthouse Accessibility Test

De pagina heeft bij de Lighthouse test een score van 90/100 behaald.

<img width="1470" height="800" alt="Scherm­afbeelding 2026-11-29 om 01 11 55" src="https://github.com/user-attachments/assets/c9e20d0b-c9ed-4f18-bcf2-e43a2042a691" />

### Ontbrekende alt-attributen

<img width="764" height="174" alt="Scherm­afbeelding 2026-11-29 om 02 04 48" src="https://github.com/user-attachments/assets/6def5d5f-0f44-4578-865c-66e3a5d84b1c" />

Bij sommige afbeeldingen ontbreekt een alt-attribuut. Hierdoor kunnen gebruikers die gebruikmaken van een screenreader mogelijk niet achterhalen wat er op de afbeeldingen te zien is.

### Onvoldoende kleurcontrast

Uit de Lighthouse test blijkt dat sommige tekstelementen op de pagina onvoldoende contrast hebben met hun achtergrond. Hierdoor kan de tekst moeilijk leesbaar zijn voor mensen die slechtziend zijn.

<img width="400" height="232" alt="Scherm­afbeelding 2026-11-29 om 02 12 09" src="https://github.com/user-attachments/assets/7a8e1cde-8504-4826-880a-566145a24c37" />
<img width="553" height="144" alt="Scherm­afbeelding 2026-11-29 om 02 12 19" src="https://github.com/user-attachments/assets/46d6a81c-5978-4c1a-b988-35512f7ffe60" />
<img width="419" height="159" alt="Scherm­afbeelding 2026-11-29 om 02 12 28" src="https://github.com/user-attachments/assets/55638de6-9f3b-4a45-b1cc-6cccff15fd09" />
<img width="293" height="173" alt="Scherm­afbeelding 2026-11-29 om 02 13 14" src="https://github.com/user-attachments/assets/7f20ee60-13e8-4a98-a357-d4d1dafdae76" />

### Best Practices

### Onjuist gebruik van ARIA-rollen

Bij verschillende carrousels met kunstwerken wordt de ARIA-rol `role="group"` toegepast op lijstelementen (`<li>`). Volgens Lighthouse is deze rol niet toegestaan op deze elementen. Hierdoor kunnen screenreaders moeite hebben met het correct interpreteren van de structuur van de carrousels.

### Manual Checks

* ✅ Interactive controls are keyboard focusable
* ✅ Interactive elements indicate their purpose and state
* ✅ Visual order on the page follows DOM order
* ✅ User focus is not accidentally trapped in a region
* ✅ The user's focus is directed to new content added to the page
* ✅ HTML5 landmark elements are used to improve navigation
* ✅ Offscreen content is hidden from assistive technology
* ✅ Custom controls have associated labels
* ✅ Custom controls have ARIA roles

## Keyboard navigatie test

Ik heb met Tab en Shift + Tab door de website genavigeerd. De focusvolgorde is logisch en het is duidelijk welk element geselecteerd is. Bij de kunstwerken verschijnt er een witte focusrand, wordt de afbeelding lichter en verschijnt er een plusicoontje. Ook kon ik het hamburgermenu openen en sluiten met het toetsenbord zonder ergens vast te komen zitten.

A11Y Checklist resultaten

* ✅ Zichtbare focusstijl bij interactieve elementen
* ✅ De focusvolgorde komt overeen met de visuele volgorde
* ✅ Vooruit en achteruit navigeren met het toetsenbord werkt
* ✅ Geen onbedoelde keyboard traps bij de geteste onderdelen
* X  Geen zichtbare skip-link gevonden

<img width="592" height="192" alt="Scherm­afbeelding 2026-11-29 om 16 07 23" src="https://github.com/user-attachments/assets/1ec5c75c-8a0b-43bb-9ada-44668b72be0f" />
<img width="783" height="332" alt="Scherm­afbeelding 2026-11-29 om 16 16 37" src="https://github.com/user-attachments/assets/32903c86-a25b-4212-871b-b913620c39e7" />
<img width="782" height="331" alt="Scherm­afbeelding 2026-11-29 om 16 16 48" src="https://github.com/user-attachments/assets/7ed5e481-e49f-4cef-9eb7-b53e3d105d86" />

## Screenreader test

Voor deze test heb ik gebruikgemaakt van VoiceOver, de ingebouwde screenreader van mijn MacBook.

### Afbeeldingen

Met Control + Option + U kon ik de VoiceOver Rotor openen en een overzicht krijgen van de links, koppen, formulierregelaars en oriëntatiepunten op de pagina.

De interactieve elementen worden over het algemeen goed voorgelezen. VoiceOver geeft aan of ik mij op een link of knop bevind en bij verschillende uitklapbare knoppen wordt ook de status voorgelezen.

De koppen hebben verschillende kopniveaus en de belangrijkste onderdelen van de pagina, zoals de navigatie, hoofdinhoud, zoekfunctie en footer, worden herkend.

Bij de kunstwerken worden de titel, kunstenaar en het jaartal voorgelezen. Sommige titels beschrijven al wat er op het kunstwerk te zien is, zoals 'Twee kinderen met een kat'. Bij andere kunstwerken, zoals 'De toonkunstenaars', is dit minder duidelijk. Tijdens mijn test werd er niet verder ingegaan op de visuele details van de kunstwerken. Ik denk dat uitgebreidere beschrijvingen een toevoeging zouden zijn, vooral omdat het om een museumwebsite gaat.

Wat mij ook opviel, is dat sommige labels engelstalig zijn, terwijl de pagina nederlandstalig is.

<img width="561" height="431" alt="Scherm­afbeelding 2026-11-29 om 16 34 03" src="https://github.com/user-attachments/assets/3cc88b68-eba0-4ea9-8911-1eb1cf379620" />

<img width="348" height="167" alt="Scherm­afbeelding 2026-11-29 om 16 35 27" src="https://github.com/user-attachments/assets/b6deb4bb-2bd3-4705-a5c6-a630ed6ddfac" />
<img width="334" height="215" alt="Scherm­afbeelding 2026-11-29 om 16 35 34" src="https://github.com/user-attachments/assets/a98bf319-cbc4-462c-9e27-42e34d2664da" />

## Headings en landmarks

### Headings

De pagina heeft een H1 (Huisdieren) en maakt verder gebruik van H2, H3 en H4. De headingniveaus worden netjes opgebouwd en er worden geen niveaus overgeslagen.

Wat mij wel opvalt, is dat 'Stories over huisdieren' een H3 is, waardoor het onder 'Meest bekeken' valt. Op de website lijkt dit juist een apart onderdeel te zijn. Een H2 zou hier denk ik logischer zijn en de titels van de verhalen daaronder zouden dan een H3 zijn. Voor de rest hebben de headings een logische opbouw.

### Landmarks

Met VoiceOver heb ik ook de landmarks van de pagina bekeken. De belangrijkste onderdelen, zoals de navigatie, hoofdinhoud, zoekfunctie en footer, worden goed herkend door de screenreader.

Als ik de hoofdnavigatie selecteer, gaat de screenreader naar de navigatiebalk bovenaan de pagina. Als ik 'hoofd' selecteer, gaat hij naar het begin van de pagina waar de titel 'Huisdieren' staat.

Wat mij wel opvalt, is dat een van de navigatieonderdelen alleen 'navigatie' heet, terwijl de andere een duidelijkere naam hebben. Hierdoor weet je niet meteen om welke navigatie het gaat.

Over het algemeen worden de headings en landmarks goed herkend door de screenreader.







