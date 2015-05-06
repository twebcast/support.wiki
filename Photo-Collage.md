# Info about how to change the result view of Photo collage

imagesBeforeShuffle
timeToHighlight
timeToWaitUntilNextHighligt
transition
rotation
margin

dessa har värdena 3, 5, 10, 2, 0, 20 som standard (i slider settings)

för att ändra något av värdena krävs en sträng på minst 4 av de första värdena i slider settings. Detta eftersom det ju står 3 värden där som standard. Så det måste vara minst 1 till. Och dom måste komma i rätt ordning. Så vill man bra ändra marginal men i övrigt ha kvar standardinställningar måste man skriva 
3, 5, 10, 2, 0, 0 
för att få 0 i marginal men övriga värden standard.

Standard är alltså 3 bilder innan nästa kollage, visa varje bild i 5 sekunder, mellan bildvisning och kollagebyte, vänta 10 sekunder. 2 sekunder för animering mellan 2 kollage. 0 graders roation på bild-highlight-animation och 20% marginal.


pil upp, pausar och laddar om nytt kollage. 
Pil ned highlightar en ny bild och ligger kvar i highlight tills du tar pil ned igen. Full kontroll således.

Via admin kan man view result på en bild och den hamnar i kollaget, om den inte redan finns där, samt visas highlightad. 
Tills man laddar om kollaget (pil upp), visar en annan bild som då highlightas eller visar samma bild igen, vilket gör att man släcker bilden.

Så vill man via kontrollpanlen highlighta en bild och efter typ 10 sekunder släcka den så tar man navigate, goto, .....väntar,.. sedan navigate goto igen på samma bild. så kommer man tillbaks till kollaget.

All manuell kontroll (via kontrollpanelen eller via piltangenter, kommer automatiskt att pausa flödet)


