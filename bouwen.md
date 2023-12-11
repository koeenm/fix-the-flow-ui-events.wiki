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

Voor de het event 'click': <br>
![image](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/b0e3da63-9c2d-4584-9b8c-b8d8a83c5bec)

Na het event 'click': <br>
![image](https://github.com/koeenm/fix-the-flow-ui-events/assets/144009715/78218adb-38c7-47b1-9c2b-eae1845fc3a5)

