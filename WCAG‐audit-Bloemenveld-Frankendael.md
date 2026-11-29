Ik heb een WCAG-audit uitgevoerd op mijn eigen [webapp voor Bloemenveld Frankendael](https://rabiaarkan.github.io/look-and-feel-corporate-identity/), die ik tijdens sprint 4 verder heb ontwikkeld. Het is een mobiele webapp voor bezoekers van het bloemenveld in Park Frankendael.

## Lighthouse Accessibility Test

De homepagina heeft bij de Lighthouse test een score van 100/100 behaald.

<img width="1384" height="804" alt="Scherm­afbeelding 2026-11-29 om 18 16 52" src="https://github.com/user-attachments/assets/38604a5d-b855-42c5-b253-14d61e4576e6" />

### Passed audits

- Alle afbeeldingen beschikken over een alt-attribuut.
- Het geteste kleurcontrast tussen tekst en achtergrond is voldoende.
- Gebruikers kunnen inzoomen op de pagina.
- De pagina heeft een title-element.
- Het lang-attribuut is aanwezig en heeft een geldige waarde.
- Links hebben een toegankelijke naam.
- Klikbare elementen hebben voldoende grootte en tussenruimte.
- De headingniveaus worden niet overgeslagen.
- De pagina beschikt over een main landmark.

De collectiepagina heeft ook een score van 100/100 behaald.

<img width="1384" height="803" alt="Scherm­afbeelding 2026-11-29 om 18 28 50" src="https://github.com/user-attachments/assets/50a7529e-1b94-4557-9861-543be6b83a16" />

Hoewel beide pagina's een score van 100/100 hebben behaald, betekent dit niet dat de website volledig toegankelijk is. Daarom moeten de overige tien controlepunten nog handmatig worden getest.

## Handmatige tests

* ### Interactive controls are keyboard focusable

De interactieve elementen op de homepage zijn bereikbaar met de Tab-toets. Het geselecteerde element krijgt een duidelijk blauw focuskader. Ook de bloemanimatie in de navigatiebalk werkt tijdens toetsenbordnavigatie. Het nieuwsonderdeel wordt overgeslagen, omdat ik de nieuwspagina nog niet heb gemaakt.

<img width="431" height="800" alt="Scherm­afbeelding 2026-11-29 om 18 37 53" src="https://github.com/user-attachments/assets/9cfe390f-ec30-43be-88c4-f85a848aa682" />
<img width="431" height="800" alt="Scherm­afbeelding 2026-11-29 om 18 38 05" src="https://github.com/user-attachments/assets/1f2b67f7-ae66-4eff-b4b3-f0a476f9f36d" />

* ### Interactive elements indicate their purpose and state

Wanneer je over de navigatie-iconen hovert, klappen de bloemen open. Hierdoor is er een duidelijke visuele reactie. De functie van de navigatie-elementen wordt alleen aangegeven door de iconen zelf. Ik heb overwogen om tekstlabels toe te voegen, maar heb dit niet gedaan omdat het ontwerp hierdoor te druk zou worden.

De navigatiebalk geeft momenteel niet aan op welke pagina de gebruiker zich bevindt. Dit is alleen zichtbaar aan de titel bovenaan de pagina. Ook is het niet direct duidelijk dat de frames op de homepage klikbaar zijn.

* ### The page has a logical tab order

Op de homepage wordt eerst het frame van de Veldverkenner geselecteerd. Het nieuwsframe wordt overgeslagen, omdat de nieuwspagina nog niet is gemaakt. Vervolgens worden de navigatie-iconen netjes van links naar rechts geselecteerd. Ook met Shift + Tab klopt de omgekeerde volgorde.

Op de collectiepagina worden de plantenkaartjes overgeslagen, omdat deze nog niet klikbaar zijn. Het is de bedoeling dat deze later een pop-over krijgen.

* ### Visual order on the page follows DOM order

Via het Elements-tabblad in DevTools heb ik de HTML-structuur van beide pagina's bekeken. De volgorde van de elementen in de HTML komt overeen met de visuele volgorde op de website. Zowel op de homepage als op de collectiepagina is de opbouw logisch.

* ### User focus is not accidentally trapped in a region

Op zowel de homepage als de collectiepagina kan ik zonder problemen vooruit en achteruit navigeren met Tab en Shift + Tab. De focus blijft nergens vastzitten en ik kan alle interactieve elementen weer verlaten.

The user's focus is directed to new content added to the page

Deze test kan ik niet van uitvoeren, omdat er op beide pagina's geen nieuwe content wordt geopend binnen dezelfde pagina. Zodra ik de pop-overs op de collectiepagina heb toegevoegd, moet deze test opnieuw worden uitgevoerd.

* ### HTML5 landmark elements are used to improve navigation

Zowel de homepagina als de collectiepagina maken gebruik van semantische HTML-elementen, zoals <header>, <main> en <nav>. Deze worden door VoiceOver herkend als oriëntatiepunten. Op de collectiepagina worden ook alle plantenkaartjes afzonderlijk als artikel herkend, doordat ik gebruik heb gemaakt van het <article>-element. Hierdoor kunnen gebruikers met een screenreader gemakkelijker door de pagina navigeren.

<img width="548" height="458" alt="Scherm­afbeelding 2026-11-29 om 19 29 32" src="https://github.com/user-attachments/assets/971bc69a-f8c2-4098-b8d4-9b6517424c14" />
<img width="554" height="504" alt="Scherm­afbeelding 2026-11-29 om 19 30 03" src="https://github.com/user-attachments/assets/9a57a23d-309b-405e-bce6-8f9ad92e2c1b" />

* ### Offscreen content is hidden from assistive technology

Tijdens het testen met VoiceOver worden alleen de namen van de navigatie-iconen voorgelezen. De afzonderlijke bloemafbeeldingen die ik gebruik voor de animatie worden niet voorgelezen. Hierdoor krijgt de gebruiker geen onnodige informatie te horen tijdens het navigeren.

* ### Custom controls have associated labels

De navigatie-iconen hebben geen zichtbare tekstlabels, maar beschikken wel over alt-teksten. Met VoiceOver en de Accessibility-tab in DevTools heb ik gecontroleerd of de links een duidelijke naam hebben. De namen van de navigatie-iconen worden correct herkend, waardoor ook gebruikers van een screenreader weten waar de links naartoe leiden.

## Keyboard navigatie test

Ik heb de homepage en de collectiepagina getest met de Tab-toets en Shift + Tab. Op beide pagina's kan ik zonder problemen vooruit en achteruit navigeren. De focus is duidelijk zichtbaar door een blauwe omlijning rondom het geselecteerde element. Bij de navigatie-iconen klappen de bloemen ook open wanneer ze focus krijgen.

Op de homepage gaat de focus eerst naar het frame van de Veldverkenner en vervolgens naar de navigatiebalk, van links naar rechts. Het nieuwsframe wordt overgeslagen, omdat deze nog geen link bevat. Met de Enter-toets kan ik de werkende links openen.

Op de collectiepagina worden de plantenkaartjes overgeslagen, omdat deze nog niet interactief zijn. Het is de bedoeling dat deze later een popover openen.

## Headings en landmarks

### Headings

Beide pagina's hebben een logische headingstructuur. Op de homepage is Bloemenveld Frankendael een H1 en zijn Veldverkenner en Nieuws H2's. Op de collectiepagina is Collectie een H1 en hebben alle plantenkaartjes een H2. Er worden geen headingniveaus overgeslagen.

### Landmarks

Op beide pagina's worden de header, main en nav correct herkend door VoiceOver. Op de collectiepagina worden ook de plantenkaartjes afzonderlijk herkend als artikelen, doordat ik gebruik heb gemaakt van het article-element. Hierdoor kunnen screenreadergebruikers makkelijker door de verschillende onderdelen navigeren.