# UOC Boilerplate

UOC Boilerplate is a starter template for the HTML and CSS Tools courses from the [Master's Program in Multimedia Applications](https://estudis.uoc.edu/ca/masters-universitaris/aplicacions-multimedia/presentacio) and the [Master's Program in Web App and Website Development](https://estudis.uoc.edu/ca/masters-universitaris/desenvolupament-llocs-aplicacions-web/presentacio) at the [Universitat Oberta de Catalunya](https://www.uoc.edu). It aims to provide a basic, modern frontend web development starter pack based on Parcel and including a Sass compiler, an ES6 transpiler, minifiers, an image transformer, and development tools.

This is the 3.x version of UOC Boilerplate, available since the UOC 2020-2 semester.

## Requirements

[Node.js](http://nodejs.org/) >= 18.x

## Getting started

Clone this repository with `git clone`, or download a .zip file using the top right green button.

Using the Terminal, navigate to the project folder and run `npm install`.

On macOS and Linux, make sure the project path does not contain `:` characters. npm uses colons to separate executable search paths, so a colon in the path can prevent install scripts from finding their commands.

## Features

- Uses [Parcel v2](https://parceljs.org) module bundler.
- NPM scripts for fast development and production build (see Commands below).

### Stylesheets

- [Sass/SCSS](https://sass-lang.com) to CSS compilation (`@parcel/transformer-sass`).
- Transpilation of modern CSS synthax to support older bvrowsers, based on `browserslist`, including vendor prefixing and synthax lowering, with [PostCSS](https://postcss.org/) (`@parcel/transformer-postcss`).
- Minification and optimization of CSS files on production builds with [`lightningcss`](https://github.com/parcel-bundler/lightningcss) (`@parcel/optimizer-css`).

### HTML

- Minification and optimization of CSS files on production builds [`htmlnano`](https://github.com/posthtml/htmlnano) (`@parcel/optimizer-htmlnano`).
- [PostHTML](https://github.com/posthtml/posthtml) (`@parcel/transformer-posthtml`) features:
  - Include partial HTML files with [`posthtml-include`](https://github.com/posthtml/posthtml-include).

### Scripts

- Transpilation of modern JavaScript synthax to support older browsers, based on `browserslist`, with with [Babel](https://babeljs.io/) (`@parcel/transformer-babel`).
- Minification and optimization of JS code with [SWC](https://swc.rs/) (`@parcel/optimizer-swc`).

### Images

- Image transformation with [`sharp`](https://sharp.pixelplumbing.com/) ([`@parcel/transformer-image`](https://parceljs.org/recipes/image/)).

### Development

- Development server launch and live reloading on file changes.
- Friendly error reporting.

## How to use this boilerplate

Content lives inside the `src/` folder. If you do not want to change the configuration or are unsure about what you are doing, do not edit files outside the `src/` folder.

Always run the following commands during the development stage and for production builds. Please note that it is expected that all projects built with this boilerplate are compiled using `npm run build` before they are published.

### Commands

| Command         | Description                                                                                                                                                                                                                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run dev`   | Runs a local web server for development and opens the browser to display it. Automatically compiles styles and scripts whenever a file in `src/` is changed, and live reloads the browser. This is what _must be run_ on the development stage.                                                                                                                     |
| `npm run build` | Compiles and minifies and optimizes the files in the assets folder. The generated compiled and optimized files are located in the `dist/` folder. This is what _must be run_ before publishing the project. This is also the build command to be run by external deployment services such as Netlify. The publishable files are then located in the `dist/` folder. |
| `npm run clean` | Deletes the current `/dist` folder and cache folders.                                                                                                                                                                                                                                                                                                               |
| `npm run test`  | Displays a success message if everything is working as expected.                                                                                                                                                                                                                                                                                                    |

## Need help? / Want to help out?

Feel free to create a [new issue](https://github.com/uoc-advanced-html-css/uoc-boilerplate/issues/new/) or drop me a line at jorditarrida@uoc.edu.

Are you using this Boilerplate for your projects or for educational purposes? I would love to hear about it!

## PAC2 — Veus obertes

Aquest projecte implementa un lloc responsive de quatre pàgines per a unes jornades i un concurs literaris:

- `src/index.html`: portada-pòster amb CSS Grid i alternativa amb `@supports`.
- `src/ponents.html`: retícula Flex de ponents i tallers, sense classes `.row` ni `.col-*`.
- `src/article.html`: pàgina editorial amb quatre paràgrafs, dues fotografies, cita i llista estilitzada.
- `src/concurs.html`: pàgina lliure de bases i premis amb components interactius.

### Enllaços del projecte

- Lloc publicat: [https://uoccsshtml2.netlify.app/](https://uoccsshtml2.netlify.app/).
- Repositori: [https://github.com/acampsme/csshtnmlpac22627](https://github.com/acampsme/csshtnmlpac22627).

### Metodologia i criteris

S’ha aplicat una estructura SMACSS simplificada: variables i dependències a parcials globals i una partial per a cada pàgina. Els noms de classes són descriptius i modulars. S’han importat les eines mitjançant `_variables.scss`, `_dependencies.scss` i `layouts/`.

Els paràmetres Bootstrap personalitzats són el color primari, el secundari, el radi de vores i les ombres. S’usen els components navbar, cards, accordion, modal i botons. Font Awesome s’usa com a dependència externa per a icones.

### Tècniques CSS

La portada usa CSS Grid i una alternativa dins `@supports not (display: grid)`. La retícula de ponents és Flex i canvia de tres a dues i una columna mitjançant container queries. Les quatre pàgines tenen un context `container-type`.

La portada i l’article usen capes de cascada (`@layer`) per separar `reset`, `layout` i `components`. L’article usa `:has()` per detectar el lead i `:is()` per agrupar elements. La pàgina lliure usa `dvh`, `cqi`, `clamp` i `oklch`.

Les quatre pàgines comparteixen una identitat visual amb colors freds (blau fosc, glacial i lavanda) i un motiu repetitiu de diagonals amb una quadrícula suau de 3rem. Aquest motiu apareix al fons de les pàgines i als encapçalaments, mentre que les vinyetes i ombres mantenen el mateix marc blau per unificar la retícula editorial.

### Configuració i validació

Stylelint usa `stylelint-config-standard-scss` i `stylelint-scss`, amb normes per a variables, classes i notació moderna de color.

```sh
npm run lint:styles
npm run build
```

### Execució

```sh
npm install
npm run dev
```

## Documentació de la pràctica

- [Metodologia i arquitectura](docs/01-metodologia.md)
- [Decisions de disseny i pàgines](docs/02-disseny-i-pagines.md)
- [Tècniques CSS i requisits tècnics](docs/03-tecniques-css.md)
- [Bootstrap, Font Awesome i Sass](docs/04-dependencies-i-sass.md)
- [Stylelint i qualitat](docs/05-stylelint-i-qualitat.md)
- [Procés de desenvolupament i validació](docs/06-proces-i-validacio.md)
- [Publicació i desplegament](docs/07-publicacio.md)
- [Comprovació dels requisits PAC2](docs/08-requisits-pac2.md)
- [Guió de la demo de 5 minuts](docs/09-guio-demo.md)
