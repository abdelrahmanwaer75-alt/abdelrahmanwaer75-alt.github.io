# abdelrahmanwaer75-alt.github.io

Personal portfolio of Abdelrahman Waer, Flutter developer and Artificial Intelligence
student at Alamein International University, Alexandria, Egypt.

Live at <https://abdelrahmanwaer75-alt.github.io/>

One page, hand written HTML and CSS. No framework, no build step, no JavaScript. The text
works with JavaScript disabled, and the page follows the reader's light or dark preference.

## Content

- Hero with name, role and contact links
- Projects: PowerBank Stations (live rental platform) and Smart Scanner AI (Flutter document scanner)
- Skills, training (NTI, ITI) and education
- Contact

## Editing

Everything lives in `index.html`: markup first, then a single `<style>` block. Colours and
the content width are CSS variables at the top of that block, with a dark scheme override
under `prefers-color-scheme: dark`.
