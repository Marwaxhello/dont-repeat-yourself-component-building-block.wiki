#### `BOUW PROCESS`

Ik ben gestart met het fork- en cloneproces van dit repository. Vervolgens ben ik begonnen met het opzetten van SvelteKit in mijn code door `npm create svelte@latest` in de terminal te typen. Daarna heb ik in de "lib" map een map voor componenten gemaakt en daarin het component `videofilters.svelte` aangemaakt.

<img width="225" alt="Screenshot 2023-11-23 at 19 29 23" src="https://github.com/Marwaxhello/dont-repeat-yourself-component-building-block/assets/112861555/f92ced49-1fee-44a6-9dd2-636cd6a84a80">

#### `OPDRACHT`

Samen hebben we taken verdeeld om te bepalen wie verantwoordelijk is voor welk onderdeel, inclusief de bouw van specifieke componenten. Mijn toegewezen taak was het ontwikkelen van een videosysteem met filters. Wanneer je op de 'volgende' knop klikt, wordt de bijbehorende video en informatie weergegeven. Daarnaast was het mijn verantwoordelijkheid om ervoor te zorgen dat de website niet alleen responsive is, maar ook voldoet aan hoge prestatienormen, gebruikmaakt van progressive enhancement en toegankelijk is voor alle gebruikers.

#### `HTML`

Ik heb een filtersysteem gebouwen 

```html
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

```

#### `STYLES`

```css

<style>
  :root {
    /* Visual Thinking: Primary Colors: Zie kleuren styleguide of eventueel Figma designs voor gebruik! */

    --vtDarkBlue: #090940;
    --vtLightBlue: #67c5d1;
    --vtYellow: #feb51e;
    --vtRed: #f96c4f;
    --vtWhite: #ffffff;


```
```css
  /* Iframe styling */

  .video-iframe {
    margin-bottom: 2em;
    margin-top: 4em;
    width: 560px;
    height: 315px;
  }

  aside {
    display: flex;
    justify-content: center;
    align-items: center;
  }

  @media only screen and (max-width: 480px) {
  /* Adjust styles for screens smaller than 480px (typical mobile sizes, including iPhone 13) */
  .video-iframe {
    margin-bottom: 0.5em;
    margin-top: 1em;
    width: 250px;
    height: 141px;
  }
```

#### `SCRIPT`

```js
<script>
  let currentVideoIndex = 0;

  const videos = [
    "https://www.youtube.com/embed/yr-rRMElLFg?si=CkdyjnxpUFMqM7se",
    "https://www.youtube.com/embed/KaX4moO99mA?si=-Ga2yVRDq6corNkW",
  ];

   const videoInfo = [
    {
      title: "Onderzoeken en begrijpen",
      content: `
          De wereld wordt steeds complexer en het maken van tekeningen kan helpen
        bij het begrijpen en overbrengen van ideeën. Visual thinking wordt in
        het bedrijfsleven steeds meer toegepast maar voor de praktijk van het
        hoger onderwijs vormt het nog een uitdaging. Het is nog niet zo gewoon
        om als docent (live) te tekenen tijdens het geven van de les of om als
        student visuele aantekeningen te maken (sketchnotes). <br />
        <br />
        En dit terwijl het aantoonbaar gunstig is om studenten zelf te laten tekenen.
        Zo kunnen ze zich beter concentreren en worden er meerdere zintuigen tegelijk
        geprikkeld. Naast het verhogen van de participatie wordt het ook voor de
        docent een stuk inzichtelijker wie er actief meedoet aan de les en wat er
        van de stof begrepen wordt. De docent kan de sketchnotes tijdens of na de
        les bekijken en daar weer vragen over stellen. <br />
        <br />
        Waar je bij geschreven tekst gemakkelijk een hele zin of woord kunt overschrijven
        zonder daadwerkelijk te begrijpen waar het over gaat, is dat bij het maken
        van visuele aantekeningen veel moeilijker. Andersom hoef je de taal niet
        volledig meester te zijn om toch aan te tonen dat je een bepaalde term wel
        begrijpt. In de kennisclip wordt uitgelegd hoe visual thinking studenten
        de lesstof beter laat begrijpen en hoe de werkvormen op het platform hierbij
        kunnen helpen.
      `,
    },
       {
      title: "Organiseren en plannen",
      content: `
        Een belangrijk onderdeel van studeren is het plannen en organiseren van
        je studie. Veel studenten zeggen dat ze ‘beter hadden moeten plannen’
        als ze een vak of project niet halen. Er zijn talloze digitale tools en
        agenda’s te vinden waarmee studenten een planning kunnen maken maar het
        maken van een ‘analoge’ planning (iets wat zoveel betekent als met pen
        en papier) helpt het best bij het onthouden van de informatie. <br />
         <br />
        Er zitten namelijk een heleboel ‘visuele aanwijzingen’ in deze handeling: zoals de
        vormen van de letters, het tactiele gevoel van pen en papier, de
        plaatsing van jouw woorden op het papier en details, zoals gevouwen
        hoekjes en de kleur van de inkt.Je brein absorbeert als het ware al deze informatie die later als een
        trigger fungeert: je kan de informatie exacter terughalen uit je
        geheugen. In de kennisclip wordt uitgelegd hoe visual thinking studenten
        kan helpen te organiseren en plannen en hoe de werkvormen op het
        platform hierop aansluiten.
      `,
    },

  function playPrevious() {
    if (currentVideoIndex > 0) {
      currentVideoIndex -= 1;
    }
  }

  function playNext() {
    if (currentVideoIndex < videos.length - 1) {
      currentVideoIndex += 1;
    }
  }

</script>

```
anable tag