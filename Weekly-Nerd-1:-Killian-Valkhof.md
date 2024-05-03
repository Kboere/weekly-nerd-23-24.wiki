# Weekly nerd 1: Kilian Valkhof

- 20 jaar websites aan het maken
- part of electron govermace team
- maker of polypane (for developers)

##thema: probeer zo min mogelijk JS te gebruiken.

Weekly nerd samenvatting
In het allereerste college van de Weekly Nerd staat Killian Valkhof centraal. Met zijn veelzijdige expertise in codering en browsers heeft hij een opmerkelijke bijdrage geleverd aan de ontwikkeling van de online wereld. Zijn creatie, Polypane, biedt ontwikkelaars een handige tool voor testdoeleinden. Hier volgt een overzicht van enkele functies van Polypane:
1. Multifunctionele Browser: Polypane dient als een veelzijdige browser speciaal ontworpen voor ontwikkelaars.
2. Testomgeving: Ontwikkelaars kunnen verschillende aspecten van hun websites en applicaties testen in Polypane, waardoor het ontwikkelingsproces wordt gestroomlijnd.
3. Responsiviteit: Polypane maakt het mogelijk om responsieve ontwerpen te optimaliseren en te testen op verschillende schermformaten en apparaten.
4. Efficiëntie: Met Polypane kunnen ontwikkelaars efficiënter werken door een geïntegreerde set van tools en functies.

In de digitale wereld draait het eigenlijk om slimme keuzes maken. Zoals Killian zegt: de "rule of least power" is om de minst complexe programmeertaal te gebruiken die nog steeds voldoet aan je behoeften voor wat je wil gaan bouwen. JavaScript biedt bijvoorbeeld handige functionaliteit, maar het wachten op downloads van grootte JS-bestanden kan traag zijn en zelfs mislukken onder bepaalde omstandigheden, denk bijvoorbeeld aan het rijden onder een tunnel, terwijl CSS en HTML vaak snellere alternatieven zijn. Ontwikkelaars zijn gelukkig steeds meer gericht op de behoeften van gebruikers, wat resulteert in betere digitale ervaringen. Het goede nieuws is ook dat wat je eenmaal hebt geleerd hebt om te bouwen niet verloren gaat, maar bedenk wel dat er altijd mogelijke snellere methoden beschikbaar zijn voor het bouwen van nieuwe sites/apps.


Input Types
Vervolgens sprak Killian over een aantal input types waarmee je kunt werken en er zaten er 2 tussen waarvan ik het bestaan niet wist. Hieronder dus wat voorbeelden van hoe input types kunt gebruiken:

custom toggles/switches
checkbox vervangen met een switch: kan gebouwd wordenmet een NPM package of react, want dat is makkelijk. Maar niet altijd de beste manier. Andere manier is HTML & CSS: belangrijk!: appearance: none, zorgt ervoor dat er de "standard" checkbox te custom mizen valt. met een pseudo-element kun je dan een switch maken zoals een ::before

input{
appearance: none;
position: relative;
etc..
}

input:before{
content: "";
position: absolute;
etc..;
}

veel gebruikte css voor input is
* :checked
* :focus
Een nieuwe methode is “input:focus-visible”. Dit geldt als je geen interactie hebt met je muis maar met je keyboard bijvoorbeeld. Met een “outline” kun je aangeven waar je bent bijvoorbeeld.

Met safari kun je nu ook dit doen. Deze nieuw methode om ipv een checkbox een switch te krijgen, zal dus niet voor chrome werken. Hierbij Gata het om de “switch” parameter.

<input type="checkbox" switch />

datalist element

een soort zoekveld en optie lijst in 1 voor een input veld.
<input list="id-hier"/>
<datalist id="id-hier">
<option></option
<option></option
<option></option
</datalist

Colorpickers

<input type="color"/>

fun-fact Alle browser kiezen een aantal actiegebieden dat ze met bepaalde punten bezig gaan, meestal om de 3 jaar.


in-page transitions

JQuery is een framework waarmee je gemakkelijk elementen kon vinden en er dan wat mee doen een groot nadeel is dat het vele JS regels nodig heeft. Daarom kun je met CSS in 1 regel hetzelfde doen door: scroll-behaviour: smooth; te gebruiken. 1 regel en de browser kan dit dus ook veel sneller.

In JS kan dit ook:
window.scrollTo({
top: 1000;
behaviuor: smooth;})

Maar wat als mensen niet tegen dit scrollen kunnen? hiervoor bestaat in CSS een @media en prefers-reduces-motion: no-preference. Hierbij kun je dus bepaalde elementen aanroepen en eggen dat ze geen animatie of transition mogen hebben.

Om ervoor te zorgen dat je met CSS “100px” boven het geschoolde element wilt uitkomen gebruik je:scroll-margin-top: 100px; Het stopt dus 100px voordat de bovenkant is bereikt, handig als je daar een header bijvoorbeeld hebt.


carousels/sliders


In plaats van JavaScript te gebruiken kun je met CSS, een overflow en scroll-snap gebruiken om een slider te maken. scroll-snap-type: x mandatory op het parent element & op child-element scroll-snap-align: start. Of een ander voorbeeld:  .slider {
  width: 300px;
  text-align: center;
  overflow: hidden;
}

.slides {
  display: flex;
  
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
}

.slides > div {
  scroll-snap-align: start;
  flex-shrink: 0;
  width: 300px;
  height: 300px;
  margin-right: 50px;
  border-radius: 10px;
  background: #eee;
  transform-origin: center center;
  transform: scale(1);
  transition: transform 0.5s;
  position: relative;
  
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 100px;
}

accordions

accordions laten niet in 1 keer allemaal tekst zien. Met Details en summary kun je dit bijvoorbeeld mooier oplossen. 

▼ Dit is dan in eerste instantie zichtbaar en als je klikt op deze tekst:
Dan wordt deze regel ook zichtbaar


summary::marker kun je ook gebruiken met icons voor als de accordion open gaat kun je de icon veranderen:

content: 'icon hier'; 
[open]summary::marker{ content: 'icon hier'} 

Container Queries

zijn soort van media-queries maar dan niet op hoe breed of hoog je window is maar op element niveau.



