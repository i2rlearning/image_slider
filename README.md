A full slider program with background music:
  - Pick a specific category or display all
  - Plays music in the background (at this time there is only one file but can accommodate playing multiple songs)
  - Volume control
  - Mousing over the display pauses the slide
  - Items display for 10sec (at this time it is hard-coded) - maybe in a future release I could allow the user to change
  - User may view previous/next slide
  - Both the slides and the music can be set to auto-play continuously
  - Formats: jpg, jpeg, png, gif, webp
  - Remembers all settings once set
  - Button for user to save any of the pictures - opens in a tab then save it from there based on your browser
  - Folders: api, css, js, images, images/categories
  - Folders :
      - images
          - Category A
          - Categpry B...
      All category folders should match the code in index.html:
      <div class="category-wrapper">
            <span class="category-label">Category:</span>
            <select id="category-select">
                <option value="butterflies" selected>Butterflies</option>
                <option value="birds">Birds</option>
                <option value="flowers">Flowers</option>
                <option value="holiness_glory_everlasting">Holiness-Glory-Everlasting</option>
                <option value="Jerusalem">Jerusalem</option>            
                <option value="lions">Lions</option>
                <option value="miracle-photos">Miracle Photos</option>
                <option value="people">People</option>
                <option value="scenic">Scenic</option>
                <option value="sheep">Sheep and Other Animals</option>
                <option value="shofars and trumpets">Shofars and Silver Trumpets</option>
                <option value="unusual">Unusual</option>                    
            </select>
        </div>
  - Live version:  https://www.feedmysheepjerusalem.com/image-slider/
