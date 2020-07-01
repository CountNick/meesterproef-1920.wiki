To display the track information i did the following:

I made an empty template which has a styling of display none:
```ejs

    <% if (typeof(trackData) !== 'undefined') { %>
        <%= console.log(trackData.artists) %>
        <span class="material-icons close-button">close</span>
        <div class="detail-header">
        <img class="detail-img" src="<%= trackData.album.images[1].url %>" alt="">
        <p><%= trackData.name %></p>
        <p><%= trackData.artists[0].name %></p>
        </div>

        <section class="metadata">


        
        <h3>Track information</h3>
        <section class="information-block">
        <section>
        <h4 class="info-title">ISRC</h4>
        <p><%= trackData.external_ids.isrc %></p>
        </section>
        <section>
        <h4 class="info-title">Release date</h4>
        <p><%= trackData.album.release_date %></p>
        </section>
        <section>
            <h4 class="info-title">Album</h4>
            <p><%= trackData.album.name %></p>
        </section>
        </section>

        <section class="lyrics">
            <h3>lyrics</h3>
            <p>
            The Lion of Judah shall break every chain, Shall sit in the sidewalks.

            One of my good friends said, in a reggae rhythm, Alleluia! Inite oneself and love Imanity.'" With King Alpha and Queen Omega. The power of philosophy, floats through my head.

            I'n'I a-hang on in there, Alleluia! And I'n'I, I no leggo; On a misty morning, I want you to straighten out my tomorrow, It gives great joy to see such sweet togetherness.

            'Cause I'll be there at your side." "I'm gone to prepare a place, So take it easy (easy skanking, da da da da da da) Iyaman Iration, yeah! (irie ites!) wo-oo-oh! 'Cause puss and dog they get together.

            And beg bread." Haunted, memories won't let me be, Ini vibration, yeah! (positive!) uh-huh-huh, a yeah! From reality I just can't drift (drift)
            </p>
        </section>

        </section>

    <% } %>

```

Once the information button gets clicked this gets caught up by a piece of javascript code that sends a AJAX request to the server:

```js
const observer = new MutationObserver(function(mutations) {
    mutations.forEach(function(mutation) { 

        

        if(mutation){
            const anchorList = document.querySelectorAll('.track-info-link')
            // console.log('alalala', anchorList)
            anchorList.forEach(anchor => {

                console.log('jaja', anchor)

                anchor.addEventListener('click', function(event){
                    event.preventDefault()
                    document.querySelector('.track-information').style.display = 'block'
                    // console.log(event.target.previousSibling)
                    const trackId = anchor.id
                    const url = anchor.getAttribute('href')
                    console.log(url)
                    fetch(url + '?query=' + trackId + '&async=true' + '&token=' + token)
                        .then(res => res.text())
                        .then(html => {
                            const trackInfo = document.querySelector('.track-information')
                            
                            
                            
                            trackInfo.innerHTML = html
                            const closeButton = document.querySelectorAll('.close-button')
                            console.log(closeButton)
                            closeButton[0].addEventListener('click', () => {
                                trackInfo.style.display = 'none'
                            })
                            closeButton[1].addEventListener('click', () => {
                                trackInfo.style.display = 'none'
                            })

                            
                        })

                })
                // anchor.addEventListener('click', function(event){
                    
                //     console.log(this)
                // })
            })

        }


    });

});

const results = document.querySelector('.search-results')
const projectPage = document.querySelector('.project-page')

        
observer.observe(results, {
    childList: true,
    attributes: true,
    characterData: true,

})
observer.observe(projectPage, {
    childList: true,
    attributes: true,
    characterData: true,

})
```

Waarna de partial naar de client word gestuurd

The partial is then sent to the client and the information screen gets set to display block. The component emptied and gets filled with the component that the client just got back from the server.

