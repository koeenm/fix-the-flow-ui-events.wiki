## Inleiding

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

## UI Events

### Event 1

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


### Event 2

![IMG_1515](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/7a5906b0-f8fb-4eb9-9fdf-751d6ab8511d)

Bij dit event wilde ik in plaats van een 'click' event de functie pas te laten werken wanneer je heb gedubbelklikt op het element. Dat doe je moet 'dblclick'. Dit ziet er zo uit: 

``` JS
design.addEventListener('dblclick', function() {
```

### Event 3

![IMG_1516](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/c8c497f2-a4f9-4c9a-a22e-2729df190d71)

Hier wil ik een keydown maken. Dit is al wat geavenceerder, maar de basisregels blijven hetzelfde. 

Ik begin met het definieren van een let:

``` JS
let and = document.querySelector('a:nth-of-type(3)')
```

Daarna voeg ik hier een eventListener aan toe:

``` JS
document.addEventListener('keydown', key1) //schrijf 'document' in plaats van de let (naam) want anders werkt de keydown niet goed

// BELANGRIJK -------------------------------------------------
// als je eerst de let (naam) schrijft dan werkt het event alleen wanneer je gefocust bent op de functie. Met document hoef je niet gefocust te zijn op de functie.
// ------------------------------------------------------------
```

Ik heb hierbij extra informatie geschreven. Eerst had ik een probleem waarbij ik gefocust moest zijn op de knop voordat de keydown interactie werkte, maar door 'document' voor de eventListener te schrijven inplaats van de naam van mijn let.
