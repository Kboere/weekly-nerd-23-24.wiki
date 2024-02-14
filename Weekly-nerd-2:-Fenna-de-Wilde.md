# Weekly nerd: Fenna de Wilde

creative developer, houd van designen, werkt bjii een noorse tech driven deisgn studio. Built in amsterdam is waar ze is afgestuurd
Werkt met veel animaties: Scroll, slides mouse input etc...

Thema: Toegankelijkheid

## Toegankelijkheid
Tijdens onze minor leren we er veel over maar vergeten wordt het vaak in het bedrijfsleven

probeer:
- focus state voor keyboard gebruiker
- aria attributes
- toegankelijk carousels
- 


###focus state
geven visuele feedvack op het geselecteerd element
focus state kunne varieren van globals tot customs, kunnen ook beid

:focus-visible vs :focus
focus-visible is specifiek voor de toetsenbord

### Aria attributes
om roles aan te geven met aanvullende info. Vooral voor screen reader is dit handig om te gaan gebruiken!
dit kun je ook doen voor button die muziek hebben, zo kun je aangeven of die op play of pause staat. (te zien in de developer tools)

```
<a href="" aria-label="to homepage"> </a>
```

aria-controls controleert of bedienings elementen zijn gekoppelt aan het hoofd element
aria-expanded geeft aan of de status van het element is uitgeklapt of niet door middel van een true of false
Aria-live vertelt de screenreader om dynamische veranderingen onmiddellijk aan te kondigen en kent 3 waardes: off, polite of assertive. Assertive is best. heel direct dus meestel polite gebruiken
Arie-atomic word dan gepaard met aria-live. deze kun je op true of false zetten. en met true kun je dus dan de hele zin opnieuw maken

### toegankelijke carousels
role="region" of section, staan gelijk aan elkaar en dan een roldescription="carousel" meegeven en ook een aria-labelledby of aria-label.
aria-labelledby geef je aan als er een titel (h2, h3 etc..) is anders kun je aria-label gebruiken
aria-hidden geef je mee als een sldie niet zichtbaar is op het scherm en moet met JS geupdate worden als hij wel weer in scherm komt

vermijd het gebruik van li items in een carousel

carousel controls moet een role="group" krijgen met een aria-label="slide-controls"

### focus guards en esc configuratie

dialog is de html element die hiervoor handig gebruikt kan worden o het focus punt automatisch te verplaatsen van de button knop naar een close knop

### Kleurcontrasten
WAI heeft een kleurencontast formule gemaakt voor diegen die heer niet goed tegen kunnen

figma-plugins kunnen je hierbij helpen om bijvoorbeeld tekst groottes goed te gebruiken of door een lighthous test te doen kun je zien waar er te weinig contrast is

### Lettergroottes
minimaal 16px om duidelijk iets te kunnen lezen, dit ook om de ogen minder te belasten. Ook voor mensen met beperkt zicht is dit dus belangrijk om een goed kleurcontrast en letterratio te hebben.

### lijnlengtes
voor optimala leebaarheid is een regellengte van 50 to 75 tekens de max (met spaties). met verschillende schermgroottes kun je door middel van CSS (max-width: 60ch;) voor op bijvoorbeeld grootte schermen te reduceren.

### ALT-texten voor afbeeldingen
Van essentieel belang voor afbeelding

### semantische code
Is voor screen-readers heel belangrijk om te begrijpen wat de opbouw is van je inhoud

### zelf testen
- zelf een screenreader gebruiken
- prefers reduced motion
- skip to content button
- autoplay carousels moeten gepauzeerd kunnen worden








