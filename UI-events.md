# Inleiding

In deze deeltaak oefenen we moet UI events. We gaan korte interacties maken en met verschillende eventListeners werken.


Om de javascript voor elkaar te krijgen moet je een 3 stappenplan volgen.

Als eerste koppel je een element met een naam. 
Zoals: 

``` JS 
let frontend = document.querySelector('a:nth-of-type(1)')
```

Daarna hang je er een event aan en geef je de class aan die zich activeert na het event:

``` JS
frontend.addEventListener('click', function() {
  frontend.classList.toggle('frontend')
})
```

Scroll op deze pagina verder om alle ui-events te zien.

# UI Events

## Event 1

Ik wilde een 'click' event gebruiken om de achtergrond van kleur te laten veranderen. Dus in het kort: <br> <br>
![click event](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/971d43a5-182b-4872-bc0f-887437883902)

Als eerste voeg je een querySelector toe:

``` JS
let frontend = document.querySelector('a:nth-of-type(1)')
```
<br>
Daarna voeg je een eventListener toe, in dit geval is dat 'click':

``` JS
frontend.addEventListener('click', function() {
```
en tot slot voeg je de class toe die activeert wanneer het event is geweest, in dit geval word de class 'frontend' getoggled:

``` JS
  frontend.classList.toggle('frontend')
})
```
In het geheel komt het er dan zo uit te zien:

``` JS
let frontend = document.querySelector('a:nth-of-type(1)')

frontend.addEventListener('click', function() {
  frontend.classList.toggle('frontend')
})
```

<br>
Wat er dan gebeurt is dit:

Voor het event 'click': <br>
![image](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/b0e3da63-9c2d-4584-9b8c-b8d8a83c5bec)

Na het event 'click': <br>
![image](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/78218adb-38c7-47b1-9c2b-eae1845fc3a5)


## Event 2

![IMG_1515](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/7a5906b0-f8fb-4eb9-9fdf-751d6ab8511d)

Bij dit event wilde ik in plaats van een 'click' event de functie pas te laten werken wanneer je heb gedubbelklikt op het element. Dat doe je moet 'dblclick'. Dit ziet er zo uit: 

``` JS
design.addEventListener('dblclick', function() {
```

## Event 3

![IMG_1516](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/c8c497f2-a4f9-4c9a-a22e-2729df190d71)

Hier wil ik een keydown maken. Dit is al wat geavenceerder, maar de basisregels blijven hetzelfde. 

Ik begin met het definieren van een let:

``` JS
let and = document.querySelector('a:nth-of-type(3)')
```

Daarna voeg ik hier een eventListener aan toe:

``` JS
document.addEventListener('keydown', key1) //schrijf 'document' 
in plaats van de let (naam) want anders werkt de keydown niet goed

// BELANGRIJK -------------------------------------------------
// als je eerst de let (naam) schrijft dan werkt het event alleen 
wanneer je gefocust bent op de functie. Met document hoef je niet gefocust
 te zijn op de functie.
// ------------------------------------------------------------
```

Ik heb hierbij extra informatie geschreven. Eerst had ik een probleem waarbij ik gefocust moest zijn op de knop voordat de keydown interactie werkte, maar door 'document' voor de eventListener te schrijven inplaats van de naam van mijn let.

Hierna schrijf je de functie. In de functie schrijf je 'if', wat aanduid dat, in dit geval, wanneer je op '1' klikt, de class 'flip' getoggled word.

``` JS
  function key1(event) {
    if (event.key === "1") {
      and.classList.toggle("flip");
    }
  }
```

## Button 4

Op deze knop doe ik weer een keydown. Hier druk ik in plaats van '1' '2' in, ik heb twee keer een keydown gemaakt, omdat ik deze in eerst instantie lastig vond om te maken. Daarom wilde ik hem voor herhaling nog een keer maken zodat ik het beter kan.

``` JS
let dev = document.querySelector('a:nth-of-type(4)')

document.addEventListener('keydown', key2)

function key2(event) {
  if (event.key === "2") {
    dev.classList.toggle("flipper");
  }
}
```
De javascript is vrijwel hetzelfde als bij de vorige keydown event. Het enige verschil is dat je hier op '2' klikt, en wanneer je daarop klikt word er een andere class getoggled genaamt 'flipper'. Dit betekend dat hij in dit geval een andere animatie zal tonen.

## Button 5

Ik wil hoveren over de knop, en dan moet er een animatie gebeuren. Dit kan je in principe ook met css doen, maar ik wil oefenen met javascript.

Als eerste stap maak je weer een querySelector aan.

``` JS
// Button 5
// ik ga met hover een animatie laten gebeuren
let sprint = document.querySelector('a:nth-of-type(5)')
```

Daarna voeg je er een eventListener aan toe:

``` JS
sprint.addEventListener('mouseover', sprintHandler)
```

En tot slot schrijf je de functie:

``` JS
  function sprintHandler(event) {
    sprint.classList.toggle("bounce");
  }
```

## Button 6

Bij deze knop komt de animatie, wanneer je met je muis over het element gaat en er ook weer vanaf gaat. Dit doe je met mouseleave:

``` JS
fix.addEventListener('mouseleave', fixHandler)
```

Wanneer die event is voltooid word de class 'scale-down' getoggled:

``` JS
  function fixHandler(event) {
    fix.classList.toggle("size-down")
  }
```

## Button 7

Als je op CTRL + C klikt word de animatie uitgevoerd:

```JS
document.addEventListener('copy', theHandler)
```

## Button 8 

Hier bij is het principe als de vorige knop hetzelfde. Alleen in plaats van dat je hier kopieert, plak je hier. Dus gebruik je CTRL + V.

``` JS
document.addEventListener('paste', flowHandler)
```

## Bonus knop: ?

Ik vond het onduidelijk voor mezelf welke knoppen welke interactie nodig had. Dus ik dacht bij mezelf. Als het voor mij al onduidelijk is, dan is het voor de gebruiker van mijn site al helemaal niet te begrijpen.

Dit was een stukje lastiger.

Tijdens de css challenge op dinsdag hadden we ingezoomed op animaties met css. Hierbij gebruik je keyframes. 
Ik had een aparte knop gemaakt voor mijn 'info' knop. En deze had ik laten animeren wanneer je op deze knop klikte. 

``` JS
let info = document.querySelector('h1')

info.addEventListener('click', infoHandler)

function infoHandler() {
  info.classList.toggle('hulp');
```

Wat er nu gebeurt is, wanneer je op de 'h1' knop klikt, dus de door mij gemaakte knop, dan word de class 'hulp' getoggled. Deze class heb ik gekoppeld aan een keyframe, dus dan komt er een animatie:

``` CSS
.hulp {
  animation-name: info;
  animation-duration: 2s;
  animation-iteration-count: 1;
  animation-fill-mode: forwards;
}

@keyframes info {
  0% {
    width: 2.25em;
    height: 2em;
  }
  50% {
    width: 90vw;
    height: 2em;
  }
  100% {
    width: 90vw;
    height: 4.5em;
  }
}
```

Dit is al een goed begin. Maar de tekst met uitleg moet nu nog tevoorschijn komen wanneer je op de knop klikt. 

``` JS
  const popup = document.querySelector('.pop-up');
  if (info.classList.contains('hulp')) {
    popup.style.display = "block";
    popup.classList.toggle("opacity");
  } else {
    popup.style.display = "none";
  }
}
```

Dit stukje heb ik niet helemaal zelf geschreven. Met dit gedeelte had ik vrij veel moeite, al is het, nu ik het bekijk, niet zo heel moeilijk. Ik heb samen met Jasper naar dit probleem gekeken en we hebben het toen vrij snel opgelost.

``` CSS
.pop-up {
  display: none;
}
```

In eerst instantie moet de hulptekst op display: none; staan. Zodat de tekst niet in gebruik is wanneer deze niet is getoggled.

Daarna verander ik de 'display' wanneer je op de knop klikt:

``` JS
    popup.style.display = "block";
```

Ook wilde ik niet dat de tekst gelijk tevoorschijn kwam, want dan zou de tekst in het eerste geval buiten het vak staan. Dit heb ik opgelost door weer een animatie te maken, met opacity:

``` JS
.opacity {
  animation: opacity 2s; /* Adjust duration as needed */
  transform-style: preserve;
}


@keyframes opacity {
  0% {
    opacity: 0;
  }
  75% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
```

Ik heb de keyframes gekoppeld aan mijn class 'opacity' en deze class word getoggled wanneer je op de de hulpknop klikt:

``` JS
  if (info.classList.contains('hulp')) {
   // popup.style.display = "block";
    popup.classList.toggle("opacity");
```



