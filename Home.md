Welcome to the fix-the-flow-ui-events wiki!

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



