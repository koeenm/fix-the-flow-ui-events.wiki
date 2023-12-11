## 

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
