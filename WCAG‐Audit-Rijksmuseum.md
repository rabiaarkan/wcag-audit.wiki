# WCAG‐Audit Rijksmuseum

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







