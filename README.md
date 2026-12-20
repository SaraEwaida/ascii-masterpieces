# ASCII Masterpieces

Famous paintings rebuilt from text characters. Every mark on the canvas is a glyph drawn with `fillText()`. While the painting builds up, the panel below it types out the real JavaScript that is drawing it and highlights the line being run.

Each painting is one self-contained HTML file with no libraries. To view one, download it and open it in Chrome.

| The Scream (Edvard Munch) | Salvator Mundi (Leonardo da Vinci) | The Death of Marat (Jacques-Louis David) |
|---|---|---|
| ![The Scream](the-scream/preview.jpg) | ![Salvator Mundi](salvator-mundi/preview.jpg) | ![The Death of Marat](the-death-of-marat/preview.jpg) |
| [`the_scream.html`](the-scream/the_scream.html) | [`salvator_mundi.html`](salvator-mundi/salvator_mundi.html) | [`the_death_of_marat.html`](the-death-of-marat/the_death_of_marat.html) |

## How it works

- **Character engine:** every cell has its own glyph, colour, underlay and size. A main grid is used, with finer grids for faces, hands and ornament.
- **Seven stages:** each painting is drawn in seven stages by generator functions. Each stage function is instrumented with `yield <line>`, so the code player can reveal a line before it runs, then highlight it while characters appear.
- **Masks:** shapes are traced by hand as polygons, ellipses and capsules. Brush direction comes from a structure tensor of the paint, so strands of hair and folds of cloth follow the original strokes.
- **Seeded randomness (mulberry32):** every replay is identical.
- **Living finish:** once painted, the artwork keeps shimmering.

## Controls

`Space` pause · `R` replay · `+`/`−` speed · `F` fullscreen · `H` hide controls · `S` save PNG

Add `#instant` to the URL to skip straight to the finished painting.

All the source paintings are in the public domain. In The Death of Marat, the crate's inscription and Charlotte Corday's letter are real lettering drawn glyph by glyph.
