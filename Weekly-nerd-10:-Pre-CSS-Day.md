* Weekly Nerd: Pre CSS Day
* Qoute: "pfuee it's a lot of code"
* Datum: 5 juni 2024
* Skills: CSS
* Gasten: Sanne 't Hooft & Bramus van Damme, Miriam Suzanne
mail: bramus@front-end.social
* Jobs: Bramsu werkt bij Chrom
* Onderwerp: CSS DAY

In het begin kregen we een kort intro van onze minor in elkaar steekt. korte info over welke vakken we hebben en wat we tijden elke vak deden.
leg uit wat hij liet zien aan hand van programma van het vak (de tabel)

Hierna liet Sanne meer zien over voorbeelden die hij had gemaakt en waar studenten van konden leren en voorbeelden van studenten tijden het vak CSS to the rescue ik zat daar ook bij!!

daarna liet hij voorbeelden zien van de hackathon

## Bramus
was ook een leraar voor een aantal jaren, wat ie wel leuk vond maar nu niet meer doet. Chrome developer @ Chrome

##SPA view transitions foor single page
Hij heeft dit gebruikt met SPA view transitions voor single pages en maakt gebruik van een nieuwe view transition api die ze hebben gemaakt bij chrome Laat een voorbeeld zuen van maxi ferreira(live-transitions.pages.dev)

wat is het? 
het geeft je de kracht om seamless visual transitions between 2 different views

hoe begin je een viewtransition?
document.startViewTransition(() => {
nextSentence();
});

StartViewTransition neemt een soort schermopnames en kan daarna de animatie soepel laten verlopen zonder dat de user er ook maar iets van merkt

:root{
view-transition-name: root;
}
Zorgt er dus voor dat die schermopnames gemaakt worden

Foto van 5june. legt uit hoe view-transition achter de schermen werkt

Kan je deze animaties ook bewerken?
ja dat kan, je kan bijvoorbeeld een duration op de view transition zetten maar ook normale Keyframes zoals op de afbeelding van 5 juni (laat deze zien) 

ook bepaalde dingen werken niet zoals het veranderen van de color in het oude eerst opgename screenopname.

## What about multiple elemenets?
dit kan ook, je kunt zoals bij het eerdere voorbeeld met de :root, waarbij we die een vie-transition-name gaven van root, ook een name van box gebruiken. zie afbeelding va. 5jun, waarbij er 2 lagen ontstaan en je hierdoor meerdere view-transitions kunt hebben.

Er zitten nog wel wat bugs in, wanneer je bijvoorbeeld een functie hebt met een click en te snel klikt dan flikkert die er teveel tussen.

Hierna legt bramus uit hoe het dus instappen gedaan kan worden. (bekijk de presentatie https://slidr.io/bramus/mpa-view-transitions-are-here#58 vanaf slide 58)

Dankzij feedback hebben ze ervoor gezorgd dat het tegenewoordig makkelijker is om voor verschillende elementen dezelfde view-transition-name te egbruike door middel van een view-transition-class die je nog wel op iedere box moet zetten bijvoorbeeld

box{
view-transition-class: scroll;
}

box{
view-transition-name: scroll;
}
box1{
view-transition-name: scroll;
}
box2{
view-transition-name: scroll;
}
box3{
view-transition-name: scroll;
}

## Cross-document view transitions only for chrome right now
er zijn 2 conditions om dit te laten werken
- de origin moet op het zelfde url zijn, dus niet van (https://example.com naar https://tes.example.com)
- must have a opt-in door gebruik te maken van @view-transitrion{navigation: auto;}

kijk naar het voorbeeld van: https://view-transitions.netlify.app/stack-navigator/mpa-prerender/ in de slides

hier nog meer voorbeelden van de presentatie: https://view-transitions.netlify.app/

vanaf hier ging het een beetje tever voor mij en snapte ik het even niet meer

ik kan ff kijken op de developer page van chrome over mpa


## CSS Containers by Miriam Suzanne slides t vinden op: https://slides.oddbird.net/cq/pre-cssday/#slide-0

Using multiple container queries causes loops which isn't ideal and causes problems















