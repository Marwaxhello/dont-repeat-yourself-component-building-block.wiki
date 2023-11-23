#### `BOUW PROCESS`

Ik ben gestart met het fork- en cloneproces van dit repository. Vervolgens ben ik begonnen met het opzetten van SvelteKit in mijn code door `npm create svelte@latest` in de terminal te typen. Daarna heb ik in de "lib" map een map voor componenten gemaakt en daarin het component `videofilters.svelte` aangemaakt.

<img width="225" alt="Screenshot 2023-11-23 at 19 29 23" src="https://github.com/Marwaxhello/dont-repeat-yourself-component-building-block/assets/112861555/f92ced49-1fee-44a6-9dd2-636cd6a84a80">

#### `OPDRACHT`

Samen hebben we taken verdeeld om te bepalen wie verantwoordelijk is voor welk onderdeel, inclusief de bouw van specifieke componenten. Mijn toegewezen taak was het ontwikkelen van een videosysteem met filters. Wanneer je op de 'volgende' knop klikt, wordt de bijbehorende video en informatie weergegeven. Daarnaast was het mijn verantwoordelijkheid om ervoor te zorgen dat de website niet alleen responsive is, maar ook voldoet aan hoge prestatienormen, gebruikmaakt van progressive enhancement en toegankelijk is voor alle gebruikers.

#### `HTML`

Ik heb een filtersysteem gebouwen 

<main>
  <section>

    <article class="video-player">
    <h2>{videoInfo[currentVideoIndex].title}</h2>
    <p>{@html videoInfo[currentVideoIndex].content}</p>
    
    <aside>
    <button on:click={playPrevious}>
    <img
    class="left-arrow"
    src="./arrow.svg"
    alt="Knop met pijl naar volgende video"
    />
    </button>

    <iframe class="video-iframe" src={videos[currentVideoIndex]} allowfullscreen />

    <button on:click={playNext}>
     <img
    class="right-arrow"
    src="./arrow.svg"
    alt="Knop met pijl naar volgende video"
    />

    </button>
    </aside>
    
  </article>

  </section>
</main>

#### `SCRIPT`

