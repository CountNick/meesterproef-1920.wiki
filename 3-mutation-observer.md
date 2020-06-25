Onze webapplicatie werd eerst alleen serverside gerenderd, dit betekent dat er na een refresh op een nieuw nummer geklikt kon worden om een nummer af te spelen. Toen ik bezig was met de livesearch functie ontdekte ik dat deze playknoppen er in de zero state nog niet zijn. Ik moest dus een manier vinden om veranderingen binnen een DOM element te kunnen registreren zodat er bij elke verandering opnieuw een eventListener toegevoegd kon worden aan de nieuwe elementen(in dit geval dus elke keer als er werd gezocht).

NA wat onderzoek te doen ontdekte ik dat er zoiets is als de [mutation observer](https://developer.mozilla.org/nl/docs/Web/API/MutationObserver). Hiermee kan je veranderingen in de DOM opvangen en hier iets mee doen.

hoe het werkt:

Je maakt een nieuwe observer een: 

```js
const observer = new MutationObserver(function(mutations) {
...
})
```

Binnen de observer kan je kijken wat voor mutattions er zijn:

```js
const observer = new MutationObserver(function(mutations) {
mutations.forEach(function(mutation) {
   if(mutation){
     console.log(mutation)
   }
})
...
})
```

hoe ik dit heb gebruikt
```js
        const observer = new MutationObserver(function(mutations) {

            mutations.forEach(function(mutation) {
              if(mutation){

                  const playButtonList = document.querySelectorAll('.playButton')

                  playButtonList.forEach((playButton) => {

                    playButton.addEventListener('click', start)
                    // playButton.removeEventListener('click', start)

                })
              }
            })
        })
        
        const results = document.querySelectorAll('.search-results')
```

