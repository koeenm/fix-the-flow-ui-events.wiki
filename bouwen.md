## 

Om de javascript voor elkaar te krijgen moet je een 3 stappenplan volgen.

Als eerste koppel je een element met een naam. 
Zoals: 
``` JS 
let frontend = document.querySelector('a:nth-of-type(1)')
```

Daarna hang je er een event aan:
``` JS
frontend.addEventListener('click', frontendHandler)
```
Ik heb hier een functie bij de eventListener toegevoegd. Dit zorgt er voor dat ik makkelijker deze functie kan hergebruiken, door alleen die naam opnieuw te gebruiken.

<br>
Daarna geef je de class aan die zich activeert na het event
``` JS
function frontendHandler() {
  frontent.classList.toggle('frontend')
}
```