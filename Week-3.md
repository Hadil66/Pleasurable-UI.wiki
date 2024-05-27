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