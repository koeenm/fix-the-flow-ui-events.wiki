Welcome to the fix-the-flow-ui-events wiki!

<img width="832" alt="dod's" src="https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/0dda5ef2-cb9d-4b8f-a62e-144f4da07ea5">

Navigeer makkelijk door deze wiki

## Inhoud

>[Analyseren](https://github.com/koeenm/fix-the-flow-ui-events/wiki/analyseren)<br>
[Bouwen](https://github.com/koeenm/fix-the-flow-ui-events/wiki/bouwen)<br>

Scroll op deze pagina verder om alle ui-events te zien.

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

Bij dit event wilde ik in plaats van een 'click' event de functie pas te laten werken wanneer je heb gedubbelklikt op het element. Dat doe je moet 'dblclick'. Dit ziet er zo uit: 

``` JS
design.addEventListener('dblclick', function() {
```

