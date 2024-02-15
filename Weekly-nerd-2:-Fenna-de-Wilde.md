# Weekly nerd: Fenna de Wilde
- Baan: creative front-end developer
- werk: https://bakkenbaeck.com/
- Expertise: Scroll animaties, mouse inputs & toegankelijkheid
- Thema: Toegankelijkheid
- Kleur: HTML

### Besproken thema's:
- Focus state
- Aria attributes
- Toegankelijk carousels
- Focus guards
- Kleurencontrasten
- Lettergroottes
- Lijnlengtes
- ALT-texten


In de tweede "Weekly Nerd" sessie hadden we Fenna de Wilde te gast, een super talent volle en jonge "creative front-end developer" zoals ze zich zelf noemt. het "creative" komt vooral omdat ze volgens haar: "vaak bij het design proces, mijn kennis kan delen over hoe een uiteindelijk design zou kunnen worden". Ze is afgestudeerd aan Hogeschool van Amsterdam en heeft daar haar stage kunnen afronden bij ["Build in Amsterdam"](https://www.buildinamsterdam.com/) en deelde met ons een aantal vergeten inzichten,  die we veel in onze minor vaak horen maar in het echte werk nog wel eens wordt vergeten: toegankelijkheid binnen een website.

Tijdens de gastles van Fenna benadrukte hoe belangrijk het is om websites en apps toegankelijk te maken voor iedereen, dus niet alleen voor mensen zonder beperkingen. Ze gaf ons handige tips, zoals het gebruiken van focus states. Hierbij zijn er 2 verschillen om de focus-state te gebruiken. Zo heb je `:focus & :focus-visible` hierin is het grootste verschil dat ":focus-visible" specific elementen target die met het toetsenbord worden aangeklikt in plaats van met de "muis" of "touch.

Een groot onderdeel waar Fenna op in ging, zijn het gebruiken en het toevoegen van Aria-attributen om de boel toegankelijker te maken voor mensen die een screenreader gebruiken. Er zijn onwijs veel mogelijkheden om voor een screen-reader duidelijk te maken wat er met bepaalde elementen gebeurd als een screenreader dit oplost.

Hier een kort samenvatting van het aria-attributten die werden behandeld:

| Aria-attribuut | Hoe werkt het? |
|-----------------|----------------|
| Aria-label | Dit attribuut wordt vooral gebruikt op elementen die niet gelijk duidleijk zijn wat ze doen, denk bijvoorbeeld aan button's of linkjes. `<a href="" aria-label="to homepage"> </a>` |
| Aria-labelledby | Dit attribuut wordt gebruikt om elementen met elkaar te linken, wat er dan voor zorgt dat het ene elemenet als label fungeert voor de andere door middle van een ID. `<label id="label1">Enter your username:</label> <input type="text" aria-labelledby="label1">` |
| Aria-controls | Dit attribuut geeft aan dat een element de controle heeft over een ander element. ```<button id="toggleButton" aria-controls="content" onclick="toggleVisibility()">Toggle Content</button> <div id="content" class="hidden"> <p>This is the hidden content that can be toggled.</p> </div ``` Onclick heeft nu dus een JS functie om de <p> hidden te maken of niet door middel van de button. |
| Aria-live | Dit attribuut geeft aan dat een element dynamisch wordt geüpdatet en geeft dit dan ook door aan de screenreader. dat kan op 3 manieren "off", "polite" en "assertive" deze hebben de controle over hoe hard de onderbrekingen worden aangegeven. |
| Aria-atomic | Dit attribuut gaat gepaard met de "-live" attribuut. "-atomic" kan aangeven of de gehelen region of section opnieuwe moet geüpdatet morden met true of false. |
| Aria-expanded | Dit attribuut wordt gebruikt om de huidige status van een uitklapbaar element aan te geven, zoals een uitvouwmenu of een accordeon. |


Met deze attributen hamerde ze op het toegankelijk maken van carrousels. Zo zei Fenna: "Het gebruiken van `<li>` elementen moet je dus zoveel mogelijk verwijderen" en dat je een "role" moet meegeven aan elementen zodat dat ook duidelijk is voor de screenreaders, zij zien namelijk geen plaatjes en hebben geen idee hoe jouw carrousel werkt. Verder legde ze uit waarom het belangrijk is om goede kleurcontrasten en lettergroottes te gebruiken, en hoe je dat allemaal kunt testen. Zo zijn er tools binnen figma die je kunnen helpen met het bepalen van de juiste lettergroottes en kun je een lighthouse-test doen om te kijken hoe toegankelijk je website is. Ook CSS code zoals (prefers-reduced-motion) of een skip-to-content button, hiermee kun je zelf dus ook testen wat werkt of wat niet werkt.

Het was super interessant om al deze kleine dingen te weten te komen, veel wist ik al wel, maar het gebruik ervan heb ik noot echt geëxploreerd. Hieronder lees je wat ik meeneem van deze gastles tijdens de minor "webdesign & development".

## Bevindingen/wat neem ik mee?

Het feit dat veel van dit soort attributen en functies eigenlijk worden vergeten vindt ik best bijzonder. Het is namelijk in deze tijd best normaal om heel inclusief te designen/coderen. Daarom vond ik de gastles van Fenna ook wel weer een hele verrijking omdat ik wel is van deze attributen heb gehoord maar nooit echt toegepast. Denk dan bijvoorbeeld aan een formulier waarbij ik wel eens zoiets heb toegepast.

Attributen waar ik meer mee wil gaan doen zijn voornamelijk gebaseerd om gebruikers met een screenreader, ik denk dat dit een hele interessant invalshoek kan zijn en waar je veel van kunt gaan leren en verder kunt gebruiken in het professionele leven! De Aria-attributen zijn dus zeker  elementen waarbij ik vanaf nu beter ga opletten om het voor de screenreader juist te kunnen maken!

### De volgende Aria-attributen en andere screenreader functies neem ik mee:
* Aria-label
* Aria-labelledby 
* Aria-controle
* Aria-live
* Aria-atomic
* Aria-expanded
* Role=""
* Roledescription=""






