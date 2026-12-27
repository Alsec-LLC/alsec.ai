# alsec.ai

One-page site for Alsec.ai, a data and AI studio. Plain HTML and CSS with no build step, served by GitHub Pages at https://alsec.ai.

To preview it, open `index.html` in a browser.

## Colors

Defined as CSS variables in `css/styles.css`. Use only the variables in the page CSS.

| Variable | Value | Use |
|---|---|---|
| `--alsec-navy` | `#12303F` | Text, headings, logo tile |
| `--alsec-light-blue` | `#7CC4D8` | Logo bar and links on navy only, never on white |
| `--alsec-teal` | `#3B8CA6` | Logo bar and large headline text on white, not body text |
| `--alsec-grey` | `#5A6B74` | Secondary text |
| `--alsec-white` | `#FFFFFF` | Background |

## Font

Inter only, from Google Fonts (SIL Open Font License).

- Weight 600, letter spacing -0.035em: the name "Alsec.ai" and the headline
- Weight 600, normal spacing: subheads
- Weight 400: body text

## Logo

The files are in `images/`. The A is a drawn shape, not a font letter, so use the SVG and never type it. The bar is one solid piece. Do not split it, round it or restyle it.

## Adding a page

Give each page its own folder with an `index.html`. For example, `about/index.html` is served at `alsec.ai/about/`.
