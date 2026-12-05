# Atomic Absorption Spectroscopy and the Standard Addition Method

An interactive learning module for students on atomic absorption spectroscopy (AAS).

**▶ Open the module: https://sunitathyagarajan.github.io/AAS-standard-addition/**

The module is a single static web page, so it needs no installation or build step. Each chapter opens on its own page, with arrows to the previous and next chapters. Every chapter has its own link (for example `…/AAS-standard-addition/#stdadd`), so you can send students straight to one chapter. The left and right arrow keys also turn the page. It works on phones as well as desktops, in light and dark mode.

## What the module covers

1. **Basic concepts:** the instrument, atomization, and the Beer–Lambert law.
2. **Applications:** examples from materials chemistry and medicine.
3. **AAS vs. UV-VIS vs. Emission spectroscopy:** what kinds of species each technique detects, why AAS cannot measure H, C, N, O, P, S or the halogens, and which techniques are used for organic molecules and proteins instead.
4. **Effect of temperature:** Boltzmann populations, flame temperatures and graphite-furnace programs.
5. **Interferences:** spectral, chemical, ionization and physical interferences, and background correction.
6. **Line width:** natural, Doppler and pressure broadening, and why the lamp's line width matters.
7. **Standard addition:** a simulator and two solved examples from the literature (chromium and manganese).
8. **Quiz:** ten questions to check understanding.
9. **Glossary:** definitions of the key terms. The first use of each term on every page links to its definition, and each definition links back to where the term is used.
10. **References:** the full list of sources. Numbered citations such as [3] appear throughout the chapters, including on each application example, and link to this list.

Every chapter has interactive plots, calculators or simulators. Students can change values and see the results update.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The module. This is the page GitHub Pages serves. |
| `aas-module.html` | An earlier copy of the module, kept for reference. Make future changes in `index.html`. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without processing them with Jekyll. |

## Using it offline

Download or clone the repository and open `index.html` in any modern browser. Everything works offline. The text is set in Calibri. Computers without Calibri load Carlito, a free look-alike, from Google Fonts; without an internet connection they fall back to a system font.

## Publishing

GitHub Pages serves this repository from the `main` branch, root folder (**Settings → Pages**). Any change pushed to `index.html` on `main` appears on the live site within a minute or two.

## Sources

The two solved standard-addition examples are adapted from problems in D. Harvey, [*Analytical Chemistry 2.1*, Chapter 10 Problems](https://chem.libretexts.org/Bookshelves/Analytical_Chemistry/Analytical_Chemistry_2.1_(Harvey)/10%3A_Spectroscopic_Methods/10.09%3A_Problems) (LibreTexts). The full reference list is on the module's References page. Citations are numbered automatically in order of first use. To add a source, add an entry to the list in `index.html` and cite it in the text with `<span class="cite" data-r="key"></span>`.

## License

These resources are shared under the following Creative Commons License: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
