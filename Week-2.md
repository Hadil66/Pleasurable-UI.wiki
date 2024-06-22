## Bouwen
Ik heb de muis animatie aangepast. Ik heb gebruik gemaakt van keyframes. Ik heb de kop en staart geanimeerd.

**Staart:**
```
/* MOUSE TAIL WIGGLE ANIMATION */

#staart {
  animation: tail-wiggle 3s infinite ease-in-out;
  transform-origin: top right;
}

@keyframes tail-wiggle {
  0%, 
  100% { transform: skewY(0deg); }
  50% {  transform: skewY(3deg); }
}
```

**Kop:** 
```
/* KOP WOBBLE ANIMATION */

.kop {
  animation: kop-wobble 3s infinite linear;
  transform-origin: bottom center;
}

@keyframes kop-wobble {
  0%, 
  100% { transform: rotate(0deg); }
  25% { transform: rotate(3deg); }
  75% { transform: rotate(-3deg); }
}
```

<img src= "https://github.com/fdnd-task/pleasurable-ui/assets/144008714/b40e0ac3-c241-4c64-b4a0-4365f0a1019f" width="400px"> 

> Deze code is in deze [branch](https://github.com/lisavanmansom/pleasurable-ui/tree/1-feature-homepage-hadil) te vinden.

