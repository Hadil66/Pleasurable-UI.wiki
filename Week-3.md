# Maandag 27 mei
## Bouwen
Ik heb de muis animatie gepusht en een [pull request](https://github.com/lisavanmansom/pleasurable-ui/pull/15) aangemaakt.

Vervolgens ben ik begonnen aan een nieuwe feature, namelijk dat het thema van de home pagina veranderd. Tussen 6 uur 's ochtends en 6 uur 's avonds krijg je een 'daytime' thema te zien en tussen 6 uur 's avonds en 6 uur 's ochtends krijg je een 'nighttime' thema te zien. 

Ik heb voor beide thema's een root aangemaakt. Die worden met een `if ... else` in de javascript aangeroepen

### CSS
```
/* DAYTIME BACKGROUND HOMEPAGE */
:root[data-theme='daytime'] {
  --background-color: linear-gradient(22deg, rgba(131,197,190,1) 0%, rgba(0,109,119,1) 100%);
}

/* NIGHTTIME BACKGROUND HOMEPAGE */
:root[data-theme='nighttime'] {
  --background-color: pink;
}

.homescreen {
  background: var(--background-color);
}
```

> **Daytime theme:**

<img src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/783c2764-5724-40cd-b5ad-2e998fa7e308" width="450px">

> **Nighttime theme:**

<img src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/48e3bf94-6f03-4481-b165-f5e9507db295" width="450px">

### JavaScript
```
// Elementen selecteren (datum en tijd)
let date = new Date();
let hour = date.getHours();

// Thema veranderen op basis van het tijdstip (lichte thema (daytime) tussen 6 en 18 uur)
if (hour >= 6 && hour < 18) {
    document.documentElement.dataset.theme = 'daytime';
} else {
    document.documentElement.dataset.theme = 'nighttime';
}
```
[Commit](https://github.com/fdnd-task/pleasurable-ui/commit/933232b3c1d99a5692ce0bc8d081389e3cad2be7)
> Deze code is in deze [branch](https://github.com/lisavanmansom/pleasurable-ui/tree/1-feature-homepage-hadil) te vinden.

# Dinsdag 28 mei
## Schetsen
Ik heb een idee geschetst van de 'all playlist' page.  
<img src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/137bc11e-a7c8-4863-b661-20097476306e" height="300px"> 

> Dit is het uiteindelijke design

<img src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/958dbdcb-af50-4e32-aca0-5ea90d22f4db" width="500px">  

## Bouwen
> De code is [hier](https://github.com/lisavanmansom/pleasurable-ui/tree/3-feature-playlistpage-hadil) te vinden.

Bij het bouwen heb ik weer rekening gehouden met de code conventies. Nu heb ik dat gedaan door het nesten van de code.

```
.playlist-details {
  padding: 1em;
  border-radius: var(--radius-2);
  transform: skew(-0.06turn);
  rotate: -20deg;
  width: max-content;
  position: absolute;
  top: 80%;
  right: -20%;
  background: linear-gradient(135deg, rgba(120, 117, 117, 0.555), rgba(97, 9, 119, 0.675));
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid var(--method-1-d2);
  box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);

  p {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
  }
}
```
[Commit](https://github.com/fdnd-task/pleasurable-ui/commit/044924e30a6e0d71ff176d28738b6a23d314d33d)

# Woensdag 29 mei
## Integreren

<img src= "https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/76c11f55-55ee-49be-8c73-a5ac683a7935" width= "400px"> 

Woensdag hebben we onze site gemerged, aangezien we allemaal in verschillende branches hebben gewerkt.

## Testen
Na het mergen zijn we erachter gekomen dat de images ook op de 'lessons' page zijn veranderd. Ik heb toen de images op de 'all playlists' page een class gegeven.

<img src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/3392e1d1-9aae-43e6-9fe7-92ce1d69e0d3" width="400px">

# Donderdag 30 mei
## Testen
<img src= "https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/67e9337a-6122-4f46-9a68-7ca1eaeb06c3" width="400px">

Door de aanpassingen in het design is de toegankelijkheid ook naar beneden gegaan, we hebben een score van 84.

# Vrijdag 31 mei
### Kampvuursessie 2
 
#### Wat wilden jullie opleveren?
 
We wilden een werkende responsive website met een pleasurable homepage en een pleasurable lessons-page met een clientside fetch. Verder wilden we ook PE als default zodat de website voor iedereen toegankelijk is. Daarnaast hadden we besproken in de laatste week dat we 'all-playlist'-page wilden opleveren.
 
#### Hoe ver zijn jullie gekomen?
 
We hebben een pleasurable homepage met een animatie en een achtergrond die per 12 uur veranderd. Op de lessons-page hebben we een overzicht voor 'own playlist' waar je ook je eigen playlist kan toevoegen, verder is er ook overzicht voor de 'stories' en kan je suggested- & liked playlist. Als laatste hadden we 2 pagina's gemaakt 'all-stories' en 'all-playlist', op deze pagina's kan je een duidelijk overzicht zien van de playlist/stories
 
#### Wat moet er nog worden gedaan?
 
In de site zijn verschillende stijlen waardoor het niet consistent is, hier moeten nog een aantal veranderingen in worden gemaakt zodat het 1 geheel is. Verder kan het meer pleasurable en gebruiksvriendelijk (performance) worden gemaakt.
 
#### Hoe ging de samenwerking? Wat ging goed? Wat kon beter?
 
De samenwerking tussen mij en Hadil ging goed, we hadden duidelijke communicatie en we konden goed feedback aan elkaar geven. Met Misah en Patrick ging de samenwerking minder, dit kwam omdat de communicatie erg stroef ging. Omdat ze vaker afwezig waren was het lastig om samen te werken en te volgen waar ze mee bezig waren. Ik had bij hun het idee dat ze niet heel veel toevoeging aan het team gaven door de stroeve communicatie, wat misschien wel was maar zo kwam het niet over. Verder hebben we ook niet heel veel feedback aan elkaar kunnen geven.
 
Naar mijn mening kon de communicatie veel beter, omdat het vaak erg onduidelijk ging. Ook hadden we afspraken gemaakt om een standup te doen op maandag, woensdag en vrijdag, maar door de afwezigheid had dat niet heel veel waarde. We hadden in het [teamcanvas](https://github.com/lisavanmansom/pleasurable-ui/wiki/Week-1#teamcanvas) ook afspraken vastgelegd bij values en roles + activities, als ik daarop op terugkijk zie ik dat we ons daar ook niet helemaal aangehouden hebben.
