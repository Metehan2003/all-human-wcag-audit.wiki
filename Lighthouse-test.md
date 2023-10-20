Lighthouse test van de site van nissan.nl: 

![Schermafbeelding 2023-10-16 195412](https://github.com/Metehan2003/all-human-wcag-audit/assets/144008559/5bcc41ad-fa77-4352-a25d-a11ed3f1e8d9)


Goede uitomsten: 

- Een hoge toegankelijkheids score van 91. De site is dus grotendeels toegankelijk voor de meeste gebruikers.
- De ARIA attributen zijn gebruikt in rollen die zijn toegestaan. Als de ARIA Attributen in rollen gebruikt worden waar die niet zijn toegestaan dan kan dat effect hebben op de toegankelijkheid van de site.
- [aria-hidden="true"] is niet in de body gezet. Als dat wel gedaan zou zijn dan werken screenreaders niet meer goed met de site.
- Sommige ARIA rollen hebben attributen die vereist zijn om elementen te beschrijven voor screenreaders. De site werkt dus goed met screenreaders.
- Aria attributen hebben geldige waarde. Zonder geldige waarde van deze attributen werkt de screenreader niet goed.
- Aria attributen zijn goed gespeld. De attributen zijn dus niet verkeerd gespeld waardoor er problemen kunnen ontstaan met de toegankelijkheid met de site.
- Buttons hebben een toegankelijke naam. Als de buttons geen toegankelijke naam zouden hebben dan lezen de screenreaders de buttons als "button" en dat betekent dat de screen reader niet zou werken.
- De waarde van de Aria ID's zijn uniek. Dus de ID's van de aria's  hebben allemaal verschillende namen en dat moet ook als er tools worden gebruikt voor toegankelijkheid.
- Alle img elementen hebben een alt. Alle plaatjes met informatie moeten een alt naam hebben. Dan is het leesbaar voor screenreaders.
- De achtergrond en voor grond hebben een goede contrast ratio. De site is goed leesbaar voor de meeste gebruikers.
- HTML document heeft een lang attribut. Dan weet de screen reader in welke taal de site is ingesteld.
- De zichtbare tekstlabels komen overeen met de toegankelijke naam. Dat zorgt ervoor dat de screenreader niet verkeerd lezen.

Problemen: 
- Links hebben geen herkenbare naam voor screenreaders. Door display none of area-hidden=true te gebruiken kan je ervoor zorger dat de links zichtbaar is voor screenreaders. 
- List item hebben geen parent elementen zoals ol,ul, en menu. Voor het gebruik van screen readers is dit wel nodig. Ik zou deze parent elementen toevoegen.
- De heading elementen staan niet in goede volgorde. Ik zou ze op juiste volgorde zetten voor betere semantiek. Dat zorgt weer voor meer toegankelijkheid omdat de site er dan meer overzichtelijk uitziet.





