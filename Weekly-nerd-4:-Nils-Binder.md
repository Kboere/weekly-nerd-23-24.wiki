# Weekly nerd 4: Nils Binder

nils werkt bij 9elements en is een webdesign en developer met veel CSS ervaring
plaats: bochum bij dortmund
Vind origami super leuk/addiction

CSS

Thema: optional column techniek

Quote: "We want to control everything on the web"

### 3 platform bij 9elements:
- communication design: zijn non-coding designers
- product development: datavisualisaties, mobiele apps etc.
- web development: small to medium websites

6 web development medewerkers
7 communication design medewerkers
30 product development medewerkers

## Wrapper element (container)
meestal een max-width, padding centreert content

old skool
```CSS
.wrapper{
max-width: 75rem;
margin: 0 auto;
padding: 2rem;
}
```

new way
```CSS
.wrapper{
width: min(100% - rem, 75rem);
margin-inline: auto;
}

/*dit kan maar is niet echt leesbaar*/
.wrapper{
margin-inline: max(1.5rem, ((100% - 75rem) /2));
}
```
## figma
Is een hele handige tool om te designen. vanaf het begin af hoop je het communications team een hand te geven naar waar je naartoe wil gaan.

units in figma zijn meestal "PX" maar in dev mode kun je naar rem of %
daar tegen over heb je in CSS:
- zie foto van 6 maart 16:21


### optional column techniek
het is een gris based layout waarbij er kolommen gebruikt worden met de "fr"

```CSS
.fancy-text{
display: grid;
grid-template-columns: 2fr 3fr auto 1fr;
}
h1{grid-column: 2/4;}
p{grid-column: 3/4;}
```
het mooie hiervan is dat wanneer er geen ruimte meer is het onder elkaar schaalt. maar ook als het groter moet worden bijvoorbeeld

Door te bespreken met de non-coders over hoe dit grid systeem werkt kun je duidelijk maken hoe dingen op het web wel of niet gebruikt kunnen worden.

met grid kun je dus ook bepalen welke column belangrijker zijn dan andere.

dasruhrgebiet.de voor hoe deze techniek gebruikt wordt op verschillende breedtes bekijken
https://bryck.com/ is nog een goed voorbeeld van hoe je met columns kunt werken.

