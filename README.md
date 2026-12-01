# Sofia Rodriguez — Marketing Portfolio

A one-page portfolio site for Sofia Rodriguez, a Business Marketing student at
Cal Poly Pomona. It is a hand-built HTML and CSS rebuild of her Canva website
design, so the layout, palette and type match the original but the page is
responsive, the text is real selectable text, and the contact details are
live links.

**Live site:** https://swayngee.github.io/sofia-portfolio/

## Files

```
index.html     the whole page
styles.css     all styling
images/        photos and textures lifted from the Canva design
```

No build step, no dependencies. Open `index.html` in a browser to preview, or
serve the folder with `python3 -m http.server 8080`.

## Sections

Hero · About me · Projects · Skills & Tools · Social Media Marketing ·
More Content · Volunteer work · Work with me · Contact

## Editing

**Text** lives in `index.html` and is plain HTML, so any wording change is a
direct edit. Contact details appear in three places: the `workwith__cta`
buttons, the `contact__list` at the bottom, and baked into the artwork in
`images/contact-card.jpg` (that one would need re-exporting from Canva).

**Colours** are CSS variables at the top of `styles.css` (`--cream`, `--brown`,
`--blue-card`, `--gold`), all sampled from the original design.

**Fonts** are loaded from Google Fonts: Bodoni Moda (display), Pinyon Script
(script), Cormorant Garamond (body), Nunito Sans (cards and lists).

**Adding a project** means copying one `<li class="project">` block in the
Projects section. **Adding a content image** means dropping the file in
`images/` and adding one `<li>` to the relevant `.grid` list.

## Known gaps

- The LinkedIn label baked into `images/contact-card.jpg` still shows no URL
  after it, because that text is part of the Canva artwork. The live LinkedIn
  link sits in the `workwith__cta` buttons and the contact list instead.
- Images were recovered from the Canva render, so they are screen resolution
  rather than original camera files. Replacing any of them with the original
  photo is a straight file swap in `images/`.
