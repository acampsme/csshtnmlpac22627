# Stylelint i qualitat del codi

## Configuració

El projecte incorpora:

- `stylelint`.
- `stylelint-config-standard-scss`.
- `stylelint-scss`.

La configuració es troba a `.stylelintrc.json`.

Normes principals:

- Patró dels noms de variables Sass.
- Patró dels noms de classes.
- Notació moderna de les funcions de color.
- Bloqueig de propietats longhand redundants.
- Compatibilitat amb les sentències SCSS.

## Ordre de validació

Executar:

```sh
npm run lint:styles
```

El resultat ha de ser sense errors. També es pot corregir notació automàticament:

```sh
npx stylelint --fix "src/**/*.scss"
```

## Deprecacions Sass

El fitxer `.sassrc.json` configura Parcel perquè silenciï deprecacions ja conegudes que provenen de dependències externes i que no sorgeixen del SCSS propi.

Es manté `quietDeps: true` i una llista limitada de categories obsoletes. Això evita reduir el nivell de qualitat dels avisos que sí afecten arxius propis.

## Criteris generals

- HTML semàntic amb idioma i etiquetes adequades.
- Navegació reutilitzada mitjançant parcials PostHTML.
- Text alternatiu a les imatges.
- Botons i enllaços amb noms comprensibles.
- Responsiveness comprovada mitjançant una estructura fluida i container queries.
- Validació de producció abans de publicar.
