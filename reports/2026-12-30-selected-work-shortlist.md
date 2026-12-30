# Selected work at launch

**Recommendation** — Keep one six-film gallery and zero separate featured cases. Six fills two rows on desktop and three on tablet, and cuts the phone scroll from fifteen tiles to six. The first three films carry the lead. Together the six show three commercials, one corporate film, one event and one music video, each for a different client or artist.

The live prototype on `kwf-web-dev:4000` renders a single 15-tile gallery. The four entries in `CASES` also exist in `GALLERY` and aren’t displayed as a separate section. On the homepage, remove the filter pills, show the six in a fixed order, and put a **View all work** link below the grid. Maintain the homepage six as a selectable subset of the full portfolio so any project can rotate in.

## Gallery order and frame picks

| # | Project | Why it stays | Frame to pull |
| --- | --- | --- | --- |
| 1 | JAL × Sandra Dewi · Commercial | An international client and a human-scale opener, with Sandra’s face doing the work at tile size. | Sandra mid-step or turning in the street, with the red jacket and the depth of the street in view. |
| 2 | Gajah Tunggal · Corporate | The tire press makes the manufacturing process the subject and gives the portfolio a concrete industrial example. | A wider press shot with the tire and the machinery in the same frame. The current Drive tile has captions across the bottom. |
| 3 | Honda City Hatchback launch film · Commercial | The launch film represents automotive work with a clear visual idea in the blue garage lighting and red taillights. | A rear three-quarter shot with enough light to read the car’s silhouette at phone size. |
| 4 | UAE GEEP in Jakarta · Live event | Opens the second row with international production servicing. The eight-camera live gallery gives prospective producers a specific example they can read about. | Start with the existing stage photo. Keep the speaker and flags in the 16:9 crop. |
| 5 | Ruth Garcia — More Than Just A Friend · Music video | The warm, composed interior gives the music slot an intimate, narrative image. | Pull the seated profile in the warm interior. Leave room in the direction of her gaze and keep the window lines that frame her. |
| 6 | Natur-E White · Commercial | Closes on a bright outdoor beauty shot and adds consumer product work alongside airline and automotive. | Pull a clean outdoor portrait with soft green background and light on the face. |

Pull five clean 16:9 film stills, including Gajah Tunggal, and crop the existing GEEP stage photo to 16:9. Keep the subjects legible at phone size. Use frames clear of baked-in titles, captions, watermarks, promo graphics and black bars.

Link GEEP to its existing Work page at `/work/uae-geep-jakarta/`. The Hugo preview serves that page, and the homepage gallery currently opens films in a player, so GEEP needs a linked card in the builder brief if approved.

## Full portfolio

Use the existing `/work/` page as the main portfolio. The Hugo preview currently lists two case studies, UAE GEEP and DXOMARK. Expand the page to include the current gallery’s fifteen projects, keeping both case studies and one listing per project. Keep the YouTube channel link as a secondary route from the full portfolio.

The ten projects moving off the homepage stay browseable on `/work/`: Formula E Jakarta, AION ES, Telkomsel MyAds, Honor of Kings, Honda Sensing, Kaleb J × PJ Morton’s *Please Don’t Walk Away*, Honda HR-V invitation, OctaFX Indonesia, Molycop’s Cilegon and Cikande opening, and Kerry Group’s Cikarang facility. Preserve their existing playback sources. Molycop and Kerry Group currently play from Drive.

Reviewed the rendered prototype in Chromium, all fifteen local thumbnails in `public/media/work/`, and the GEEP Work page on the Hugo preview. The five film-frame directions are based on the current thumbnails. Exact clean frames still need to be selected from the source films.
