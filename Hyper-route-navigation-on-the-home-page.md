* The **hyper route navigation** is a `grid` layout.
* [CSS Media Queries](https://websiteedu.com/media-queries-for-mobile-and-tablets/) are used to resize the grid between 4, 3, 2, and 1 columns based on the size of the display.
* Each image item is `width:199px x height:159px`.
* Images are sourced from the **SWCCG Cards**.<br />_Hi-Resolution scans should be used as the source instead of the Low-Resolution gif's._


## Card Image Sources

| link title           | card source for image | card set |
|----------------------|-----------------------|-----------------------|
| virtual cards        | Hunt down and destroy the Jedi | Special Edition / v13 |
| advanced rulebook    | Obi-Wan's Journal | Reflections 2 |
| event decklist       | I want that map | v8 |
| forums               | No civility, only politics | Coruscant |
|                      | | |
| podcasts and videos  | Boonta Eve Podrace | Tatooine |
| tournament resources | All Wings Report In | Special Edition |
| event calendar       | The Bith Shuffle | Premiere |
| card database        | SCOMP Link Access | Premiere |
|                      | | |
| new players          | Mindful of the Future | Coruscant / v4 |
| demo decks           | Jedi Levitation | Dagobah / v0 |
| online play          | Masterful Move | Special Edition |
| cube                 | Watto's Chance Cube | Tatooine |

## Hyper Route Code:

```html
<style type="text/css">
@media screen and (min-width: 700px) {
  .hyperroute-grid-container {
    grid-template-columns: auto auto auto auto;
    grid-gap: 4px;
    display: grid;
    background-color: #000000;
  }
}

@media screen and (max-width: 700px) {
  .hyperroute-grid-container {
    grid-template-columns: auto auto auto;
    grid-gap: 4px;
    display: grid;
    background-color: #000000;
  }
}

@media screen and (max-width: 600px) {
   .hyperroute-grid-container {
      grid-template-columns: auto auto;
      grid-gap: 4px;
      display: grid;
      background-color: #000000;
   }
}

@media screen and (max-width: 300px) {
   .hyperroute-grid-container {
      grid-template-columns: auto;
      grid-gap: 4px;
      display: grid;
      background-color: #000000;
   }
}

@media screen and (min-width: 600px) {
  .hyperroute-grid-item {
    background-color: #000000;
    border: 1px solid #000000;
    padding: 4.1px;
    text-align: center;
    width:199px; height:159px;
  }
}

@media screen and (max-width: 600px) {
  .hyperroute-grid-item {
    background-color: #000000;
    border: 1px solid #000000;
    padding: 0px;
    text-align: center;
    width:199px; height:159px;
  }
}



.hyperroute-grid-item img {
    opacity: 1.0;
    transition: opacity 1s ease-in-out;
    -moz-transition: opacity 1s ease-in-out;
    -webkit-transition: opacity 1s ease-in-out;
}

.hyperroute-grid-item img:hover {
    opacity: 0.6;
    transition: opacity .55s ease-in-out;
    -moz-transition: opacity .55s ease-in-out;
    -webkit-transition: opacity .55s ease-in-out;
}​


</style>


<div class="hyperroute-grid-container">
  <div class="hyperroute-grid-item"><a href="/virtual-slips/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/virtual_cards.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/rules/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/advanced_rulebook.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/tournaments/#decklists"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/event_decklists.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="https://forum.starwarsccg.org/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/forums.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/podcasts-videos/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/podcasts_and_videos.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/tournaments/#resources"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/tournament_resources.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/tournaments/#calendar"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/event_calendar.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="https://scomp.starwarsccg.org/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/card_database.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/news-returning-players/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/new_players.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/star-wars-demo-decks-for-beginners/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/demo_decks.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/online-play/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/online_play.png" /></a></div>
  <div class="hyperroute-grid-item"><a href="/cube/"><img style="width:199px; height:159px;" src="https://res.starwarsccg.org/hyperroute/cube.png" /></a></div>
</div>

```