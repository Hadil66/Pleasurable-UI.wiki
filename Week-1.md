# Maandag 13 mei
Pleasurable Interface
> Ontwerp en maak voor een opdrachtgever een interface waar gebruikers blij van worden. Deze leertaak hoort bij sprint 11 "Pleasurable UI". Ik werk samen met [Patrick](), [Lisa](https://github.com/lisavanmansom) en [Misah](https://github.com/MisahSaid) in een team voor onze opdrachtgever Tumi Mundo.  

## Analyseren
### Planning

Op maandag zijn we begonnen met het analyseren van de leertaak en een planning te maken, ook hebben we een [projectboard](https://github.com/users/lisavanmansom/projects/4/views/1) gemaakt. Verder hebben we ook afspraken gemaakt hoe we te werk gaan.

**Taken week 1:**
Responsive design + fetch
Playlist toevoegen + redesign
Homepage redesign

**Maandag 13.05:**
Planning + Taakvaerdeling

**Dinsdag 14.05:**
Practicum + Fectch klaar

**Woensdag 15.05:**
Begin homepage

**Donderdag 16.05:**
Verder aan persoonlijke taken

**Vrijdag 17.05:**
Pull request  + Branches - Homepage afronden

***

### Code conventies
Door code conventies op te stellen zorgen we ervoor dat het document overzichtelijk en geordend is.
#### Inpringen
Bij het inspringen hebben we afgesproken dat we het laten inspringen per element.

```
        <div class="header-allstories">
            <div class="header-title"><h3>All stories</h3>
            <a href="/allstories"><p>Show all stories</p></a></div>

            <form action="/" method="get">

                <% language.forEach(language => { %>
                <button title="language" type="button">
                  <img src="https://fdnd-agency.directus.app/assets/<%= language.flag %>" width="25" height="10"
                  onerror="this.onerror=null;this.src='Placeholder-2.png';" alt="language flag">
                  <%- language.language %>
                </button>
                <% }) %>

            </form>
        </div>
```
#### Comments
We gaan gebruik maken van comments waar het nodig is, bij JS is het een must, en bij CSS gebruiken we het om duidelijk te maken wat de code betekent en wat er wordt aangeroepen.

```
  /* colourpalette */
  /*--------b---w------ */
  --white: #F5FAFF;
  --black: hsla( 0, 0%, 0%,1);
```

#### Annotatie css
Het CSS bestand delen we in door generieke css, de root, en font-face bovenaan in het document te zetten. Daaronder komt specifiekere css, voor de specifiekere css maken we gebruik van css nesting. Omdat nesting niet door elke browser wordt gesupport maken we ook gebruik van generieke css.

##### generieke css

Bovenaan de pagina staat generieke CSS, dit staat zoveel mogelijk als DRY-code

```
* {  margin: 0; padding: 0; box-sizing: border-box; scrollbar-width: none; list-style: none;}
*::-webkit-scrollbar {display: none;}


h1, h2, h3, 
h4, h5, h6 {
  font-family: "poppins";
  font-weight: 200;
  color: var(--white);
}
```

##### nesting css

Voor de specifiekere css maken we gebruik van nesting.

```
.sug-circle {
      width: 580px;
      height: 580px;
      font-size: 0.8em;
      letter-spacing: .2em;
      animation: rotate-center 30s linear infinite both;
      position: absolute;
      z-index: 10;
      text-transform: uppercase;
      pointer-events: none;
       
       svg {
          display: block;
          overflow: visible;
          color: var(--white);
          fill: var(--method-1-l);
          font-family: var(--primary-font);
       }
     }
```

#### Naamgeving

Bij de naamgeving van de bestanden maken we gebruik van onderkast en '-' tussen woorden in.

##### Classnames

Bij classnames maken we gebruiker van een '-' tussen worden en maken we geen gebruik van bovenkast.

```
    <section class="sug-playlist">
```

#### Javascript annotatie

Bij de Javascript hebben we afgesproken dat comments een must is, hierdoor maken we het duidelijk voor elkaar wat er gebeurd bij het stukje code.

## Ontwerp
### Sitemap + wireflow

Met het ontwerpen zijn we begonnen met een sitemap/uml-diagram te maken van de pagina's hiermee maken we een duidelijk overzicht van de routes die we willen gebruiken. Vanuit de sitemap hebben we wireframes gemaakt van bepaalde pagina's (playlist, all-playlists, route via nav).

<img width="750" alt="Scherm­afbeelding 2024-05-13 om 12 56 20" src="https://github.com/lisavanmansom/pleasurable-ui/assets/144007419/752781ab-154e-43c1-bf08-78ff80f1a1d9">

Daarna hebben Lisa en ik oriënterende schetsen gemaakt van de homepage omdat we van plan zijn deze te re-designen. Na het bespreken van beide schetsen hebben we de elementen en het design gekozen.

<img width="750" src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/e12ceeac-5a24-437f-a3e0-3ca26ae4f390">

Vervolgens heb ik een breakdownschets gemaakt van de homepage. 

<img width="750" src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/b0ffb830-7348-49ad-9b8c-bba1ba7e3467">

# Woensdag 15 mei
## Analyseren
**Afspraken pull request**: 
- Misah: Lisa en Hadil
- Patrick: Lisa en Hadil
- Lisa: Misah en Patrik
- Hadil: Misah en Patrick

## Ontwerpen
Vervolgens heb ik een verbeterd ontwerp gemaakt in Figma.

<img src="https://github.com/Hadil24A/Pleasurable-UI/assets/144008714/96788990-f655-4df2-a6f1-887fc59ff22d" width="750px">


# Vrijdag 16 mei
## Analyseren
### Kampvuursessie 1

**Wat willen jullie opleveren?**

Een goede werkende responsive website met een homepage en een lessons-page met een clientside fetch. Onze focus ligt op enhancen, we willen PE als default zodat de website voor iedereen toegankelijk is.

**Hoe ver zijn jullie?**

Op dit moment hebben we een homepage redesign gemaakt, de lessons-page is grotendeels PE gemaakt, er moeten nog een aantal kleine aanpassingen zodat het PE de default is.

**Wat moet er nog worden gedaan?**

De lessons-page moet nog responsive worden gemaakt en een aantal aanpassingen om het helemaal PE te maken. Aan de homepage gaan we ook nog verder werken.

**Hoe gaat de samenwerking? Wat gaat goed? Wat kan beter?**

De samenwerking gaat tot nu toe goed. We hebben op maandag duidelijk afspraken en code conventies gemaakt waardoor het voor iedereen duidelijk is. Misschien kan de communicatie not wat beter en kunnen we misschien vaker standups doen zodat het duidelijk is waar iedereen mee bezig is.

### Teamcanvas

#### Doel (gezamenlijk  doel)

Een website presenteren die meerdere animaties bevat maar wel PE is.

Responsive design, PE als default in de webpages.

#### Values (Welke waarden kiezen wij)

Eerlijk voorop!

#### Roles & skills (Benoem de specifieke rollen en taken van elk teamlid)

We verdelen de taken aan de begin van de week, hierdoor veranderd de dynamiek in het team en kunnen we beter feedback op elkaar geven.

#### Rules & activities

Dit hebben we vastgelegd in het [projectboard.](https://github.com/users/lisavanmansom/projects/4)



