``` <h1>Upload Plant</h1>
      <form>
        <fieldset class="form-file">
          <div>
            <input type="file" id="file-upload" />
            <label for="file-upload" class="file-btn"
              ><i class="fa fa-upload"></i>Upload afbeelding</label
            >
            <p>Upload een afbeelding of sleep het hierheen</p>
          </div>
        </fieldset>

        <fieldset>
          <label for="name">Naam Plant:</label>
          <input type="text" name="name" />
          <label for="text">Beschrijving plant</label>
          <textarea rows="4" minlength="18" maxlength="200">
         De plant is nog maar 1 week oud, helaas door de allergieën van mijn poezen moet ik afscheid nemen van deze prachtige plant.......</textarea
          >
        </fieldset>

        <button type="submit">Stek plaatsen</button>
        <img href="assets/icons-plantswap/ecology.png" /><a href="/" alt="terug"
          >Terug</a
        >
      </form>
```
Deze code weergeeft een HTML-formulier met drie velden: een file input field, text input field en een textarea.
Het eerste field weergeeft een invoerveld voor bestanden, dat wordt weergegeven door het invoerelement met een type attribuut van "file". Met dit veld kan de gebruiker een bestand van zijn apparaat selecteren om te uploaden
```
:root {
  --primary-clr: #4e7141;
  --secondary-clr: #333467;
  --tertiary-clr: #f26f21;
  --white-clr: #fff;
  --radius-value: 5px;
  --text-color: #000;
  --font-name: arial, helvetica, sans-serif;
  --line-height: 1.5rem;
  --font-weight: bold;
  --background-code-clr: #d6d6e1;
  --box-shhw: 1px 0 10px rgba(0, 0, 0, 0.15);
}
```

Deze code in de ''root'' worden globaal door het hele document gebruikt om de stylesheet/huisstijl van een webpagina te onderhouden. 
omdat je de waarde van de variabele op één plaats hoeft te wijzigen, in plaats van elke instantie van die waarde op te sporen door het hele stijlblad werk je efficiënt en snel en pas je de juiste kleuren enzv. gemakkelijk toe.