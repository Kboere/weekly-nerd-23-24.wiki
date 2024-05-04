# Weekly nerd 4: Nils Binder

nils werkt bij 9elements en is een webdesign en developer met veel CSS ervaring
plaats: bochum bij dortmund
Vind origami super leuk/addiction

CSS

Thema: optional column techniek

Quote: "We want to control everything on the web"

Weekly nerd samenvatting
Deze Weekly Nerd is iest wat bijzonder, Nils was namelijk niet alleen te gast als Weekly Nerd gast maar ook docent. In de afgelopen anderhalve week is Nils bij ons in de lessen geweest om ons meer te leren over CSS. Nils is (zoals hij zilzelf omschrijft) een Designer => Art Director => Lead-Designer/Frontend-Developer => Frontend Designer. Daarnaast is Nils ook een enorme enthousiasteling van Origami. Nils is van Origine Duits en werkt bij 9Elements in Bochum.

Nils gaf een kleine omschrijving van hoe 9Elements in elkaar steekt. Zo bestaat het bedrijf uit 3 platformen:
* communication design: zijn non-coding designers
 * 7 communication design medewerkers
* product development: datavisualisaties, mobiele apps etc.
 * 30 product development medewerkers
* web development: small to medium websites
 * 6 web development medewerkers

## Wrapper element (container)
Nadat we de intro hadden gehad ging Nils verder in op de Wrapper element. Dit is een algemeen bekende term in de code wereld, maar kan op verschillende manieren gebruikt worden om bijvoorbeeld content te centreren. Zie hieronder de verschillende voorbeelden:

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
Omdat wij als CMD'ers ook met design te maken hebben en daar ook aanspraak in kunnen hebben (misschien niet als junior), is het handig om designers er op aan te spreken in welke units ze kunnen werken zoals in px of in %. Een voordeel met figma is dus dat je ook met andere units kunt werken in de "dev mode". Zoals eerder al gezegd vanaf het begin af aan hoop je het communications team een hand te geven naar waar je naartoe wil gaan.

Verder vertelde Nils dat je binnen CSS ook veel verschillende Units hebt, hieronder een aantal die ik al gebruik of niet kende

Die ik al gebruik:
* px
* %
* rem/em
* vw/vh
* dvw/dvh
* ch

Die ik nog niet kende:
* vi/vb = viewport inline direction/viewport-percentage gebaseerd op de browser's standaard viewport size
* lvh/lvb/lvw/lvi = largest possible dimension in block direction
* svh/svb/svw/svi = smallest possible dimension in block direction
* dvb/dvi = depends on device viewport 
* lvmin/svmin/dvmin = viewport minimum
* lvmax/svmax/dvmax = viewport maximum
* cqw/cqi/cqh/cqb = query container
* cqmin/cqmax = dynamic sizing of containing element

### optional column techniek
Na de uitleg over de verschillende units ging Nils verder met de de (zoals hij het noemt) optional column techniek. Het is een grid based layout waarbij er kolommen gebruikt worden met de "fr" unit

```CSS
.fancy-text{
display: grid;
grid-template-columns: 2fr 3fr auto 1fr;
}
h1{grid-column: 2/4;}
p{grid-column: 3/4;}
```

Het mooie hiervan is dat wanneer er geen ruimte meer is het onder elkaar schaalt. maar ook als het groter moet worden bijvoorbeeld. Door te bespreken met de non-coders over hoe dit grid systeem werkt kun je duidelijk maken hoe dingen op het web wel of niet gebruikt kunnen worden. Met grid kun je dus ook bepalen welke column belangrijker zijn dan andere.

Hieronder zie je een voorbeeld van hoe de grid methode werkt op responsiveness: (hier gaat het vooral om hou de linker sidebar makkelijk te verschuiven is. du in plaats van links aan de zijknat naar boven aan.

dasruhrgebiet.de 

1200px en erboven:
![vbc-1](https://github.com/Kboere/weekly-nerd-23-24/assets/112857604/648283f7-d187-4687-acf4-a18a6a2fcbb9)

alles onder 1200px:
![vbc-2](https://github.com/Kboere/weekly-nerd-23-24/assets/112857604/b2871a43-82b0-4d94-91c0-122b1bd7e6de)



