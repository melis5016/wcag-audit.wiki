# wcag audit

Hier doe ik een WCAG audit op één van mijn favoriete sites: [spinning.fish](https://www.spinning.fish)

## lighthouse test

![een lighthouse test score van 85](https://github.com/melis5016/wcag-audit/blob/main/lighthouse.png)

### problemen:
* het <html> element heeft geen [lang] attribuut (het [lang] attribuut zegt in welke taal de pagina is. Zonder dit element is het onduidelijk voor de screenreader welke taal het is.)
* het document heeft geen <main> element (het <main> element is het belangrijkste deel van de website. toetsenbordgebruikers slaan herhaaldelijke stukken website vaak over om meteen naar de main te gaan, wat niet kan als er geen main is.)

### geslaagde tests:
* aria-hidden="true" zit niet op de body (ik snap niet waarom dit één van de tests is? het is onhandig om deze regel in te stellen, en het is ook niet de default om dit in te stellen op de body. Ik zzie niet waarom je dit op de body zou zetten... ik snap het niet)
* plaatjes hebben alt-teksten (een alt-tekst is een tekst die verschijnt in plaats van een plaatje als dat plaatje niet laadt of als er een screenreader gebruikt wordt. Als er een alt tekst aanwezig is kan de website nog steeds gebruikt worden door mensen die blind zijn of die immens slecht internet hebben)
* het <meta name="viewport"> element heeft geen [user-scalable="no"] regel, ook is de [maximum-scale] niet lager dan 5 ([user-scalable="no" zorgt dat gebruikers niet in of uit kunnen zoomen. mensen die slechtziend zijn moeten juist kunnen in- of uitzoomen maximum-scale belemmert ook het in- en uitzoomen) 
* er is genoeg contrast tussen voorgrond en achtergrond (met te weinig contrast is tekst slecht leesbaar voor slechtzienden of kleurenblinden)
* Document heeft een <title> (een <title> zorgt dat het duidelijk is waar de website over gaat voor screenreaders en zoekmachines)
* links hebben een duidelijke naam (link tekst is belangrijk voor screenreader gebruikers, zonder link tekst is het onduidelijk waar de link naartoe gaat)
* dingen waar je op mobile op kan tikken zijn groot genoeg met genoeg ruimte (best vanzelf sprekend. Als dit niet het geval is kan het snel gebeuren dat men op het verkeerde ding tikt)

hoe ik de problemen op zou lossen:
de problemen die Lighthouse vindt op deze website zijn best makkelijk op te lossen; een lang attribuut en een main landmark zijn triviaal om toe te voegen. voor lang zou ik alleen naar de html hoeven gaan en `lang="en"` in de opening tag erbij zetten. Voor de missende main landmark zou ik de main om de img heen plaatsen. De rest van de hele website zit onderaan, dus dat zou ik waarschijnlijk in de footer plaatsen